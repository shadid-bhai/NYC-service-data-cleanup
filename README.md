# NYC 311 Service Requests — Data Cleaning Pipeline

A data-cleaning workflow built in Python (`pandas` and `numpy`) to audit, normalize, and prepare **NYC 311 Service Requests (2020–Present)** data for downstream analysis.

## Objective

This repository focuses specifically on **data cleaning and validation** rather than exploratory data analysis (EDA):
- Audit missingness, cardinality, and data types across columns.
- Drop sparse columns (`>90%` missing values) and exact duplicate rows.
- Standardize column names to `snake_case` and cast fields to appropriate types (`datetime64`, nullable `string`, nullable `Int64`).
- Detect and swap inverted `created_date` / `closed_date` timestamps (where `closed_date < created_date`), inspecting agency distribution first.
- Remove rows missing critical identifiers (`agency` is `NaN`), strip leading/trailing whitespace from string columns, and flag out-of-bounds NYC latitude/longitude coordinates.
- Serialize the cleaned dataset to a `.pkl` file for fast downstream loading.

## Dataset

Raw CSV files (~300 MB+) are **not** tracked in this repository due to GitHub file-size limits.

1. Download the dataset from **NYC Open Data** (*311 Service Requests from 2020 to Present*).
2. Place the CSV file in your local data directory (for example, `data/raw/311_Service_Requests_from_2020_to_Present_20261124.csv` or update the path inside the notebook).

## Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/](https://github.com/)shadid-bhai/NYC-service-data-cleanup.git
cd NYC-service-data-cleanup
