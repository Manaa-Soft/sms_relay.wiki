# ERPNext Webhook Setup

Step-by-step guide to send SMS notifications from ERPNext using the SMS Gateway private server — the simplest integration path (native Frappe Webhooks, no custom code).

> For automated balance reminders, overdue alerts, and payment confirmations, see [ERPNext Enterprise SMS](ERPNext-Enterprise-SMS). For the full-featured app (routing, templates, bulk, delivery tracking), install [SMS Relay](https://github.com/Manaa-Soft/sms_relay).

## Prerequisites

- ERPNext/Frappe instance running on the same network as the SMS Gateway server
- SMS Gateway server running and accessible (see [Private Server Setup](Private-Server-Setup))
- Android phone connected and showing **Online** in the SMS Gateway app (see [Android App Setup](Android-App-Setup))
- Your SMS Gateway credentials (username and password from the app)

## Step 1: Generate Base64 Credentials

Encode `USERNAME:PASSWORD` as Base64 for the webhook Authorization header:

```bash
echo -n "YOUR_USERNAME:YOUR_PASSWORD" | base64
```

**Example:**

```bash
echo -n "G9G_SA:swlnlea5h-bho2" | base64
# Output: RzlHX1NBOnN3bG5sZWE1aC1iaG8y
```

> **Important:** No spaces after `-n`, and keep the `username:password` in quotes.
> Verify: `echo "RzlHX1NBOnN3bG5sZWE1aC1iaG8y" | base64 -d` → `G9G_SA:swlnlea5h-bho2`

## Step 2: Test the connection

```bash
curl -X POST http://SMS_SERVER_IP:3000/api/3rdparty/v1/message \
  -u "YOUR_USERNAME:YOUR_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"phoneNumbers":["+PHONE_NUMBER"],"textMessage":{"text":"Test from ERPNext server!"}}'
```

**Expected response:** HTTP 202 with a JSON body containing `"state": "Pending"`.

## Step 3: Create the Webhook in ERPNext

Navigate to **Setup > Advanced > Webhook** and click **"Add Webhook"**:

| Field | Value | Notes |
|-------|-------|-------|
| **Name** | `SMS Gateway - Sales Invoice` | Any descriptive name |
| **DocType** | `Sales Invoice` | Or any doctype you want |
| **Webhook Do Event** | `on_submit` | When the invoice is submitted |
| **Enabled** | `Yes` | Must be checked |
| **Request URL** | `http://SMS_SERVER_IP:3000/api/3rdparty/v1/message` | See note below |
| **Request Method** | `POST` | |
| **Request Structure** | `JSON` | |
| **Enable Security** | `No` | Not needed for internal HTTP |
| **Timeout** | `5` | Seconds |
| **Max Retries** | `3` | |
| **Background Jobs Queue** | `long` | For async processing |

> **Request URL:** Replace `SMS_SERVER_IP` with your server's actual IP address.
> The path **must** be `/api/3rdparty/v1/message` (NOT just `/message`).

## Step 4: Add Webhook Headers

Add two rows to the **"Webhook Headers"** table:

| Key | Value |
|-----|-------|
| `Authorization` | `Basic YOUR_BASE64_CREDENTIALS` |
| `Content-Type` | `application/json` |

Example: `Authorization: Basic RzlHX1NBOnN3bG5sZWE1aC1iaG8y`

> **CRITICAL:** The value MUST start with `Basic ` (capital B + space), followed by the Base64 string.

## Step 5: Set the request body

In the **"Webhook JSON"** field:

```json
{
  "phoneNumbers": ["{{ doc.mobile_no or doc.contact_mobile }}"],
  "textMessage": {
    "text": "Hello {{ doc.customer_name }}, your Sales Invoice {{ doc.name }} for {{ doc.grand_total }} has been generated."
  }
}
```

### Example bodies for other events

**Payment reminder:**

```json
{
  "phoneNumbers": ["{{ doc.mobile_no or doc.contact_mobile }}"],
  "textMessage": {
    "text": "Reminder: {{ doc.customer_name }}, your invoice {{ doc.name }} for {{ doc.grand_total }} is due on {{ doc.due_date }}."
  }
}
```

**Payment received (Payment Entry):**

```json
{
  "phoneNumbers": ["{{ doc.party_phone or doc.contact_phone }}"],
  "textMessage": {
    "text": "Payment of {{ doc.paid_amount }} received from {{ doc.party_name }} for {{ doc.remarks }}."
  }
}
```

**Order confirmation (Sales Order):**

```json
{
  "phoneNumbers": ["{{ doc.contact_mobile }}"],
  "textMessage": {
    "text": "Order {{ doc.name }} confirmed! Total: {{ doc.grand_total }}. Thank you {{ doc.customer_name }}!"
  }
}
```

**Delivery notification (Delivery Note):**

```json
{
  "phoneNumbers": ["{{ doc.contact_mobile }}"],
  "textMessage": {
    "text": "Dear {{ doc.customer_name }}, your order {{ doc.name }} has been dispatched and will be delivered soon."
  }
}
```

## Step 6: Save and test

1. Click **Save** on the webhook.
2. Create or submit a Sales Invoice in ERPNext.
3. Check the webhook log: **Setup > Advanced > Webhook Request Log**.
4. Check the SMS Gateway logs:

```bash
docker compose logs -f sms-gateway
# "POST /api/3rdparty/v1/message" → 202 (success)
# or "401 Unauthorized" (wrong credentials)
```

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Wrong username/password or Base64 encoding | Re-encode credentials (Step 1) and update the header |
| Connection refused / timeout | Gateway not reachable from ERPNext | `docker compose ps`, `curl http://SERVER_IP:3000/health`, `sudo ufw allow 3000` |
| Message stuck "Pending" | Android app offline | Check the app shows **Online** and has network access |
| `textMessage` field error | Wrong JSON structure | Use `textMessage.text` (see [Troubleshooting](Test-and-Troubleshoot)) |

## Next steps

- [Enterprise automation](ERPNext-Enterprise-SMS) — balance reminders, overdue alerts, payment confirmations
- [API Reference](API-Reference)
