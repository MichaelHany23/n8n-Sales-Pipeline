# n8n Sales Data Pipeline

[![Validate Workflow & Repository](https://github.com/MichaelHany23/n8n-sales-pipeline/actions/workflows/validate.yml/badge.svg)](https://github.com/MichaelHany23/n8n-sales-pipeline/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)](https://n8n.io/)

An automated sales data ingestion, regional aggregation, and CSV reporting workflow built with [n8n](https://n8n.io/) (originally created for the **n8n 101** course — *Section 2 - Sales Data Pipeline*, enhanced for production reliability and local Docker deployment).

## Overview

This workflow fetches raw sales order data from an API endpoint (manually or on a daily schedule), validates the payload, calculates per-order totals, and processes the data across three parallel output streams:

1. **Processed Orders Submission** — Aggregates all enriched orders and posts them to the order processing endpoint.
2. **Regional Sales Analysis** — Filters for `delivered` orders, summarizes revenue metrics by `region`, and posts the aggregated regional analysis for validation.
3. **CSV Report Generation** — Attaches a generation timestamp to the regional summary, converts it into a CSV file, and uploads the binary report.

## Workflow Architecture

```mermaid
flowchart LR
    A1[TriggerManual] --> CFG[SetConfig]
    A2[TriggerSchedule<br/>Daily 08:00] --> CFG
    CFG --> B[GetSalesData<br/>retry x3]
    B -- Error --> ERR[HandleHTTPError]
    B --> V{ValidateOrdersPayload<br/>orders.length > 0}
    V -- False --> E0[EmptyPayloadHandler]
    V -- True --> C[SplitOrders]
    C --> DUP[RemoveDuplicates<br/>by order_id]
    DUP --> D[SetOrderTotals]

    D --> E[AggregateOrders]
    E --> F[SendOrders<br/>retry x3]
    F -- Error --> ERR

    D --> G{FilterDelivered<br/>status == 'delivered'}
    G -- False --> ND[SummarizeNonDelivered<br/>count by status]
    G -- True --> I[SummarizeByRegion]
    I --> J[UpdateFieldNames]

    J --> K[AggregateRegions]
    K --> L[SendAnalysis<br/>retry x3]
    L -- Error --> ERR

    J --> M[SetReportMetadata<br/>timestamp + 2-decimal rounding]
    M --> N[ConvertToCSV<br/>sales-report-YYYY-MM-DD.csv]
    N --> O[SendReport<br/>retry x3]
    O -- Error --> ERR
```

## Workflow Nodes (21 Functional Nodes + 3 Canvas Sticky Notes)

| Node | Type | Purpose |
| :--- | :--- | :--- |
| `TriggerManual` | Manual Trigger | Starts the workflow manually. |
| `TriggerSchedule` | Schedule Trigger | Runs the pipeline automatically every day at `08:00`. |
| `SetConfig` | Edit Fields (Set) | Sets `api_base_url` from `$vars.API_BASE_URL` (falls back to the n8n Academy endpoint). |
| `GetSalesData` | HTTP Request (`GET`) | Fetches raw sales orders from `sales-data` (retries 3x; routes errors to `HandleHTTPError`). |
| `ValidateOrdersPayload` | If | Guards downstream nodes by verifying `orders.length > 0`. |
| `EmptyPayloadHandler` | No Op | Gracefully ends execution when the API returns an empty `orders` array. |
| `SplitOrders` | Split Out | Splits the `orders` array into individual n8n items. |
| `RemoveDuplicates` | Remove Duplicates | Deduplicates incoming orders by `order_id` to prevent double-counting. |
| `SetOrderTotals` | Edit Fields (Set) | Extracts `order_id`, `customer_name`, `region`, `status`, and safely computes `order_total`. |
| `AggregateOrders` | Aggregate | Re-aggregates all processed items into an `orders` array. |
| `SendOrders` | HTTP Request (`POST`) | Sends the `orders` payload to `process-orders` (retries 3x; routes errors to `HandleHTTPError`). |
| `FilterDelivered` | If | Filters items where `status` equals `"delivered"`. |
| `SummarizeNonDelivered` | Summarize | Counts non-delivered orders grouped by `status` (e.g., `pending`, `cancelled`). |
| `SummarizeByRegion` | Summarize | Groups delivered orders by `region` and calculates `sum`, `count`, and `average` of `order_total`. |
| `UpdateFieldNames` | Rename Keys | Renames `sum_order_total` to `order_totals` and `count_order_total` to `order_count`. |
| `AggregateRegions` | Aggregate | Combines regional summaries into a `regions` array. |
| `SendAnalysis` | HTTP Request (`POST`) | Sends the `regions` payload to `validate-analysis` (retries 3x; routes errors to `HandleHTTPError`). |
| `SetReportMetadata` | Edit Fields (Set) | Appends `report_generated` (`yyyy-MM-dd HH:mm:ss`) and rounds `average_order_total` to 2 decimals. |
| `ConvertToCSV` | Convert to File | Converts regional summaries into `sales-report-YYYY-MM-DD.csv` under the `report` binary property. |
| `SendReport` | HTTP Request (`POST`) | Uploads the `report` CSV binary to `send-report` (retries 3x; routes errors to `HandleHTTPError`). |
| `HandleHTTPError` | Edit Fields (Set) | Captures `error_message`, `failed_at`, and `execution_id` for alerting (Slack/Email/Teams). |

## Quick Start (Docker)

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MichaelHany23/n8n-sales-pipeline.git
   cd n8n-sales-pipeline
   ```
2. **Create your environment file**:
   ```bash
   cp .env.example .env
   ```
   Update `N8N_ENCRYPTION_KEY` in `.env` with a strong random value.
3. **Start n8n locally**:
   ```bash
   docker compose up -d
   ```
   Open [http://localhost:5678](http://localhost:5678) in your browser.
4. **Import the workflow**:
   - In n8n, open **⋮** → **Import from File...** and select [`sales-data-pipeline.json`](sales-data-pipeline.json).
   - Configure the **Header Auth** credential (`n8n Academy API Key`) on `GetSalesData`, `SendOrders`, `SendAnalysis`, and `SendReport`.
5. **Run**:
   - Click **Execute workflow** (`TriggerManual`) or activate the workflow to enable `TriggerSchedule`.

## Sample Data & Schemas

Example payloads are provided in [`examples/`](examples/) so you can inspect the data contract or pin sample data in n8n for offline testing:

- **Input**: [`examples/sample-sales-data.json`](examples/sample-sales-data.json)
- **CSV Output**: [`examples/sample-report.csv`](examples/sample-report.csv)

## CI Validation

Every push and pull request runs [`.github/workflows/validate.yml`](.github/workflows/validate.yml), which verifies:
- All `.json` files parse cleanly.
- Root workflow JSON files contain valid `name`, `nodes`, `connections`, and `settings` fields.
- No `.env` file is committed to the repository.

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── validate.yml
├── examples/
│   ├── sample-report.csv
│   └── sample-sales-data.json
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docker-compose.yml
├── LICENSE
├── README.md
└── sales-data-pipeline.json
```

## Contributing & Changelog

- See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on modifying and validating workflow changes.
- See [CHANGELOG.md](CHANGELOG.md) for version history.

## License

This project is licensed under the [MIT License](LICENSE).
