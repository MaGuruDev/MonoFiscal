# Changelog — MaGuru_MonoFiscal

## 1.1.0 — 2026-07-02

### Added
- `Per-Product Tax Rate Attribute` config field (`mono_fiscal/general/tax_rate_attribute`) — product attribute code holding comma-separated Checkbox ПРРО tax rate IDs per SKU; falls back to `Default Tax Rate IDs` when empty for a given product. Needed for catalogs with mixed VAT rates (20%, 7%, 0%)
- **Download PDF** / **View on DPS** actions column in the `Fiscal Checks` admin grid (`System → Monobank → Fiscal Checks`) — previously read-only, required opening the related order to reach a check's PDF or DPS link

### Fixed
- **"Monobank Fiscal Checks" section never rendered in admin order view** — `FiscalInfo::getOrder()` read block `data('order')`, which nothing ever set, instead of the `Registry` `current_order` key used by the rest of the module's admin blocks
- **Download PDF link invisible in the normal case** — visibility condition only checked `pdf_data`, which is `null` whenever the PDF was successfully written to `pdf_path` on disk (the common path); now checks `pdf_path` too
- **Download PDF 404** — `getDownloadPdfUrl()` built the action URL as `downloadpdf`, which doesn't match the `DownloadCheckPdf` controller class (Magento's action router lowercases and compares full class names, not just camelCase-aware prefixes); corrected to `downloadcheckpdf`

### Changed
- Fiscal Checks table in admin order view restyled — fixed column widths, borders, and truncated `Check ID` (full UUID shown in a tooltip) so the 6-column table no longer overflows its container
- Added missing DocBlocks to `_construct()` overrides, `configure()`/helper methods in Console Commands, `Cron::execute()`, observer helper methods per project DocBlock conventions
- Documented required message queue consumer setup (`app/etc/env.php` → `cron_consumers_runner`) in README — without it, fiscal checks are never fetched automatically after payment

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
