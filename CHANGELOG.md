# Changelog — MaGuru_MonoFiscal

## 1.0.1 — 2026-05-18

### Added
- `Controller/Adminhtml/Fiscal/IndexTest` (2 tests) — ADMIN_RESOURCE constant + execute() returns Backend Page with setActiveMenu + title 'Monobank Fiscal Checks'

## 1.0.0 — 2026-05-17

### Added
- `FiscalCheckService::fetchAndSave(invoiceId)` — `GET /api/merchant/invoice/fiscal-checks`; upsert by `check_id`; stores status, type, fiscalizationSource, taxUrl, pdf_data (base64)
- `FiscalCheckRepository` — save, getById, getByInvoiceId, getByStatus
- `FiscalCheckManagement` — getForOrder (REST), fetchAndGet (REST)
- **Observer** `FetchFiscalCheckAfterSuccess` → `mono_payment_invoice_success` — auto-fetch after payment
- **Observer** `AddBasketOrderToInvoice` → `mono_payment_before_invoice_create` — inject `basketOrder[]` (itemized ПРРО); amounts in kopecks; activated by `basket_order_enabled` flag
- **Observer** `AddFiscalizationItemsToCancel` → `mono_payment_before_invoice_cancel` — inject `items[]` for ПРРО return receipts
- **Observer** `EmailFiscalCheckAfterSuccess` → `mono_payment_invoice_success` (runs after FetchFiscalCheckAfterSuccess) — finds taxUrl, sends email via `TransportBuilder`; fail-safe (exceptions logged, not rethrown)
- Email template `mono_fiscal_check_email` → `view/email/fiscal_check.html`
- **Cron** `mono_fiscal_retry_failed_checks` (`0 */6 * * *`) — re-fetches checks with `status = failed`; skips empty invoiceId; logs per-check errors without stopping loop
- **Admin grid** `mono_fiscal_listing` — fiscal checks grid at `System → Monobank → Fiscal Checks`; SearchResult-based collection; filter by status/invoiceId/date; CSV export
- **Order view block** `FiscalInfo` — fiscal checks table in Magento admin order view with DPS receipt links
- **REST API** — `GET /V1/mono/fiscal/order/:orderId/checks`, `POST /V1/mono/fiscal/invoice/:invoiceId/fetch`
- DB table `mono_fiscal_check` (invoice_id, check_id, status, type, fiscalization_source, tax_url, pdf_data, created_at); unique index on (invoice_id, check_id)
- Config: `enabled`, `basket_order_enabled`, `email_fiscal_check`, `tax_rate_ids`, `uktzed_attribute`
- `Config::getDefaultTaxRateIds()` — parses CSV string → `int[]` Checkbox ПРРО tax IDs
- `Config::getUktzedAttribute()` — product attribute code for UKTZED commodity code
- `AddBasketOrderToInvoice` and `AddFiscalizationItemsToCancel` inject `tax[]` (Checkbox integer IDs) and `uktzed` per item; loaded from product via `ProductRepositoryInterface`, cached per SKU
- Virtual logger → `var/log/mono_fiscal.log`
- 47 unit tests, PHPStan Level 8
