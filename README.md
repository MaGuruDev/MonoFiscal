# MaGuru MonoFiscal — Monobank ПРРО Fiscal Integration for Magento 2

Automatic Ukrainian ПРРО (Програмний реєстратор розрахункових операцій) fiscal receipt integration via Monobank Acquiring. Fetches, stores, and displays fiscal check links after each successful payment. Supports basket order injection for itemized fiscal receipts, fiscalization on returns, retry of failed checks, and customer email notification.

**Requires:** `maguru/module-mono-core` + `maguru/module-mono-payment`

---

## Requirements

| Component | Version |
|-----------|---------|
| Magento Open Source / Adobe Commerce | 2.4.4+ |
| PHP | 8.1+ |
| MaGuru MonoCore | ^1.0 |
| MaGuru MonoPayment | ^1.0 |

---

## Installation

```bash
composer require maguru/module-mono-core maguru/module-mono-payment maguru/module-mono-fiscal
bin/magento module:enable MaGuru_MonoCore MaGuru_MonoPayment MaGuru_MonoFiscal
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

---

## Configuration

**Stores → Configuration → MaGuru → Monobank Fiscal (ПРРО)**

| Field | Description |
|-------|-------------|
| Enabled | Enable/disable fiscal integration |
| Send Basket Order | Include itemized product list (`basketOrder`) in invoice for ПРРО receipts |
| Email Fiscal Check | Send customer an email with the fiscal receipt link (taxUrl) after payment |

---

## Features

### Automatic Fiscal Check Fetch
- After every successful Monobank payment, calls `GET /api/merchant/invoice/fiscal-checks`
- Saves check ID, status, type, source (Checkbox/MonoPay), tax URL, and PDF (base64) to `mono_fiscal_check` table
- Upsert logic — safe to re-run; existing checks are updated, not duplicated

### Basket Order Injection (Itemized ПРРО)
- Injects `basketOrder[]` into the invoice payload at creation time
- Each item: `{name, qty, sum (kopecks), code (SKU), unit, tax[]}`
- Activates only when **Send Basket Order** is enabled

### Fiscalization on Returns (Credit Memo)
- Injects `items[]` into the cancel/refund payload
- Allows Monobank to issue ПРРО return receipts automatically

### Customer Email Notification
- After payment success, sends customer an email with a link to their fiscal receipt on the DPS (ДПС) portal
- Template: `Monobank Fiscal Check Notification` — customizable in **Marketing → Email Templates**
- Fail-safe: email errors are logged but do not affect payment processing

### Retry Failed Checks
- Cron runs every 6 hours, finds checks with `status = failed`, re-fetches from Monobank
- Handles transient API failures without manual intervention

### Admin Grid
- **System → Monobank → Fiscal Checks** — all fiscal checks with status, type, source, tax URL link
- Filter by status, invoice ID, date range; CSV export

### Order View Block
- Fiscal checks table embedded in the Magento admin order view
- Shows check ID, status, type, source, direct link to ДПС receipt

---

## REST API

```
GET  /V1/mono/fiscal/order/:orderId/checks          [admin]  — get fiscal checks for an order
POST /V1/mono/fiscal/invoice/:invoiceId/fetch       [admin]  — manually trigger fetch for an invoice
```

---

## How It Works

```
Payment success
    → mono_payment_invoice_success event
        → FetchFiscalCheckAfterSuccess  (1st observer)
              GET /api/merchant/invoice/fiscal-checks
              → upsert mono_fiscal_check
        → EmailFiscalCheckAfterSuccess  (2nd observer, runs after fetch)
              find taxUrl in mono_fiscal_check
              → send email to customer
```

---

## Tests

```bash
bin/clinotty php vendor/bin/phpunit -c app/code/MaGuru/MonoFiscal/Test/Unit/phpunit.xml
```

49 unit tests · 77 assertions · PHPStan Level 8 ✅

---

## Support

- Email: maguru.sup@gmail.com
- Issues: via Magento Marketplace order page

---

## License

Proprietary — one-time license per domain
