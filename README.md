# Apple Global Sales Analytics

A data engineering and analytics project that analyses Apple's global product sales across 47 countries (2022–2024) to identify strategies for improving sales performance and market expansion.

## Business Questions

1. Which Apple products should be prioritised to drive revenue?
2. What is the most effective sales channel strategy across different markets?
3. Which markets present the greatest growth opportunities for Apple?

## Project Architecture

```
Raw Sources
    │
    ├── apple_global_sales_dataset.csv  (MinIO: apple-sales bucket)
    └── world_population_by_country.json  (local / HTTP)
    │
    ▼
Apache NiFi  (ingestion flows)
    │
    ├── Flow A — Apple Sales CSV:  ListS3 → FetchS3Object → PutS3Object (raw) → ConvertRecord CSV→JSONL → PutS3Object (curated)
    └── Flow B — Population JSON:  GetFile / InvokeHTTP → PutS3Object (curated)
    │
    ▼
MinIO  (S3-compatible object store, localhost:9000)
    ├── apple-sales/raw/apple_sales/ingest_date=<date>/
    ├── apple-sales-processed/curated/apple_sales/ingest_date=<date>/
    └── worldpopulation/curated/dim_population/ingest_date=<date>/
    │
    ▼
Apache Spark + PySpark  (apple-sales-project.ipynb)
    ├── Data cleaning & type casting
    ├── Population-normalised market analysis (total & urban)
    ├── Linear Regression (log-transformed target, R² ≈ 0.64)
    ├── Random Forest (comparison model)
    └── Market similarity via GraphFrames
```

## Repository Structure

```
├── nifi/
│   ├── Apple_Analytics_MinIO_Ingestion.json   # NiFi flow: MinIO → MinIO (Flow A + B)
│   └── Apple_CSV_Ingestion_PG.json            # NiFi flow: Bronze / Silver ingestion
├── data/
│   └── world_population_by_country.json       # World population reference data
├── apple-sales-project.ipynb             # Main analysis notebook
├── requirements.txt                           # Python dependencies
├── .gitignore
└── README.md
```

> **Note on the sales dataset:** `apple_global_sales_dataset.csv` is sourced from Kaggle and is not redistributed in this repository. Download it from [here](https://www.kaggle.com/datasets/ashyou09/apple-global-product-sales-dataset) and place it in your MinIO `apple-sales` bucket before running the NiFi flows.

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Apache NiFi | 2.0.0 | For ingestion flows |
| MinIO | Latest | S3-compatible, run on `localhost:9000` |
| Apache Spark | 3.5.x | PySpark included |
| GraphFrames | 0.8.3-spark3.5 | Loaded automatically via `PYSPARK_SUBMIT_ARGS` |
| Python | 3.8+ | See `requirements.txt` |

## Setup & Usage

### 1. Start MinIO

Start MinIO locally and create the following buckets:

- `apple-sales`
- `apple-sales-processed`
- `worldpopulation`

Set your own access key, secret key, and endpoint when configuring MinIO. You will need to update these credentials in two places:
- The NiFi `AWSCredentialsProviderControllerService` (inside the imported flow)
- The Spark configuration block at the top of the notebook

### 2. Upload the source CSV to MinIO

Place `apple_global_sales_dataset.csv` into the `apple-sales` bucket so NiFi can pick it up via `ListS3`.

### 3. Import NiFi flows

1. Open the NiFi UI (typically `http://localhost:8080/nifi`).
2. Drag a **Process Group** onto the canvas.
3. Click **Browse** and import `nifi/Apple_Analytics_MinIO_Ingestion.json` (or `Apple_CSV_Ingestion_PG.json`).
4. Enable the `AWSCredentialsProviderControllerService` controller service with your MinIO credentials.
5. Start the flow. Flow A runs on a 60-second timer; Flow B runs every 24 hours (or via HTTP on a 1-minute timer using `InvokeHTTP`).

### 4. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the notebook

```bash
jupyter notebook apple-sales-project.ipynb
```

Update `IngestDate` at the top of the notebook to match the date on which you ran the NiFi flows:

```python
IngestDate = "2026-03-12"   # change to your ingest date
```

## Analysis Summary

The notebook is structured as follows:

| Section | Description |
|---|---|
| 1. Setup | Spark session, MinIO config, data load |
| 2. Data Cleaning | Type casting, null handling, deduplication |
| 3. Apple Dataset Analysis | Revenue and unit trends by country |
| 4. Data Join | Apple sales + world population |
| 5. Market Analysis | Per-capita and per-urban-capita rankings |
| 6. Linear Regression | Log-transformed revenue model (R² ≈ 0.64) |
| 7. Random Forest | Comparison model |
| 8. Model Comparison | LR vs RF across train / test / reserved |
| 9. Final Insights | Feature importance, top/bottom markets, recommendations |

### Key Findings

- **Premium hardware drives revenue:** Mac, iPhone, and iPad are the strongest revenue predictors; accessory-heavy markets generate lower revenue.
- **Discounting is not effective:** Higher discount levels correlate with weaker markets, reinforcing Apple's premium pricing strategy.
- **Direct channels outperform:** Apple Store and online channels correlate with stronger revenue; carrier and third-party channels dominate in under-penetrated markets.
- **High-penetration markets:** Smaller, high-income economies (Finland, New Zealand, Denmark) rank highest in revenue and units per urban capita.
- **Growth opportunities:** Large-population markets (India, China) show significant untapped potential despite lower per-capita figures.

### Recommendations

1. **Expand ecosystem adoption in underperforming markets** — promote multi-device bundles (iPhone + Apple Watch + Accessories) to mirror the patterns seen in top-performing markets.
2. **Strengthen direct channels in mature markets** — invest in flagship Apple Stores and Apple.com to deepen brand loyalty and margin.
3. **Leverage carrier partnerships in emerging markets** — use carrier distribution as the entry point in large-population markets before transitioning to retail expansion.

## Data Sources

- Apple Global Product Sales Dataset — [Kaggle](https://www.kaggle.com/datasets/ashyou09/apple-global-product-sales-dataset)
- World Population by Country — [sharmadhiraj/free-json-datasets](https://github.com/sharmadhiraj/free-json-datasets/blob/master/docs/demographics-population/world_population_by_country.json)
