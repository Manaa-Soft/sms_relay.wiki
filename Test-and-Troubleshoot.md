# Testing and Troubleshooting

Verify the gateway server, credentials, and SMS sending.

## Test 1: Health check

```bash
curl http://YOUR_SERVER_IP:3000/health
```

Expected: `{"status":"pass","version":"1.45.2",...}` with HTTP 200.

## Test 2: Send a test SMS

Replace `USERNAME`, `PASSWORD`, and `PHONE_NUMBER`:

```bash
curl -X POST http://YOUR_SERVER_IP:3000/api/3rdparty/v1/message \
  -u "USERNAME:PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"phoneNumbers":["+PHONE_NUMBER"],"textMessage":{"text":"Hello from SMS Gateway!"}}'
```

Expected: HTTP **202 Accepted** with a JSON body containing `"state": "Pending"`.

## Test 3: Verify your Base64 credentials

```bash
# Encode
echo -n "USERNAME:PASSWORD" | base64

# Verify an existing value
echo "YOUR_CURRENT_BASE64" | base64 -d
```

## Quick test script

The setup repository includes `test-sms.sh`, which runs all three checks above:

```bash
./test-sms.sh SERVER_IP USERNAME PASSWORD PHONE_NUMBER

# Example
./test-sms.sh 192.168.1.15 G9G_SA swlnlea5h-bho2 +1234567890
```

It checks the `/health` endpoint (HTTP 200), verifies Base64 encoding round-trips, then sends a test SMS (expects HTTP 202).

## Troubleshooting

### Phone shows "Offline" / Connection refused

1. Make sure the SMS Gateway server is running: `docker compose ps`
2. Check the phone and server are on the same network.
3. Open port 3000: `sudo ufw allow 3000`
4. Test from the phone's browser: `http://SERVER_IP:3000/health`

### "401 Unauthorized"

- Your Base64 credentials are wrong. Regenerate them:

```bash
echo -n "USERNAME:PASSWORD" | base64
```

- Verify what the current value decodes to:

```bash
echo "YOUR_CURRENT_BASE64" | base64 -d
```

### Messages stuck in "Pending"

- Make sure the phone shows **Online** in the app.
- Check the phone has an active internet connection to the server.
- Check logs: `docker compose logs -f sms-gateway`

### "Handshake failed" on the app

- This is the SSE push notification connection failing.
- **It is not critical** — the app still receives commands when active.
- The server tries to reach `api.sms-gate.app` for push notifications, which may be blocked on your network.

### ERPNext webhook shows "Failed" in Webhook Request Log

- Check the URL is correct: `http://SERVER_IP:3000/api/3rdparty/v1/message`
- Check credentials are correct (Base64 decoded).
- Check the server is reachable from the ERPNext server.
- Check `docker compose logs sms-gateway` for errors.

### "Invalid webhook signature" from the SMS Relay webhook

- The receiver accepts both schemes. Ensure the app's webhook uses the same secret as **SMS Relay Settings → Webhook HMAC Secret**.
- **App scheme:** the app signs `HMAC-SHA256(secret, raw_body + X-Timestamp)` and sends `X-Signature` + `X-Timestamp`. A stale `X-Timestamp` (> 15 min old, or > 60 s in the future) is rejected — sync the phone clock.
- **Legacy scheme:** `X-Webhook-Signature` = `HMAC-SHA256(secret, raw_body)`.
- **Wrong key:** the app auto-generates its signing key. Copy it from **App → Webhooks** settings. With multiple phones, each has its own key — use the same key everywhere, or leave `Webhook HMAC Secret` empty.
- Check the Error Log for `SMS Webhook: Invalid webhook signature` / `Unknown event type`.

### Incoming SMS / delivery reports are not being recorded

- The **app POSTs the webhooks itself** to the URL registered on the server (it
  fetches its webhook list from the server; the server does not relay). So the
  **phone** — not the server — needs to reach the webhook URL, and it must trust
  the URL's certificate. No internet connection is required on a LAN.
- The webhook URL **must start with `https://`**. If registration fails, the
  server logs `400 url must start with https://` and nothing is delivered. On a
  private LAN use a self-signed CA + nginx `:443` and install the CA as a **user
  CA on the phone** — full recipe: [Webhook Delivery](Webhook-Delivery).
- **The phone syncs its webhook list on a schedule** (every 24 h, when the Cloud
  Server connection starts, or on an FCM push that needs internet). After
  registering webhooks, toggle the Cloud Server connection in the app so it
  fetches them, and confirm they appear in the app's **Webhooks** screen.
- Verify the registered URL: `GET /api/3rdparty/v1/webhooks` (Basic auth) — it
  must carry `https://YOUR_FRAPPE_SITE/api/method/sms_relay.api.webhook_receiver.incoming_webhook`.
- The app POSTs an envelope: `{id, webhookId, event, deviceId, payload}` — the event fields (`sender`, `message`, `simNumber`, `reason`, …) are inside `payload`. Check the raw request with a tool like webhook.site.
- Delivery/cancel reports correlate via `payload.messageId` ↔ `SMS Log.gateway_message_id`. Confirm the message was sent through the gateway (SMS Log has a `gateway_message_id`) and the webhook `messageId` matches it.

### "textMessage" field error

The API requires `textMessage.text`:

```json
{
  "phoneNumbers": ["+number"],
  "textMessage": { "text": "Your message here" }
}
```

NOT:

```json
{
  "phoneNumbers": ["+number"],
  "message": "Your message here"
}
```

## Next steps

- [ERPNext Webhook Setup](ERPNext-Webhook-Setup)
- [API Reference](API-Reference)
