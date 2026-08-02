# API Reference

HTTP endpoints of the [Android SMS Gateway](https://github.com/capcom6/android-sms-gateway) server. All request/response bodies use **camelCase** JSON keys.

## Endpoints overview

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/health` | none | Server health check |
| `POST` | `/api/3rdparty/v1/message` | Basic Auth | Send an SMS (3rd-party / ERPNext) |
| `POST` | `/api/mobile/v1/device` | Bearer `private_token` (private mode) or Basic Auth | Register the Android device |
| `GET` | `/api/mobile/v1/device` | Bearer device token | Get device info / status |
| `GET` | `/api/mobile/v1/message` | Bearer device token | Poll for queued messages |
| `GET` | `/api/mobile/v1/settings` | Bearer device token | Get device settings |
| `PUT` | `/api/mobile/v1/settings` | Bearer device token | Update device settings |
| `POST` | `/api/mobile/v1/message/{id}/status` | Bearer device token | Report delivery status |

SSE endpoints (server → phone push) live under `/api/mobile/v1/events` and wake the phone when a message is queued.

## Health check

```bash
curl http://SERVER_IP:3000/health
```

```json
{"status": "pass", "version": "1.45.2", ...}
```

## Send an SMS (3rd-party)

```
POST /api/3rdparty/v1/message
Authorization: Basic <base64(username:password)>
Content-Type: application/json
```

```json
{
  "phoneNumbers": ["+967777715787"],
  "textMessage": { "text": "Hello from SMS Gateway!" },
  "simNumber": 1,
  "withDeliveryReport": true
}
```

**Response:** HTTP **202 Accepted** — the message is queued:

```json
{
  "id": "01J...",
  "state": "Pending",
  "createdAt": "2026-08-01T09:00:00Z"
}
```

The credentials are the `login:password` shown by the Android app after it registers with the server.

### Request body fields

| Field | Type | Description |
|-------|------|-------------|
| `phoneNumbers` | `string[]` | Recipients in E.164 format (`+CC` + number) |
| `textMessage.text` | `string` | Plain-text SMS body |
| `dataMessage.data` | `string` | Binary/SMS data payload (alternative to text) |
| `dataMessage.port` | `int` | Port for data SMS |
| `simNumber` | `int` | SIM slot (1 or 2) — optional |
| `withDeliveryReport` | `bool` | Request a delivery report |
| `isEncrypted` | `bool` | Encrypt with the device's key |
| `validUntil` | `RFC3339` | Message expiry |
| `scheduleAt` | `RFC3339` | Deferred send time |
| `priority` | `int` | Higher values are sent first |

> Phone numbers are validated with libphonenumber — missing/invalid country codes are rejected.

## Device registration (mobile)

```
POST /api/mobile/v1/device
Authorization: Bearer <private_token>    (private mode)  or  Basic Auth
```

**Response:** the app receives its credentials:

```json
{ "login": "ABC123", "password": "xyz789...", "token": "<device token>", "id": "<device id>" }
```

## Device info (mobile)

```
GET /api/mobile/v1/device
Authorization: Bearer <device token>
```

Returns the registered device, e.g.:

```json
{
  "id": "<device id>",
  "name": "Main Device",
  "phone": "+967777715787",
  "model": "Pixel 6",
  "externalIp": "192.168.1.20",
  "batteryLevel": 87,
  "signalStrength": 22,
  "simInfo": { "sim1": { "operator": "Yemen Mobile", "number": "+967777715787" } }
}
```

> `batteryLevel` and `signalStrength` are reported by the server side; older client builds may not populate them. The SMS Relay app treats them as optional.

## Message DTO

Used when the phone polls or acknowledges messages. Key fields:

```json
{
  "id": "01J...",
  "textMessage": { "text": "Hello" },
  "dataMessage": { "data": "...", "port": 0 },
  "phoneNumbers": ["+967777715787"],
  "simNumber": 1,
  "withDeliveryReport": true,
  "isEncrypted": false,
  "validUntil": "2026-08-01T10:00:00Z",
  "scheduleAt": null,
  "priority": 10,
  "state": "Pending",
  "createdAt": "2026-08-01T09:00:00Z",
  "message": "raw gateway payload"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique message id (used for idempotency + delivery reports) |
| `textMessage` | `object?` | `{ text }` for text SMS |
| `dataMessage` | `object?` | `{ data, port }` for data SMS |
| `phoneNumbers` | `string[]` | Recipients |
| `simNumber` | `int?` | Preferred SIM slot |
| `withDeliveryReport` | `bool` | Whether a report is requested |
| `isEncrypted` | `bool` | Whether the payload is device-encrypted |
| `validUntil` | `time?` | Expiry |
| `scheduleAt` | `time?` | Deferred send |
| `priority` | `int` | Priority (higher first) |
| `state` | `string` | `Pending` / `Delivered` / `Failed` / `Cancelled` / ... |
| `createdAt` | `time` | Creation time |
| `message` | `string?` | Raw payload (optional) |

## Delivery / inbound events

The server emits events consumed by the phone (SSE) and webhooks:

- `sms:sent` — phone sent the SMS (carries `partsCount`)
- `sms:delivered` — delivery report received
- `sms:failed` — send or delivery failed (carries `reason`)
- `sms:cancelled` — message cancelled
- `sms:received` — inbound SMS on the phone
- `sms:data-received` — inbound data SMS
- `mms:received` — MMS notification (`subject`, `size`)
- `mms:downloaded` — MMS downloaded (`body`, `attachments[]`)
- `app:started` — app booted (`simCards[]` → device heartbeat/SIM refresh)
- `system:ping` — keep-alive

**The app sends webhooks directly** (they are not relayed by the gateway server) using an envelope:

```json
{
    "id": "unique-webhook-event-id",
    "webhookId": "webhook-config-id",
    "event": "sms:received",
    "deviceId": "device-001",
    "payload": {
        "messageId": "gateway-message-id",
        "sender": "+1234567890",
        "message": "STOP",
        "simNumber": 1,
        "receivedAt": "2026-08-01T09:00:00Z"
    }
}
```

`event` / `deviceId` are on the envelope; all event fields (`sender`, `message`, `simNumber`, `reason`, `partsCount`, `simCards`, …) are nested inside `payload`. Delivery/cancel reports correlate via `payload.messageId` ↔ `SMS Log.gateway_message_id`. The SMS Relay app receives these via its webhook receiver at `sms_relay.api.webhook_receiver.incoming_webhook`.

**Webhook signatures.** The app signs every webhook by default with a random auto-generated key. To verify, set **Webhook HMAC Secret** in SMS Relay Settings to the app's signing key. If set, the receiver accepts either scheme:

1. **App scheme (recommended):** `X-Signature` = HMAC-SHA256(secret, `raw_body` + `X-Timestamp`) hex, `X-Timestamp` = unix seconds. Freshness window `now-900s .. now+60s` (keep device clocks in sync).
2. **Legacy:** `X-Webhook-Signature` = HMAC-SHA256(secret, `raw_body`) hex.

> **Multi-device:** the signing key is per-device. With multiple phones, set the same key on all of them, or leave `Webhook HMAC Secret` empty (verification skipped; idempotency still dedupes replays).

## Related

- [Private Server Setup](Private-Server-Setup)
- [Android App Setup](Android-App-Setup)
- [Testing](Test-and-Troubleshoot)
