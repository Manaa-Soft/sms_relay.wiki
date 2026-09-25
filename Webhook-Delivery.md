# Webhook Delivery (Private / LAN setup)

How delivery receipts and incoming SMS reach ERPNext, and what each piece has to
be able to reach. Verified against the Android app source.

## Who delivers the webhook? The app, not the server

In **Private/Cloud** mode the phone is a thin client for *messages*, but it
delivers *webhooks* itself:

1. **Registration (Frappe → server).** SMS Relay calls
   `POST /api/3rdparty/v1/webhooks` with
   `{ "event": "sms:delivered", "url": "...", "deviceId": "..." }` when you click
   **Check Device** (or call `register_device_webhooks`). The server stores the
   webhook configuration.
2. **The phone pulls its webhook list from the server.**
   `GatewayApi.getWebHooks()` → `GET /api/mobile/v1/webhooks`
   (`GatewayApi.kt:110-114`) → `WebhooksUpdateWorker` mirrors the result into the
   app's local database as `EntitySource.Cloud` (`WebhooksUpdateWorker.kt:24-36`).
3. **The app POSTs each event itself**, straight to the stored `webhook.url`:
   `WebHooksService.emit()` reads the URL from the local DB and hands it to
   `SendWebhookWorker` / `WebhookQueueProcessorWorker`, which call
   `client.post(url)` (`WebHooksService.kt:126-211`,
   `SendWebhookWorker.kt:141`, `WebhookQueueProcessorWorker.kt:337`).
   The server is **not** in this path — there is no mobile endpoint for
   relaying a webhook event, and the app never POSTs a webhook to the server.

### What this means for a private, offline setup

- **The phone must be able to reach the webhook URL** (not the server). On a LAN
  that is your Frappe host's LAN address, e.g.
  `https://192.168.1.15/api/method/sms_relay.api.webhook_receiver.incoming_webhook`.
- **The phone must trust that URL's certificate** (see the TLS section below).
- **No internet connection is required.** Everything runs on the LAN. The
  webhook workers are constrained on `NetworkType.CONNECTED` (any network —
  LAN WiFi counts) when the app's *Require internet* setting is on
  (`WebhooksSettings.internetRequired`, default on).

### Watch out: the phone syncs its webhook list on a schedule

The server-side registration alone is not enough — the phone has to fetch it:

- `WebhooksUpdateWorker` runs **every 24 hours** with `NetworkType.CONNECTED`
  (`WebhooksUpdateWorker.kt:52-55`),
- is (re)scheduled when the Cloud Server connection starts
  (`GatewayService.start()` → `GatewayService.kt:54`),
- or is triggered by an FCM `WebhooksUpdatedEvent` push
  (`EventsReceiver.kt:66-72`, `EventsRouter.kt:31`).

The FCM trigger needs internet, so **offline the phone may not learn about newly
registered webhooks for up to 24 hours**. Toggle the Cloud Server connection (or
restart the app) after registering webhooks so the sync runs, then confirm the
list is visible in the app's Webhooks screen (server-sourced entries are
read-only there).

## The webhook URL must be `https://`

This is validated by the gateway **server** at registration time, not by the
phone: `POST /api/3rdparty/v1/webhooks` returns
`400 Bad Request: url must start with https://` for any other scheme.

There is **no `allow_http` option** — the server config has no webhook section
(supported keys are only `gateway`, `http`, `database`, `fcm`, `sse`, `messages`,
`cache`, `pubsub`, `jwt`, `otp`), and unknown YAML keys are silently ignored.

So the URL must be `https://`, even though everything else is local.

## Making `https://` work on a private LAN

The phone is the TLS client here, so a self-signed certificate is fine as long
as the **phone** trusts the CA. Both the release and the insecure builds declare
`<certificates src="user" />` in their network security config
(`network_security_config.xml`, `network_security_config_insecure.xml`), so a CA
installed as a user certificate on the phone is trusted by the app.

### 1. Create a self-signed CA and server certificate

```bash
# CA
openssl genrsa -out sms-ca.key 4096
openssl req -x509 -new -nodes -key sms-ca.key -sha256 -days 3650 \
  -out sms-ca.crt -subj "/CN=SMS Gateway Local CA"

# Server key + cert, SAN = your LAN IP (replace 192.168.1.15)
openssl genrsa -out sms-server.key 2048
openssl req -new -key sms-server.key -out sms-server.csr -subj "/CN=192.168.1.15"
printf "subjectAltName=IP:192.168.1.15" > san.cnf
openssl x509 -req -in sms-server.csr -CA sms-ca.crt -CAkey sms-ca.key -CAcreateserial \
  -out sms-server.crt -days 365 -sha256 -extfile san.cnf
```

### 2. Reverse proxy with TLS in front of Frappe

```nginx
# /etc/nginx/conf.d/sms-webhook.conf
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/nginx/sms-server.crt;
    ssl_certificate_key /etc/nginx/sms-server.key;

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

### 3. Install the CA on the phone

Copy `sms-ca.crt` to the phone and install it as a **user CA certificate**
(Settings → Security → Encryption & credentials → Install a certificate → CA
certificate). Android will warn about a user-installed CA; that is expected.

### 4. Point SMS Relay's webhooks at the https URL

- **SMS Device → Webhook Callback URL** (per device) or
  **SMS Gateway Settings → Webhook URL** (global):

  ```
  https://192.168.1.15/api/method/sms_relay.api.webhook_receiver.incoming_webhook
  ```

- Click **Check Device** again (or run `register_device_webhooks` /
  `reconcile_webhooks`) so the registrations are re-provisioned with the https
  URL.
- Then make the **phone** pick them up: toggle the Cloud Server connection in the
  app (see the 24-hour sync note above).

### 5. Verify

- `GET /api/3rdparty/v1/webhooks` (Basic auth) — every event should now carry the
  `https://` URL, and registration should no longer return 400.
- The app's **Webhooks** screen lists the entries (read-only, `Cloud` source).
- Send a test SMS; on the delivery report you should see
  `POST /api/method/sms_relay.api/webhook_receiver/incoming_webhook` → 200 in
  the nginx access log, and the **SMS Log** delivery status should update.

## Webhook signatures

The app signs every webhook with the key from its **Webhooks → signing key**
(`PayloadSingingPlugin`: `X-Signature` = HMAC-SHA256 over
`<raw body><X-Timestamp>`, plus `X-Timestamp` in unix seconds). Set that same
key as **SMS Relay Settings → Webhook HMAC Secret** to verify. The older
`X-Webhook-Signature` (HMAC over the body only) scheme is also accepted.

Keep the phone's clock in sync — signed webhooks are rejected outside a
15-minute freshness window.

## Related gotchas

- **Phone numbers** must be full E.164 (country code + number), e.g.
  `+1234567890` — never a local or short number like `3735`. The gateway
  validates every recipient and rejects anything else with
  `failed to use phone in row 1: invalid phone number`. The `+` and the
  international country code are required so the server/carrier knows which
  country's network to route through; a bare local number is ambiguous and
  cannot be validated.
- **Device credentials** — with a private token the app registers its own user
  (anonymous registration, `RegistrationWorker.kt:38`). Save the
  `login`/`password` shown in the app and put them on the **SMS Device** record.
- **Inbound SMS** also uploads to the server (`POST /api/mobile/v1/inbox`), but
  the server's 3rd-party inbox read endpoint (`GET /api/3rdparty/v1/inbox`)
  returns `501 Not Implemented` — so webhooks remain the only working path for
  SMS Relay.
- **Handshake failed** — the SSE push wake-up connection to `api.sms-gate.app`
  failing is not critical; the app still works on the LAN.

## See also

- [Private Server Setup](Private-Server-Setup)
- [Android App Setup](Android-App-Setup)
- [API Reference](API-Reference)
