# n8n Sales Data Pipeline

An automated sales data processing, regional aggregation, and CSV reporting workflow built with [n8n](https://n8n.io/) (originally created for the **n8n 101** course — *Section 2 - Sales Data Pipeline*).

## Overview

This workflow fetches raw sales order data from an API endpoint, calculates per-order totals, and processes the data across three parallel output streams:

1. **Processed Orders Submission** — Aggregates all enriched orders and posts them to the order processing endpoint.
2. **Regional Sales Analysis** — Filters for `delivered` orders, summarizes revenue metrics by `region`, and posts the aggregated regional analysis for validation.
3. **CSV Report Generation** — Attaches a generation timestamp to the regional summary, converts it into a CSV file, and uploads the binary report.

## Workflow Architecture

```mermaid
flowchart LR
    A[TriggerManual] --> B[GetSalesData]
    B --> C[SplitOrders]
    C --> D[SetOrderTotals]

    D --> E[AggregateOrders]
    E --> F[SendOrders]

    D --> G{FilterDelivered<br/>status == 'delivered'}
    G -- False --> H[No Operation, do nothing]
    G -- True --> I[SummarizeByRegion]
    I --> J[UpdateFieldNames]

    J --> K[AggregateRegions]
    K --> L[SendAnalysis]

    J --> M[SetReportMetadata]
    M --> N[ConvertToCSV]
    N --> O[SendReport]
```

## Workflow Nodes

| Node | Type | Purpose |
| :--- | :--- | :--- |
| `TriggerManual` | Manual Trigger | Starts the workflow manually. |
| `GetSalesData` | HTTP Request (`GET`) | Fetches raw sales orders from the `sales-data` webhook. |
| `SplitOrders` | Split Out | Splits the `orders` array into individual n8n items. |
| `SetOrderTotals` | Edit Fields (Set) | Extracts `order_id`, `customer_name`, `region`, `status`, and computes `order_total` (`quantity * unit_price`). |
| `AggregateOrders` | Aggregate | Re-aggregates all processed items into an `orders` array. |
| `SendOrders` | HTTP Request (`POST`) | Sends the `orders` payload to `process-orders`. |
| `FilterDelivered` | If | Filters items where `status` equals `"delivered"`. |
| `No Operation, do nothing` | No Op | Handles non-delivered orders. |
| `SummarizeByRegion` | Summarize | Groups delivered orders by `region` and calculates `sum`, `count`, and `average` of `order_total`. |
| `UpdateFieldNames` | Rename Keys | Renames `sum_order_total` to `order_totals` and `count_order_total` to `order_count`. |
| `AggregateRegions` | Aggregate | Combines regional summaries into a `regions` array. |
| `SendAnalysis` | HTTP Request (`POST`) | Sends the `regions` payload to `validate-analysis`. |
| `SetReportMetadata` | Edit Fields (Set) | Appends `report_generated` (`yyyy-MM-dd HH:mm:ss`) to each regional record (`retryOnFail` enabled). |
| `ConvertToCSV` | Convert to File | Converts the regional summary items into a CSV binary under the `report` property. |
| `SendReport` | HTTP Request (`POST`) | Uploads the `report` CSV binary to `send-report`. |

## Prerequisites

- An [n8n](https://n8n.io/) instance (Cloud or Self-Hosted).
- **HTTP Header Auth** credential configured in n8n (referenced in the workflow as `n8n Academy API Key`) for authenticating requests to the webhook endpoints:
  - `GET https://learn.app.n8n.cloud/webhook/course/n8n101/sales-data`
  - `POST https://learn.app.n8n.cloud/webhook/course/n8n101/process-orders`
  - `POST https://learn.app.n8n.cloud/webhook/course/n8n101/validate-analysis`
  - `POST https://learn.app.n8n.cloud/webhook/course/n8n101/send-report`

## Setup & Usage

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/MichaelHany23/n8n-sales-pipeline.git
   cd n8n-sales-pipeline
   ```
2. **Import the workflow into n8n**:
   - Open your n8n dashboard and create a new workflow.
   - Click the **⋮** menu (top right) → **Import from File...** and select [`sales-data-pipeline.json`](sales-data-pipeline.json).
3. **Configure credentials**:
   - Open `GetSalesData`, `SendOrders`, `SendAnalysis`, and `SendReport`.
   - Select or create your **Header Auth** credential (e.g., `n8n Academy API Key`).
4. **Run the workflow**:
   - Click **Execute workflow** (`TriggerManual`) to run the pipeline and inspect the output at each node.

## Repository Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
└── sales-data-pipeline.json
```

## License

This project is licensed under the [MIT License](LICENSE).
