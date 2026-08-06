# Android App Setup

Connect an Android phone as an SMS device on your private gateway server.

## Step 1: Download and install the INSECURE APK

Download `app-insecure.apk` from:

```
https://github.com/capcom6/android-sms-gateway/releases/latest
```

> **Important:** Use the **insecure** build, NOT the release build.
> The insecure build allows HTTP connections (no SSL certificate required) — which is exactly what a private HTTP gateway needs.

## Step 2: Open the app and go to Settings

1. Tap the **Settings** tab.
2. Tap **Cloud Server**.

## Step 3: Enter your private server details

| Field | Value |
|-------|-------|
| **API URL** | `http://YOUR_SERVER_IP:3000/api/mobile/v1` |
| **Private Token** | Your `private_token` from `config.yml` |

Example: `http://192.168.1.15:3000/api/mobile/v1`

> **Note:** The URL MUST end with `/api/mobile/v1`. Using just the base URL will not work.

## Step 4: Connect to the server

1. Go back to the **Home** tab.
2. Enable the **Cloud Server** toggle.
3. Tap the **Offline** button at the bottom to connect.
4. Wait for it to change to **Online**.

## Step 5: Save your credentials

After a successful connection, the app shows your auto-generated credentials:

| Field | Example |
|-------|---------|
| **Username** | `ABC123` |
| **Password** | `xyz789...` |

**Save these!** You'll need them for the ERPNext integration ([Webhook Setup](ERPNext-Webhook-Setup)) and as the **Username / Password** on the [SMS Relay SMS Device](https://github.com/Manaa-Soft/sms_relay) record.

## Step 6: Webhooks (usually automatic — skip unless manual setup is needed)

SMS Relay **self-registers every webhook** via the server's 3rd-party API
(`POST /api/3rdparty/v1/webhooks`) when you click **Connect Device** on the SMS
Device record (or call `register_device_webhooks`). No manual per-event setup is
required.

If the server does not expose the webhook API (or you prefer to configure
manually), the **app sends webhooks directly** to your ERPNext site (it is not
relayed by the gateway server):

1. In the app, open the **Webhooks** list and add a webhook for each event you want:
   `sms:delivered`, `sms:failed`, `sms:sent`, `sms:cancelled`, `sms:received`, `sms:data-received`, `mms:received`, `mms:downloaded`, `app:started`, `system:ping`.
2. URL: `http://YOUR_FRAPPE_SITE/api/method/sms_relay.api.webhook_receiver.incoming_webhook`
3. **Webhook signing key** — the app signs every webhook with a random key it generates automatically (Webhooks settings). To enable signature verification on ERPNext, copy this key into **SMS Relay Settings → Webhook HMAC Secret**.
4. **Multi-device:** each phone has its own signing key. Use the same key on every phone, or leave `Webhook HMAC Secret` empty (verification is skipped).

> When self-registration is used, SMS Relay provisions the webhook URL
> automatically — device-level **Webhook Callback URL** (SMS Device) or
> **Webhook URL** (SMS Gateway Settings) override the auto-detected site URL.
> Registrations are stored in **SMS Device → Webhook Registrations**; a
> `reconcile=1` pass deletes stray entries and re-provisions missing ones.

The app POSTs an envelope with the event fields nested in a `payload` object — see [API Reference](API-Reference).

## How the app communicates

- **Polling / SSE** — the app receives new messages from `GET /api/mobile/v1/message` (Bearer token auth).
- **Device registration** — the app registers via `POST /api/mobile/v1/device` using the private token (private mode) or basic auth (public mode), and receives `{ login, password, token, id }`.
- **"Handshake failed"** — this is the FCM/SSE push wake-up connection failing; it is **not critical**. The app still receives commands while active.

## Multi-SIM

Use the **SIM Number** field on the SMS Relay device record (1 or 2) to select which SIM the server should use, matching the phone's physical SIM slots.

## Next steps

1. [Test the gateway](Test-and-Troubleshoot)
2. [Integrate with ERPNext](ERPNext-Webhook-Setup)
3. [See the full API](API-Reference)
