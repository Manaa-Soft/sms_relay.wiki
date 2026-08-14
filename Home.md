# SMS Relay Wiki

Welcome to the documentation for **[SMS Relay](https://github.com/Manaa-Soft/sms_relay)** — a Frappe/ERPNext SMS gateway integration.

SMS Relay adds multi-device routing, bulk messaging, Jinja/Parameter templates, delivery tracking, and automated document hooks on top of the [Android SMS Gateway](https://github.com/capcom6/android-sms-gateway) by capcom6.

## How it fits together

```
ERPNext / Frappe (SMS Relay app)
        │
        │  POST /api/3rdparty/v1/message   (Basic Auth)
        ▼
Android SMS Gateway server (Docker, port 3000)
        │
        │  /api/mobile/v1  (SSE / polling, private token)
        ▼
Android phone app  →  SMS sent via SIM card
```

The **gateway server** queues messages and the **Android app** picks them up and sends them via the phone's SIM card. ERPNext talks to the server's 3rd-party API using the per-device credentials returned when the phone registered.

## Getting started

| Step | Guide |
|------|-------|
| 1 | [Private Server Setup](Private-Server-Setup) — run the gateway server (Docker or bare metal) |
| 2 | [Android App Setup](Android-App-Setup) — connect your phone as a device |
| 3 | [Testing](Test-and-Troubleshoot) — verify the server, credentials, and SMS sending |
| 4 | [Webhook Delivery](Webhook-Delivery) — how receipts/inbound SMS reach ERPNext (https requirement) |
| 5 | [ERPNext Webhook Setup](ERPNext-Webhook-Setup) — simple webhook-based integration |
| 6 | [ERPNext Enterprise SMS](ERPNext-Enterprise-SMS) — balance reminders, payment confirmations, overdue alerts |
| 7 | [API Reference](API-Reference) — server endpoints and message/device schemas |

## External links

- [SMS Relay app (this repo)](https://github.com/Manaa-Soft/sms_relay)
- [Android SMS Gateway project](https://github.com/capcom6/android-sms-gateway) — server + Android app by capcom6
- [Setup files repository](https://github.com/Manaa-Soft/sms-gateway-setup) — docker-compose, config, nginx, test script
