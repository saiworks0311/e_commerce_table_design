# E-Commerce Performance Intelligence

![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Matplotlib-3776AB?style=flat-square)
![BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811?style=flat-square&logoColor=black)

## 2. Project Overview

E-Commerce Performance Intelligence analyzes 2024–2025 Indian e-commerce sales (in INR) across `24,975` cleaned orders, `2,000` known customers, `100` products, and `20` regional locations. A modular Python pipeline cleans raw CSV exports into a star schema and generates analytical charts, complemented by Power BI views, a written output guide (`docs/Analysis_Outputs.docx`), and a 7-slide summary deck (`presentation/Sales_Performance_Summary.pptx`).

E-commerce managers and commercial analysts need reliable visibility into whether discounting drives incremental profit or erodes margins, which product categories carry profit versus volume, and whether regional differences reflect true demand or store/state footprint size.

## 3. Business Problem

When order data arrives with duplicate rows, missing IDs, negative quantities, invalid dates, and misclassified categories, leadership reporting risks inaccurate KPIs. Beyond data hygiene, this analysis addresses four business questions:
- Is top-line revenue growing, flat, or declining between 2024 and 2025?
- At what discount threshold do orders begin generating negative profit?
- Which product categories produce strong volume but weak margins?
- Why does the Central region trail other regions in total profit?

## 4. Project Objectives

- Automate reproducible cleaning of raw customer, product, region, and order CSVs while quarantining rejected records into `rejected_orders.csv`.
- Construct a clean star-schema CSV layer (`fact_orders` + `dim_customer`, `dim_product`, `dim_region`, `dim_date`).
- Compute KPIs and generate profit/discount/state diagnostic charts via `scripts/analyze.py`.
- Reconcile Python cleaning outputs against the original Power BI dashboard visuals and document findings in Word and PowerPoint deliverables.

## 5. Dataset Information

| File | Location | Verified Dimensions | Notes |
| --- | --- | --- | --- |
| `customers_raw.csv` | `data/raw/` | 2,010 rows, 6 cols | 10 duplicate rows removed during cleaning |
| `orders_raw.csv` | `data/raw/` | 25,050 rows, 10 cols | Jan 2024 – Dec 2025; 75 rows quarantined |
| `products_raw.csv` | `data/raw/` | 100 rows, 6 cols | 12 category inconsistencies corrected from `sub_category` |
| `regions_raw.csv` | `data/raw/` | 20 rows, 4 cols | State, city, and region mapping |
| `dim_customer.csv` | `data/clean/` | 2,000 rows, 7 cols | Deduplicated with derived `age_group` |
| `dim_product.csv` | `data/clean/` | 100 rows, 12 cols | Preserves audit columns, `unit_margin`, `gross_margin_pct` |
| `dim_region.csv` | `data/clean/` | 20 rows, 4 cols | Cleaned region dimension including `city` |
| `dim_date.csv` | `data/clean/` | 731 rows, 7 cols | Full 2024–2025 calendar (includes leap day 2024) |
| `fact_orders.csv` | `data/clean/` | 24,975 rows, 11 cols | Valid orders linked via integer `order_date_key` |
| `rejected_orders.csv` | `data/clean/` | 75 rows, 11 cols | Excluded duplicates, negative quantities, and invalid dates with `reason` |

- **Dataset Source:** Not explicitly cited in the repository. Currency is INR; dates span January 2024 – December 2025.
- **Data Limitations:** 60 valid orders have blank customer IDs mapped to placeholder `C00000` (which has no matching row in `dim_customer.csv`); 15 negative-quantity rows are excluded rather than confirmed as returns.

## 6. Technology Stack

| Category | Tools | Purpose |
| --- | --- | --- |
| Programming | Python 3 | Modular ETL runner (`run_all.py`) and analytics scripts |
| Database | Not applicable | CSV-based star schema (no RDBMS server required) |
| Data Processing | `pandas` | Deduplication, imputation, category correction, audit quarantine |
| Analytics | Python (`pandas`) | Discount-band margin analysis, regional/state normalization, KPI rollups |
| Visualization | Power BI (`.pbip` pointer), `matplotlib` | Dashboard screenshots (`images/`) and analytical PNG charts |
| Automation / AI | Not applicable | Not used in this project |

## 7. Project Workflow / Methodology

1. **Dimension Cleaning (`clean_customers.py`, `clean_products.py`, `clean_regions.py`)**: Deduplicate customers (`2,010 -> 2,000`), fix 12 product categories using sub-category rules with full audit flags, and standardize regions.
2. **Date Dimension Generation (`build_dim_date.py`)**: Generate a 731-day continuous calendar for 2024–2025 with integer `date_key`, quarter, month name, and year.
3. **Fact Cleaning & Quarantine (`clean_orders.py`)**: Replicate Power Query M cleaning rules in Python—remove 50 duplicates, exclude 15 negative quantities and 10 invalid dates into `rejected_orders.csv`, recover 35 blank product IDs via unit cost, and assign 60 blank customer IDs to `C00000`.
4. **Orchestration & Analysis (`run_all.py`, `analyze.py`)**: Execute the pipeline end to end, compute KPIs, and export analytical charts (`margin_by_discount.png`, `profit_per_state.png`, `profit_by_region.png`).
5. **Reporting (`powerbi/`, `docs/`, `presentation/`)**: Document verified outputs in `docs/Analysis_Outputs.docx` and `presentation/Sales_Performance_Summary.pptx`.

```mermaid
flowchart LR
    A[data/raw CSVs] --> B[Dimension Cleaners<br/>Customers, Products, Regions]
    A --> C[clean_orders.py<br/>Audit & Quarantine]
    B & C --> D[build_dim_date.py]
    D --> E[data/clean<br/>Star Schema CSVs]
    C --> F[rejected_orders.csv<br/>75 rows]
    E --> G[analyze.py<br/>KPIs & Charts]
    E --> H[Power BI Dashboard<br/>& Decks]
```

## 8. Data Analysis and Technical Implementation

- **Star Schema Structure:** One fact table (`fact_orders`) joined to four dimensions (`dim_date`, `dim_customer`, `dim_product`, `dim_region`), matching `images/schema_erd.png` with documented deviations:
  - `dim_date` uses integer `date_key` and omits `day_of_week` / `is_weekend`.
  - `fact_orders` excludes anomalous rows into `rejected_orders.csv` instead of keeping an `is_return_or_anomaly` flag.
  - `dim_product` retains raw/standardized audit columns and margin metrics; `dim_region` retains `city`.
- **Audit-Preserving Data Cleaning:**

| Data Issue | Rows Affected | Action Taken |
| --- | ---: | --- |
| Duplicate customers | 10 | Removed |
| Duplicate orders | 50 | Removed (logged to `rejected_orders.csv`) |
| Negative quantity | 15 | Excluded (logged to `rejected_orders.csv`) |
| Invalid order date | 10 | Excluded (logged to `rejected_orders.csv`) |
| Blank `product_id` | 35 | Recovered from unit cost |
| Blank `customer_id` | 60 | Assigned to `C00000` |
| Wrong product category | 12 | Corrected using `sub_category` |

## 9. Key Findings and Insights

All headline figures and discount-tier breakdowns below were independently recomputed from `data/clean/fact_orders.csv` and match `docs/Analysis_Outputs.docx` and `presentation/Sales_Performance_Summary.pptx`.

| KPI | Verified Value |
| --- | ---: |
| Total Revenue | ₹2,95,03,491.52 (₹2.95 Cr) |
| Total Profit | ₹67,61,537.87 (₹67.6 L) |
| Profit Margin | 22.92% |
| Valid Orders | 24,975 |
| Units Sold | 48,079 |
| Known Customers | 2,000 |
| Average Order Value | ₹1,181 |
| Loss-Making Orders | 570 |

### Discount Rate vs. Profit Margin (Verified)

| Discount | Orders | Share | Revenue (INR) | Profit (INR) | Margin % | Loss-Making Orders |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0% | 10,507 | 42.1% | ₹1,31,12,466 | ₹35,32,826 | 26.94% | 0 |
| 5% | 6,216 | 24.9% | ₹74,46,072 | ₹17,34,698 | 23.30% | 0 |
| 10% | 5,001 | 20.0% | ₹55,48,471 | ₹10,52,093 | 18.96% | 0 |
| 15% | 2,474 | 9.9% | ₹26,11,395 | ₹3,68,345 | 14.11% | 309 |
| 20% | 777 | 3.1% | ₹7,85,087 | ₹73,576 | 9.37% | 261 |

- **Flat YoY sales:** 2025 revenue grew only `0.4%` over 2024; December 2025 was the highest month (`₹13.3 L`), while February 2025 (`₹10.9 L`) reflects fewer calendar days (`~₹38,900/day` vs. `₹40,400/day` average).
- **100% of loss-making orders occur at 15%–20% discounts:** Those two tiers represent just `13.0%` of orders but generate all `570` negative-profit orders without increasing units per order.
- **Regional context:** Central shows the lowest total profit primarily because it covers a single state; normalized per state, it trails North by `8%`.
- **Category spread:** `Furniture` leads margin (`25.3%`, `₹54.8 L` revenue), followed by `Clothing` (`23.5%`, `₹72.6 L`) and `Home & Kitchen` (`23.1%`, `₹71.3 L`), while `Office Supplies` carries the thinnest margin.

## 10. Dashboard / Application Preview

### Dashboard Overview & Components

![Dashboard Overview](images/dashboard_overview.png)
![KPI Cards](images/dashboard_kpis.png)
![Monthly Revenue Trend](images/dashboard_monthly_trend.png)
![Profit by Region](images/dashboard_region.png)
![Category Performance](images/dashboard_category.png)
![Top Products](images/dashboard_top_products.png)

### Analytical Charts, ERD & Execution Output

![Margin by Discount](images/margin_by_discount.png)
![Profit per State](images/profit_per_state.png)
![Schema ERD](images/schema_erd.png)
![Cleaning Run Output](images/run_cleaning_output.png)
![Analysis Run Output](images/run_analysis_output.png)

### Key Deliverables & Quick Links

| Deliverable | File |
| --- | --- |
| Analysis Output Guide | [`docs/Analysis_Outputs.docx`](docs/Analysis_Outputs.docx) |
| Summary Slide Deck (7 Slides) | [`presentation/Sales_Performance_Summary.pptx`](presentation/Sales_Performance_Summary.pptx) |
| Power BI Project Pointer | [`powerbi/VibeAnalysis_Sales.pbip`](powerbi/VibeAnalysis_Sales.pbip) |
| Python Pipeline & Analysis | [`scripts/run_all.py`](scripts/run_all.py) · [`scripts/clean_orders.py`](scripts/clean_orders.py) · [`scripts/analyze.py`](scripts/analyze.py) |
| Quarantine Audit File | [`data/clean/rejected_orders.csv`](data/clean/rejected_orders.csv) |

## 11. Business Recommendations / Practical Applications

Recommendations from `presentation/Sales_Performance_Summary.pptx` (hypotheses for testing, not implemented results):

1. **Test a 10% discount ceiling:** Pilot capping discounts at 10% to eliminate 15%–20% loss-making transactions while monitoring whether conversion or basket size drops.
2. **Review Office Supplies pricing and costs:** Prioritize margin audits on the highest-order, thinnest-margin category.
3. **Verify the 15 negative-quantity records:** Confirm with source-system owners whether they represent genuine customer returns (which should be modeled separately) or entry errors.

## 12. Project Structure

```text
E-Commerce-Performance-Intelligence/
├── data/
│   ├── raw/                        # Untouched raw CSVs (customers, orders, products, regions)
│   └── clean/                      # Star schema CSVs + rejected_orders.csv
├── docs/
│   └── Analysis_Outputs.docx
├── images/                         # 11 verified PNGs (dashboard, charts, ERD, run logs)
├── powerbi/
│   ├── VibeAnalysis_Sales.pbip
│   └── VibeAnalysis_Sales.Report/
│       └── definition.pbir         # Pointer file only (missing full Report/SemanticModel)
├── presentation/
│   └── Sales_Performance_Summary.pptx
├── scripts/
│   ├── run_all.py
│   ├── clean_customers.py
│   ├── clean_products.py
│   ├── clean_regions.py
│   ├── clean_orders.py
│   ├── build_dim_date.py
│   └── analyze.py
├── .gitignore
├── requirements.txt
└── README.md
```

## 13. How to Run the Project

### Prerequisites
- Python 3.x

### Setup & Execution
```bash
pip install -r requirements.txt
python scripts/run_all.py
```
(`requirements.txt` specifies `pandas` and `matplotlib`.)

- **Power BI note:** `powerbi/` only contains `VibeAnalysis_Sales.pbip` and `definition.pbir`. Opening the live report in Power BI Desktop requires copying the missing `VibeAnalysis_Sales.Report` and `VibeAnalysis_Sales.SemanticModel` directories locally and updating data-source paths to `data/clean/`.
- No API keys or database setup are required to run the Python pipeline.

## 14. Challenges and Key Design Decisions

- **Quarantine over silent drops:** Writing all `75` excluded rows with explicit `reason` labels into `rejected_orders.csv` preserves auditability without distorting KPI totals.
- **Unmatched guest placeholder:** Mapping `60` blank customer IDs to `C00000` avoids losing revenue (`orders_per_customer`: `12.49` with guest orders vs. `12.46` without), though it introduces an intentional orphan FK relative to `dim_customer.csv`.
- **Per-state normalization:** Reporting profit per state alongside total regional profit prevents misreading Central's single-state footprint as poor unit performance.

## 15. Limitations and Future Improvements

### Current Limitations
- Full Power BI report definition and semantic model folders are not committed under `powerbi/`, so the dashboard cannot be opened directly from a fresh clone.
- Dataset origin/provenance is undocumented.
- `C00000` has no corresponding row in `dim_customer.csv`.
- `requirements.txt` leaves package versions unpinned.

### Future Improvements
- Commit the complete `.pbix` or full PBIP `Report` + `SemanticModel` folders (or document why they are excluded).
- Add an explicit `"Unknown Customer"` row for `C00000` in `dim_customer.csv` to guarantee strict referential integrity.
- Pin dependency versions and note the source/synthetic status of the dataset.

## 16. Skills Demonstrated

- Modular Python ETL architecture with audit logging and quarantine tables
- Star-schema design and reconciliation across Python and Power BI
- Commercial margin, discount-band, and normalized regional profitability analysis
- Executive storytelling with synchronized charts, Word documentation, and slide deck

## 17. Author

**Sai Divyashree.B**  
GitHub: [https://github.com/saiworks0311](https://github.com/saiworks0311)
