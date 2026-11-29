# Changelog

All notable changes to this project will be documented in this file.

## [1.2.0] - 2026-11-29

### Added
- `SetConfig` node reading `$vars.API_BASE_URL` with fallback to the n8n Academy endpoint.
- `RemoveDuplicates` node deduplicating orders by `order_id`.
- `SummarizeNonDelivered` node replacing the no-op branch to count non-delivered orders by `status`.
- `HandleHTTPError` node connected to `continueErrorOutput` on all 4 HTTP nodes.
- Three canvas `stickyNote` blocks documenting triggers, processing, and outputs.

### Changed
- `SetOrderTotals` now uses null-safe `Number(...)` casting for `quantity` and `unit_price`.
- `SetReportMetadata` now rounds `average_order_total` to 2 decimal places.
- `ConvertToCSV` now outputs a dated filename (`sales-report-YYYY-MM-DD.csv`).

## [1.1.0] - 2026-11-29

### Added
- `TriggerSchedule` node for automated daily runs at 08:00.
- `ValidateOrdersPayload` and `EmptyPayloadHandler` nodes to guard against empty API responses.
- `retryOnFail` (`maxTries: 3`) on all HTTP Request nodes (`GetSalesData`, `SendOrders`, `SendAnalysis`, `SendReport`).
- `docker-compose.yml` and `.env.example` for one-command local n8n setup.
- `examples/sample-sales-data.json` and `examples/sample-report.csv` for offline testing and schema reference.
- `.github/workflows/validate.yml` CI workflow for JSON/n8n schema validation and secret hygiene checks.
- `CONTRIBUTING.md` and `CHANGELOG.md`.

## [1.0.0] - 2026-11-29

### Added
- Initial release of `Section 2 - Sales Data Pipeline` (`sales-data-pipeline.json`).
- `README.md`, `.gitignore`, and `LICENSE` (MIT).
