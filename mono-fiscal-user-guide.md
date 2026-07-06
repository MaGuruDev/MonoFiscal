# MaGuru Monobank Fiscal — User Guide

**Version:** 1.1.0  
**Compatible with:** Adobe Commerce / Magento Open Source 2.4.4 – 2.4.x  
**PHP:** 8.1 or higher  
**Requires:** MaGuru Monobank Payment  
**License:** Paid

---

## Overview

MaGuru Monobank Fiscal automates the fiscalization of Monobank payments in accordance with Ukrainian tax legislation. When a customer pays via Monobank, this module sends the itemized purchase basket and tax codes to Monobank so that a fiscal receipt is registered with the State Tax Service (ДПС). After registration, the receipt is fetched back and optionally emailed to the customer.

This module works entirely within the Monobank ecosystem — Monobank handles the tax service registration on your behalf using the basket data this module provides.

> **Scope:** MaGuru Monobank Fiscal only fiscalizes orders paid through **MaGuru Monobank Payment** (standard card payments). It does **not** cover orders paid via **MaGuru MonoChast** (Частинами / BNPL installments) — the two modules operate independently and are not integrated. If you need fiscal receipts for installment orders as well, contact us to discuss options.

---

## What It Does

- Automatically attaches an **itemized basket** (product list with quantities, prices, and tax codes) to every Monobank invoice at the moment of creation
- After successful payment, **fetches the fiscal check(s)** from Monobank and stores them in Magento
- Optionally **emails the fiscal receipt link** to the customer after payment
- Supports **UKTZED product codes** (Ukrainian commodity classification system) per product
- Provides an admin grid for viewing all fiscal receipts and downloading PDFs
- Shows fiscal receipts directly on the admin order view page

---

## Requirements

| Requirement | Version / Note |
|---|---|
| Adobe Commerce / Magento Open Source | 2.4.4 or higher |
| PHP | 8.1 or higher |
| MaGuru Monobank Payment | Must be installed and configured first |
| Monobank Acquiring | Fiscalization must be enabled on your Monobank account |

---

## Installation

```bash
composer require maguru/module-mono-fiscal
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

Verify:

```bash
bin/magento module:status MaGuru_MonoFiscal
```

### Message Queue Setup (required)

Fetching fiscal checks after a successful payment goes through Magento's message queue and **does nothing until a consumer is running**; Magento does not start consumers by itself.

Add the following to `app/etc/env.php`:

```php
'cron_consumers_runner' => [
    'cron_run' => true,
    'max_messages' => 200,
    'consumers' => [
        'mono_fiscal.check.fetch',
    ]
],
```

Magento's own cron will then run this consumer automatically — no extra process needed. If this is skipped, fiscal checks are never fetched automatically: the Fiscal Checks section in the order view stays empty and the customer email never sends, even though the check already exists on Monobank/Checkbox's side. Use the **Fetch Checks** button in the admin order view to retrieve checks manually while the queue is unconfigured.

---

## Configuration

Navigate to **Stores → Configuration → MaGuru → Monobank ПРРО Fiscal → General**.

| Setting | Description | Default |
|---|---|---|
| **Enabled** | Activates fiscal receipt integration | No |
| **Include BasketOrder (ПРРО)** | Attach the order item list to Monobank invoices | No |
| **Add fiscal check link to order email** | Send the fiscal receipt link to the customer after successful payment | No |
| **Checkbox Tax Rate IDs** | Comma-separated Checkbox ПРРО tax rate IDs applied to all order items by default | — |
| **Per-Product Tax Rate Attribute** | Product attribute code holding comma-separated tax rate IDs for that specific product; falls back to Checkbox Tax Rate IDs when empty. Use for catalogs with mixed VAT rates | — |
| **UKTZED Product Attribute Code** | Magento product attribute code that stores the UKTZED commodity code (leave blank if not used) | — |

---

## How Fiscalization Works

### Step 1 — Invoice Creation

When a customer places an order and a Monobank invoice is created, this module automatically adds the order's item list (basket) to the invoice request. Each item includes:

- Product name
- Quantity and unit
- Price (in kopecks as required by Monobank)
- Tax rate ID
- UKTZED code (if configured)

### Step 2 — Fiscal Registration

Monobank sends this basket to the State Tax Service (ДПС) and registers the fiscal receipt on your behalf. This happens automatically after a successful payment.

### Step 3 — Fetch Receipt

After payment, the module fetches the fiscal check(s) from Monobank and saves them in Magento. The receipt includes a fiscal code, a link to the tax service, and a PDF.

### Step 4 — Customer Notification (optional)

If **Add fiscal check link to order email** is enabled, the customer receives an email with a link to their fiscal receipt on the tax service website.

---

## Setting Up Tax Rate IDs

Tax Rate IDs are identifiers assigned by Monobank for the tax rates configured on your acquiring account (e.g., VAT 20%, VAT 7%, or no VAT).

**To find your Tax Rate IDs:**
1. Contact your Monobank acquiring manager
2. Ask for the list of configured tax rates and their corresponding IDs for your merchant account
3. Enter the appropriate ID(s) in the **Checkbox Tax Rate IDs** field

If all your products share the same tax rate, enter a single ID in **Checkbox Tax Rate IDs**. If you have multiple rates, create a product attribute holding the tax rate ID(s) per product, enter its code in **Per-Product Tax Rate Attribute**, and populate it on products that need a non-default rate — products left blank fall back to **Checkbox Tax Rate IDs** automatically.

---

## Setting Up UKTZED Codes

UKTZED (УКТЗЕД) is the Ukrainian commodity classification system. Certain product categories may require a UKTZED code on fiscal receipts.

**To configure UKTZED:**
1. Create a Magento product attribute (type: text) for the UKTZED code, if one does not already exist
2. Enter the attribute code in **UKTZED Product Attribute Code** in the Fiscal configuration
3. For products that require a UKTZED code, populate the attribute value on each product page

Products without a UKTZED value will be sent to Monobank without the code — this is acceptable for most product categories.

---

## Admin Panels

### Fiscal Checks Grid

**Monobank → Fiscal Checks**

A grid showing all fiscal receipts fetched from Monobank.

| Column | Description |
|---|---|
| **ID** | Internal record number |
| **Invoice ID** | Monobank invoice identifier |
| **Check ID** | Monobank fiscal check identifier |
| **Status** | Current receipt status (see below) |
| **Type** | `sale` or `return` |
| **Source** | `checkbox` or `monopay` — which system fiscalized the receipt |
| **Tax URL** | The receipt's URL on the State Tax Service website (text; not yet clickable in the grid) |
| **Created At** | When the receipt was first fetched |
| **Actions** | **Download PDF** and **View on DPS** links (shown only when available for that row) |

**Fiscal Check Statuses:**

| Status | Meaning |
|---|---|
| **new** | Receipt record created, awaiting Monobank to finalize registration |
| **process** | Registration in progress at the tax service |
| **done** | Receipt successfully registered with the tax service |
| **failed** | Receipt registration failed; retry is pending |

Use the **Filter by Status** dropdown to quickly find failed or pending receipts.

---

## Admin Order View

A **Monobank Fiscal Checks (ПРРО)** section appears on the Magento order view page for orders paid via Monobank. It shows:

- A table listing all fiscal receipts for the order (Check ID, Type, Status, Source, DPS link, PDF download)
- **Fetch Fiscal Checks** / **Refresh / Retry Checks** button — triggers an immediate fetch (or retry) of receipt data from Monobank for this order

---

## CLI Commands

| Command | Description |
|---|---|
| `bin/magento mono:fiscal:retry` | Retry all failed fiscal check fetches |
| `bin/magento mono:fiscal:retry --invoice-id=X` | Retry failed checks for a specific invoice |

---

## Frequently Asked Questions

**Q: What is fiscalization and why do I need it?**

Under Ukrainian law, retail transactions must be registered with the State Tax Service (ДПС) using a registered fiscal device or a registered ПРРО (software cash register). When you use Monobank Acquiring with fiscal receipt support, Monobank handles the tax service registration for you automatically — but only when you provide the itemized basket with correct tax codes. This module provides that basket.

---

**Q: A fiscal check shows "failed" status. What should I do?**

Click **Refresh / Retry Checks** in the admin order view, or run `bin/magento mono:fiscal:retry --invoice-id=X` from the command line. Before retrying, verify that your Tax Rate IDs are correctly configured — an invalid tax rate ID is the most common cause of registration failure.

---

**Q: What are Tax Rate IDs and how do I get them?**

Tax Rate IDs are identifiers for the VAT rates registered on your Monobank acquiring account. They are assigned by Monobank, not by the module. Contact your Monobank acquiring manager and ask for the list of your configured tax rates and their IDs. Common rates are VAT 20%, VAT 7%, and zero-rate. Enter the correct ID(s) in the **Checkbox Tax Rate IDs** configuration field.

---

**Q: My products do not have UKTZED codes. Will fiscalization still work?**

Yes. Leave the **UKTZED Product Attribute Code** field blank. Items will be sent to Monobank without UKTZED codes, which is acceptable for most general merchandise categories. UKTZED codes are primarily required for regulated categories such as excisable goods and food products.

---

**Q: Where can the customer see their fiscal receipt?**

- **Tax URL link:** opens the receipt on the State Tax Service website (`cabinet.tax.gov.ua`) where it can be publicly verified
- **PDF download:** a printable version of the fiscal receipt
- **Email:** if **Add fiscal check link to order email** is enabled, the customer receives a link via email after successful payment
- **Admin order view:** the store admin can access both links in the Fiscal Checks section

---

**Q: Does this module work with refunds / credit memos?**

Monobank generates a separate return fiscal receipt when a refund is processed. This module stores and displays return receipts alongside sale receipts in the Fiscal Checks grid and admin order view.

---

## Support

Before contacting support, please gather:

1. The Monobank Invoice ID and the Fiscal Check ID from the Fiscal Checks grid
2. The check status and any error information visible
3. Your configured Tax Rate IDs
4. Contents of `var/log/mono_fiscal.log` (and `var/log/mono_core.log` if Debug Logging is enabled in Monobank Core)

---

*MaGuru Monobank Fiscal — part of the MaGuru Monobank Integration Suite for Adobe Commerce*
