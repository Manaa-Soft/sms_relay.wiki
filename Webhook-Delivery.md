# Webhook Delivery (Private / LAN setup)

How delivery receipts and incoming SMS reach ERPNext, why the webhook URL must
be `https://` even on a private LAN, and how to make it work fully offline (no
internet) using a self-signed certificate.

## The three legs (how webhooks actually work)

In **Private / Cloud** connection mode the phone is a thin client: events are
relayed by the gateway server, not posted directly by the app.

1. **Registration (Frappe → gateway, LAN http).** SMS Relay calls
   `POST /api/3rdparty/v1/webhooks` with
   `{ "event": "sms:delivered", "url": "...", "deviceId": "..." }` when you click
   **Check Device** (or call `register_device_webhooks`).
2. **Event reporting (phone → gateway, LAN http).** When an event occurs the
   phone reports it to the server over the mobile API (bearer device token).
   The phone **never needs to reach the webhook URL itself**.
3. **Delivery (gateway → webhook URL).** The server relays the event by POSTing
   the webhook envelope to the URL that was registered.

Consequence: only the **gateway server** has to reach the webhook URL, so all
three legs can run on the LAN and **no internet connection is required**.

The webhook envelope is the same in every mode:

```json
{
    "id": "unique-webhook-event-id",
    "webhookId": "webhook-config-id",
    "event": "sms:delivered",
    "deviceId": "device-id",
    "payload": {
        "messageId": "gateway-message-id",
        "recipient": "+1234567890"
    }
}
```

## The webhook URL must be `https://` — no exceptions

This is a hard requirement of the gateway server, **not** a config option:

- The server rejects any registered URL that does not start with `https://`.
  `POST /api/3rdparty/v1/webhooks` returns
  `400 Bad Request: url must start with https://`.
- There is **no `webhooks.allow_http` (or similar) setting**. The server config
  has no webhook section at all — the supported keys are only `gateway`,
  `http`, `database`, `fcm`, `sse`, `messages`, `cache`, `pubsub`, `jwt`,
  `otp`. Unknown YAML keys are silently ignored, so adding one does nothing.
- Incoming SMS can only arrive via webhook: `GET /api/3rdparty/v1/inbox`
  returns `501 Not Implemented` on the current server, so there is no polling
  fallback. Getting webhooks working is mandatory for delivery receipts and
  inbound SMS.

## Making `https://` work on a private LAN (no public certificate)

Because nothing leaves the LAN, you do not need a domain or a public CA. Use a
self-signed CA plus a reverse proxy in front of Frappe. The gateway container
must trust your CA.

### 1. Create a self-signed CA and server certificate

Run on any machine you trust (paths below assume the Frappe host):

```bash
# CA
openssl genrsa -out /etc/nginx/ssl/sms-ca.key 4096
openssl req -x509 -new -nodes -key /etc/nginx/ssl/sms-ca.key -sha256 -days 3650 \
  -out /etc/nginx/ssl/sms-ca.crt -subj "/CN=SMS Gateway Local CA"

# Server key + CSR with SAN = your LAN IP (replace 192.168.1.15)
openssl genrsa -out /etc/nginx/ssl/sms-server.key 2048
openssl req -new -key /etc/nginx/ssl/sms-server.key \
  -out /etc/nginx/ssl/sms-server.csr -subj "/CN=192.168.1.15"
printf "subjectAltName=IP:192.168.1.15" > /etc/nginx/ssl/san.cnf
openssl x509 -req -in /etc/nginx/ssl/sms-server.csr \
  -CA /etc/nginx/ssl/sms-ca.crt -CAkey /etc/nginx/ssl/sms-ca.key -CAcreateserial \
  -out /etc/nginx/ssl/sms-server.crt -days 365 -sha256 \
  -extfile /etc/nginx/ssl/san.cnf
```

### 2. Reverse proxy with TLS in front of Frappe

```nginx
# /etc/nginx/conf.d/sms-webhook.conf
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/sms-server.crt;
    ssl_certificate_key /etc/nginx/ssl/sms-server.key;

    location / {
        proxy_pass http://127.0.0.1:80;   # Frappe (bench) on port 80
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### 3. Make the gateway container trust your CA

Go honors the `SSL_CERT_FILE` environment variable. Add it to **both** the
`sms-gateway` and `sms-gateway-worker` services in `docker-compose.yml`:

```yaml
  sms-gateway:
    environment:
      - SSL_CERT_FILE=/app/sms-ca.crt
    volumes:
      - /etc/nginx/ssl/sms-ca.crt:/app/sms-ca.crt:ro
```

Then recreate the containers: `docker compose up -d`.

### 4. Point SMS Relay's webhooks at the https URL

- **SMS Device → Webhook Callback URL** (per device) or
  **SMS Gateway Settings → Webhook URL** (global):

  ```
  https://192.168.1.15/api/method/sms_relay.api.webhook_receiver.incoming_webhook
  ```

- Click **Check Device** again (or run `register_device_webhooks` /
  `reconcile_webhooks`) so the registrations are re-provisioned with the https
  URL — they should now register successfully instead of returning 400.

### 5. Verify

- List registrations: `GET /api/3rdparty/v1/webhooks` (Basic auth) — every
  event should now carry the `https://` URL.
- Server logs should no longer show `url must start with https://`.
- Send a test SMS; on the delivery report you should see
  `POST /api/method/sms_relay.api.webhook_receiver.incoming_webhook` → 200 in
  the nginx access log, and the **SMS Log** delivery status should update.

## The phone still uses plain HTTP

- Install **`app-insecure.apk`** from the
  [releases](https://github.com/capcom6/android-sms-gateway/releases/latest).
  Release builds block all cleartext HTTP except `127.0.0.1`, so
  `http://192.168.1.15:8085` would be blocked with
  `CLEARTEXT communication to ... not permitted`.
- Phone URL: `http://192.168.1.15:8085/api/mobile/v1` (must end with
  `/api/mobile/v1`).
- Manual URL entry accepts `http://`; only settings *import* enforces https.

## Other things that matter

- **Phone numbers must be full E.164 (country code + number)**, e.g. `+1234567890` — never a local or short number like `3735`. The gateway validates every recipient and rejects anything else with `failed to use phone in row 1: invalid phone number`. The `+` prefix and international country code are required because the server/carrier needs them to know which country's network to route the SMS through — a bare local number is ambiguous and cannot be validated. Always store and send numbers in international format (`+<country code><national number>`), e.g. `+49...` for Germany, `+20...` for Egypt, `+967...` for Yemen.
- **Device credentials** — with a private token the app registers its own user
  (anonymous registration). Save the `login`/`password` shown in the app and
  put them on the **SMS Device** record.
- **Handshake failed** — the SSE push wake-up connection to `api.sms-gate.app`
  failing is not critical; the app still works on the LAN.

## See also

- [Private Server Setup](Private-Server-Setup)
- [Android App Setup](Android-App-Setup)
- [API Reference](API-Reference)
