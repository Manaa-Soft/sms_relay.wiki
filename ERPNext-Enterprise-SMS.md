# ERPNext Enterprise SMS

A complete enterprise solution for customer SMS notifications using the SMS Gateway — automated **balance reminders**, **payment confirmations**, **invoice notifications**, **overdue alerts**, and **payment request links**, built with ERPNext Server Scripts and Scheduled Jobs (no custom app required).

> For the full-featured Frappe app (multi-device routing, Jinja templates, bulk messaging, delivery tracking, REST API), install [SMS Relay](https://github.com/Manaa-Soft/sms_relay).

## Features

| Feature | Description |
|---------|-------------|
| **Daily Balance Reminders** | Automatic SMS to customers with overdue invoices |
| **Payment Confirmations** | Instant SMS when payment is received |
| **Invoice Notifications** | SMS when invoice is created or submitted |
| **Overdue Alerts** | Escalating reminders at 7/14/30/60/90 days |
| **Payment Request Links** | SMS with payment instructions |

## Architecture

```
ERPNext (Frappe)                    SMS Gateway Server          Android Phone
┌─────────────────┐                ┌──────────────────┐        ┌──────────────┐
│ Sales Invoice    │──webhook────> │                  │        │              │
│ Payment Entry    │──webhook────> │  POST /message   │──poll─>│  Send SMS    │
│ Scheduled Job    │──script────>  │  (queue)         │        │  via SIM     │
│ (daily 9 AM)    │               │                  │        │              │
└─────────────────┘                └──────────────────┘        └──────────────┘
```

## Step 1: Configure SMS Gateway Settings in ERPNext

### 1.1 Custom fields on SMS Settings

Go to **Setup > Custom Field > SMS Settings** and add:

| Label | Fieldname | Type | Value |
|-------|-----------|------|-------|
| SMS Gateway Server URL | `sms_gateway_url` | Data | `http://192.168.1.15:3000` |
| SMS Gateway Username | `sms_gateway_username` | Data | `G9G_SA` |
| SMS Gateway Password | `sms_gateway_password` | Password | `swlnlea5h-bho2` |

> **Security note:** For production, prefer `site_config.json` or environment variables instead of storing passwords in the database.

## Step 2: Create the SMS sending Server Script

Go to **Setup > Server Script > New**:

| Field | Value |
|-------|-------|
| **Name** | `SMS Gateway API` |
| **Script Type** | `API` |
| **API Name** | `sms_gateway` |

```python
"""
SMS Gateway API - Enterprise SMS Sender for ERPNext
Handles all SMS sending through the private SMS Gateway server.
"""

import requests
import json
import frappe

# SMS Gateway Configuration
# Option 1: Read from SMS Settings custom fields (recommended)
# Option 2: Hardcode here (simpler but less flexible)

SMS_GATEWAY_URL = "http://192.168.1.15:3000"
SMS_USERNAME = "G9G_SA"
SMS_PASSWORD = "swlnlea5h-bho2"


def _get_config():
    """Get SMS Gateway configuration from SMS Settings or defaults."""
    try:
        settings = frappe.get_single("SMS Settings")
        url = getattr(settings, "sms_gateway_url", None) or SMS_GATEWAY_URL
        username = getattr(settings, "sms_gateway_username", None) or SMS_USERNAME
        password = getattr(settings, "sms_gateway_password", None) or SMS_PASSWORD
        return url, username, password
    except Exception:
        return SMS_GATEWAY_URL, SMS_USERNAME, SMS_PASSWORD


def _send_to_gateway(phone_number, message_text):
    """
    Send a single SMS via the SMS Gateway server.
    Returns dict with status and details.
    """
    url, username, password = _get_config()

    try:
        response = requests.post(
            f"{url}/api/3rdparty/v1/message",
            auth=(username, password),
            headers={"Content-Type": "application/json"},
            json={
                "phoneNumbers": [phone_number],
                "textMessage": {"text": message_text}
            },
            timeout=15
        )

        if response.status_code == 202:
            result = response.json()
            return {
                "success": True,
                "message_id": result.get("id"),
                "state": result.get("state"),
                "phone": phone_number
            }
        else:
            return {
                "success": False,
                "error": f"HTTP {response.status_code}: {response.text}",
                "phone": phone_number
            }

    except requests.exceptions.ConnectionError:
        return {"success": False, "error": "Cannot connect to SMS Gateway server", "phone": phone_number}
    except requests.exceptions.Timeout:
        return {"success": False, "error": "SMS Gateway server timeout", "phone": phone_number}
    except Exception as e:
        return {"success": False, "error": str(e), "phone": phone_number}


@frappe.whitelist()
def send_sms(number, message):
    """
    Send a single SMS.
    Usage:
        frappe.get_attr("sms_gateway.send_sms")("+967777715787", "Hello!")
    """
    if not number or not message:
        return {"success": False, "error": "Phone number and message are required"}

    number = str(number).strip()
    if not number.startswith("+"):
        number = "+" + number

    return _send_to_gateway(number, message)


@frappe.whitelist()
def send_bulk_sms(recipients, message):
    """Send SMS to multiple recipients. recipients: list of phone number strings."""
    return [_send_to_gateway(r, message) for r in recipients]


@frappe.whitelist()
def send_invoice_notification(docname, event="created"):
    """Send SMS notification for Sales Invoice events."""
    try:
        invoice = frappe.get_doc("Sales Invoice", docname)
    except frappe.DoesNotExistError:
        return {"success": False, "error": "Invoice not found"}

    phone = _get_customer_phone(invoice.customer)
    if not phone:
        return {"success": False, "error": "No phone number for customer"}

    if event == "created":
        message = (
            f"Dear {invoice.customer_name},\n"
            f"Sales Invoice {invoice.name} has been created.\n"
            f"Amount: {frappe.format_value(invoice.grand_total, {'fieldtype': 'Currency', 'options': invoice.currency})}\n"
            f"Due Date: {frappe.utils.formatdate(invoice.due_date, 'dd-MMM-yyyy')}\n"
            f"Thank you!"
        )
    elif event == "overdue":
        days_overdue = (frappe.utils.today() - str(invoice.due_date)).days if invoice.due_date else 0
        message = (
            f"Dear {invoice.customer_name},\n"
            f"Payment Reminder: Invoice {invoice.name} is {days_overdue} days overdue.\n"
            f"Amount Due: {frappe.format_value(invoice.outstanding_amount, {'fieldtype': 'Currency', 'options': invoice.currency})}\n"
            f"Please arrange payment at your earliest convenience.\n"
            f"Thank you!"
        )
    elif event == "payment_received":
        message = (
            f"Dear {invoice.customer_name},\n"
            f"Payment received for Invoice {invoice.name}.\n"
            f"Amount: {frappe.format_value(invoice.paid_amount, {'fieldtype': 'Currency', 'options': invoice.currency})}\n"
            f"Outstanding: {frappe.format_value(invoice.outstanding_amount, {'fieldtype': 'Currency', 'options': invoice.currency})}\n"
            f"Thank you for your payment!"
        )
    else:
        return {"success": False, "error": f"Unknown event: {event}"}

    return _send_to_gateway(phone, message)


@frappe.whitelist()
def send_balance_reminder():
    """
    Send balance reminders to all customers with overdue invoices.
    Designed to be called by a Scheduled Job (daily).
    """
    results = []

    overdue_invoices = frappe.db.sql("""
        SELECT
            si.name,
            si.customer,
            si.customer_name,
            si.outstanding_amount,
            si.due_date,
            si.currency,
            DATEDIFF(CURDATE(), si.due_date) as days_overdue
        FROM `tabSales Invoice` si
        WHERE si.status = 'Overdue'
        AND si.outstanding_amount > 0
        AND si.docstatus = 1
        AND si.due_date < CURDATE()
    """, as_dict=True)

    if not overdue_invoices:
        frappe.log_error("SMS Balance Reminder: No overdue invoices found", "SMS Gateway")
        return {"success": True, "message": "No overdue invoices", "count": 0}

    customer_invoices = {}
    for inv in overdue_invoices:
        customer_id = inv.customer
        if customer_id not in customer_invoices:
            customer_invoices[customer_id] = {
                "customer_name": inv.customer_name,
                "invoices": [],
                "total_due": 0,
                "oldest_overdue_days": 0
            }
        customer_invoices[customer_id]["invoices"].append(inv)
        customer_invoices[customer_id]["total_due"] += inv.outstanding_amount
        customer_invoices[customer_id]["oldest_overdue_days"] = max(
            customer_invoices[customer_id]["oldest_overdue_days"],
            inv.days_overdue
        )

    for customer_id, data in customer_invoices.items():
        phone = _get_customer_phone(customer_id)
        if not phone:
            frappe.log_error(f"SMS Reminder: No phone for customer {customer_id}", "SMS Gateway")
            continue

        invoice_list = "\n".join([
            f"  - {inv.name}: {frappe.format_value(inv.outstanding_amount, {'fieldtype': 'Currency', 'options': inv.currency})}"
            for inv in data["invoices"][:5]
        ])

        if len(data["invoices"]) > 5:
            invoice_list += f"\n  ... and {len(data['invoices']) - 5} more"

        total_formatted = frappe.format_value(
            data["total_due"],
            {"fieldtype": "Currency", "options": data["invoices"][0].currency}
        )

        message = (
            f"Dear {data['customer_name']},\n"
            f"Payment Reminder ({data['oldest_overdue_days']} days overdue):\n"
            f"Outstanding Invoices:\n{invoice_list}\n"
            f"Total Due: {total_formatted}\n"
            f"Please arrange payment. Thank you!"
        )

        result = _send_to_gateway(phone, message)
        result["customer"] = customer_id
        results.append(result)

        if result["success"]:
            frappe.get_doc({
                "doctype": "Comment",
                "comment_type": "Info",
                "reference_doctype": "Customer",
                "reference_name": customer_id,
                "content": f"SMS Balance Reminder sent: {result.get('message_id', 'N/A')}"
            }).insert(ignore_permissions=True)

    successful = sum(1 for r in results if r.get("success"))
    return {
        "success": True,
        "total_customers": len(customer_invoices),
        "sms_sent": successful,
        "sms_failed": len(results) - successful,
        "results": results
    }


@frappe.whitelist()
def send_payment_notification(docname):
    """Send SMS when payment is received."""
    try:
        payment = frappe.get_doc("Payment Entry", docname)
    except frappe.DoesNotExistError:
        return {"success": False, "error": "Payment not found"}

    phone = _get_customer_phone(payment.party_name)
    if not phone:
        return {"success": False, "error": "No phone number for customer"}

    if payment.party_type == "Customer":
        message = (
            f"Dear {payment.party_name},\n"
            f"Payment of {frappe.format_value(payment.paid_amount, {'fieldtype': 'Currency', 'options': payment.currency})} "
            f"received successfully.\n"
            f"Reference: {payment.name}\n"
            f"Date: {frappe.utils.formatdate(payment.posting_date, 'dd-MMM-yyyy')}\n"
            f"Thank you for your payment!"
        )
    else:
        return {"success": False, "error": "Not a customer payment"}

    result = _send_to_gateway(phone, message)

    if payment.references:
        for ref in payment.references:
            if ref.reference_doctype == "Sales Invoice":
                try:
                    invoice = frappe.get_doc("Sales Invoice", ref.reference_name)
                    if invoice.outstanding_amount <= 0:
                        thank_msg = (
                            f"Dear {invoice.customer_name},\n"
                            f"Invoice {invoice.name} has been fully paid!\n"
                            f"Thank you for your business."
                        )
                        _send_to_gateway(phone, thank_msg)
                except Exception:
                    pass

    return result


def _get_customer_phone(customer_name):
    """Get phone number from Customer doc or its linked Contact."""
    try:
        customer = frappe.get_doc("Customer", customer_name)

        if customer.mobile_no:
            return _clean_phone(customer.mobile_no)
        if customer.phone:
            return _clean_phone(customer.phone)

        contacts = frappe.get_all(
            "Dynamic Link",
            filters={"link_doctype": "Customer", "link_name": customer_name, "parenttype": "Contact"},
            fields=["parent"]
        )

        for contact_link in contacts:
            contact = frappe.get_doc("Contact", contact_link.parent)
            for phone in contact.phone_nos:
                if phone.is_primary_mobile:
                    return _clean_phone(phone.phone)
            for phone in contact.phone_nos:
                return _clean_phone(phone.phone)

    except Exception:
        pass

    return None


def _clean_phone(phone):
    """Clean and format phone number."""
    if not phone:
        return None
    phone = str(phone).strip().replace(" ", "").replace("-", "").replace("(", "").replace(")", "")
    if not phone.startswith("+"):
        phone = "+" + phone
    return phone
```

## Step 3: Create Webhooks for Real-Time Events

### 3.1 Sales Invoice — On Submit

Go to **Setup > Webhook > New**:

| Field | Value |
|-------|-------|
| **Name** | `SMS - Invoice Created` |
| **DocType** | `Sales Invoice` |
| **Webhook Do Event** | `on_submit` |
| **Request URL** | `http://192.168.1.15:8000/api/method/sms_gateway.send_invoice_notification` |
| **Request Method** | `POST` |
| **Request Structure** | `Form URL Encoded` |

**Webhook data:** `docname` = `{{ doc.name }}`, `event` = `created`

### 3.2 Payment Entry — On Submit

| Field | Value |
|-------|-------|
| **Name** | `SMS - Payment Received` |
| **DocType** | `Payment Entry` |
| **Webhook Do Event** | `on_submit` |
| **Request URL** | `http://192.168.1.15:8000/api/method/sms_gateway.send_payment_notification` |
| **Request Method** | `POST` |
| **Request Structure** | `Form URL Encoded` |

**Webhook data:** `docname` = `{{ doc.name }}`

## Step 4: Scheduled Job for Daily Balance Reminders

Go to **Setup > Scheduled Job Type > New**:

| Field | Value |
|-------|-------|
| **Name** | `Send SMS Balance Reminders` |
| **Method** | `sms_gateway.send_balance_reminder` |
| **Frequency** | `Daily` |
| **Time** | `09:00:00` (9 AM) |
| **Enabled** | Yes |

Alternative — in a custom app's `hooks.py`:

```python
scheduler_events = {
    "daily": [
        "sms_gateway.send_balance_reminder"
    ],
    "cron": {
        "0 9 * * *": [  # 9 AM daily
            "sms_gateway.send_balance_reminder"
        ],
        "0 14 * * *": [  # 2 PM daily (second reminder)
            "sms_gateway.send_balance_reminder"
        ]
    }
}
```

## Step 5: Overdue Invoice Reminders (escalating)

Go to **Setup > Server Script > New**:

| Field | Value |
|-------|-------|
| **Name** | `Overdue Invoice SMS Reminder` |
| **Script Type** | `API` |
| **API Name** | `overdue_reminder` |

```python
import frappe

@frappe.whitelist()
def check_and_send_overdue_reminders():
    """Check for overdue invoices and send SMS reminders at 7/14/30/60/90 days."""
    overdue = frappe.db.sql("""
        SELECT
            si.name,
            si.customer,
            si.customer_name,
            si.outstanding_amount,
            si.due_date,
            si.currency,
            DATEDIFF(CURDATE(), si.due_date) as days_overdue
        FROM `tabSales Invoice` si
        WHERE si.status = 'Overdue'
        AND si.outstanding_amount > 0
        AND si.docstatus = 1
        AND si.due_date < CURDATE()
        AND DATEDIFF(CURDATE(), si.due_date) IN (7, 14, 30, 60, 90)
        ORDER BY si.due_date ASC
    """, as_dict=True)

    if not overdue:
        return {"status": "no_overdue", "count": 0}

    sent_count = 0
    for inv in overdue:
        phone = frappe.get_attr("sms_gateway._get_customer_phone")(inv.customer)
        if not phone:
            continue

        message = (
            f"Dear {inv.customer_name},\n"
            f"OVERDUE NOTICE ({inv.days_overdue} days):\n"
            f"Invoice: {inv.name}\n"
            f"Amount Due: {frappe.format_value(inv.outstanding_amount, {'fieldtype': 'Currency', 'options': inv.currency})}\n"
            f"Original Due Date: {frappe.utils.formatdate(inv.due_date, 'dd-MMM-yyyy')}\n"
            f"Please pay immediately to avoid service interruption.\n"
            f"Thank you!"
        )

        result = frappe.get_attr("sms_gateway.send_sms")(phone, message)
        if result.get("success"):
            sent_count += 1

    return {"status": "completed", "overdue_count": len(overdue), "sms_sent": sent_count}
```

## Quick reference: all SMS triggers

| Trigger | When | Message type |
|---------|------|-------------|
| Sales Invoice — After Insert | Invoice created | Invoice details + amount |
| Sales Invoice — On Submit | Invoice submitted | Payment instructions |
| Sales Invoice — Overdue (daily cron) | 7/14/30/60/90 days overdue | Payment reminder |
| Payment Entry — On Submit | Payment received | Payment confirmation |
| Payment Request — After Insert | Payment request created | Payment link |
| Delivery Note — After Insert | Delivery completed | Delivery confirmation |

## Testing

From **Setup > Developer > Python Console**:

```python
# Test 1: Simple SMS
frappe.get_attr("sms_gateway.send_sms")("+967777715787", "Test from ERPNext!")

# Test 2: Invoice notification
frappe.get_attr("sms_gateway.send_invoice_notification")("ACC-SINV-2026-00198", "created")

# Test 3: Balance reminder (runs for ALL overdue invoices)
frappe.get_attr("sms_gateway.send_balance_reminder")()
```

From the command line:

```bash
bench --site your-site.local execute sms_gateway.send_balance_reminder
```

## Monitoring

- **Gateway logs:** `docker compose logs -f sms-gateway` — look for `"POST /api/3rdparty/v1/message"` → 202
- **ERPNext webhook logs:** **Setup > Webhook Request Log**
- **ERPNext error logs:** **Setup > Error Log** — filter by `SMS Gateway`
