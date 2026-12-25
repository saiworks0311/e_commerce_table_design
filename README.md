# E-Commerce Relational Database Design (MySQL)

![SQL](https://img.shields.io/badge/MySQL-Relational%20Schema-4479A1?style=flat-square)

## 2. Project Overview

This SQL project implements a normalized 5-table relational e-commerce database (`ecommerce`) in MySQL, populated with sample customers, products, orders, order items, and payments, followed by foundational analytical `SELECT` queries.

Junior data analysts and SQL learners can use this repository as a compact reference for translating a flat order concept into normalized tables linked with foreign keys and answering revenue, customer-spend, and order-status questions with `JOIN` and `GROUP BY`.

## 3. Business Problem

Storing customer, product, order, and payment details in a single flat table causes duplication and update anomalies. An e-commerce team needs a clean relational structure capable of answering:
- What is total collected payment revenue?
- Which products generate the highest revenue from delivered orders?
- Which customers have spent the most overall?
- Which products sell the highest unit volume?
- How many orders were cancelled?

## 4. Project Objectives

- Create a normalized MySQL database (`ecommerce`) with primary keys, auto-increment IDs, unique constraints, and foreign keys.
- Populate realistic sample records across all 5 tables in dependency order.
- Write clean multi-table `JOIN` and aggregation queries answering five core business questions.

## 5. Dataset Information

All data is defined directly in SQL `INSERT` scripts (`inserting_data.sql` and `insert_data_2.sql`):

| Table | Script | Verified Rows | Key Columns |
| --- | --- | ---: | --- |
| `customers` | `inserting_data.sql` | 20 | `customer_id` (PK), `name`, `email` (`UNIQUE`), `city`, `signup_date` |
| `products` | `insert_data_2.sql` | 20 | `product_id` (PK), `product_name`, `category` (`Clothing`, `Accessories`, `Stationery`), `price`, `stock` |
| `orders` | `insert_data_2.sql` | 20 | `order_id` (PK), `customer_id` (FK -> `customers`), `order_date`, `order_status` (`Delivered`, `Cancelled`, `Pending`) |
| `order_items` | `insert_data_2.sql` | 20 | `order_item_id` (PK), `order_id` (FK -> `orders`), `product_id` (FK -> `products`), `quantity` |
| `payments` | `insert_data_2.sql` | 15 | `payment_id` (PK), `order_id` (FK -> `orders`), `payment_mode`, `amount`, `payment_date` |

- **Source:** Synthetic/manual sample records authored for SQL practice (orders dated February 2025).
- **Data Limitations:** Small practice dataset (`15–20` rows per table); not intended for statistical inference or production benchmarking.

## 6. Technology Stack

| Category | Tools | Purpose |
| --- | --- | --- |
| Programming | SQL | DDL, DML, and analytical querying |
| Database | MySQL | Relational storage with FK integrity |
| Data Processing | Not applicable | Sample data loaded via SQL `INSERT` statements |
| Analytics | SQL (`JOIN`, `GROUP BY`, `SUM`, `COUNT`, `WHERE`) | Revenue, spend, volume, and cancellation reporting |
| Visualization | Not applicable | Terminal output snapshot saved in `Database_schema` |
| Automation / AI | Not applicable | Not used in this project |

## 7. Project Workflow / Methodology

1. **Schema Creation (`creating_tables.sql`)**: Create database `ecommerce` and 5 normalized tables with `PRIMARY KEY`, `AUTO_INCREMENT`, `UNIQUE`, and `FOREIGN KEY` constraints.
2. **Seed Customers (`inserting_data.sql`)**: Insert 20 customer records.
3. **Seed Catalog & Transactions (`insert_data_2.sql`)**: Insert 20 products, 20 orders, 20 order items, and 15 payments.
4. **Analytical Querying (`db_queries.sql`)**: Run inspection `SELECT *` checks followed by 5 aggregated business queries.

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--o{ order_items : contains
    products ||--o{ order_items : referenced_in
    orders ||--o{ payments : paid_by

    customers {
        int customer_id PK
        varchar name
        varchar email UK
        varchar city
        date signup_date
    }
    products {
        int product_id PK
        varchar product_name
        varchar category
        decimal price
        int stock
    }
    orders {
        int order_id PK
        int customer_id FK
        date order_date
        varchar order_status
    }
    order_items {
        int order_item_id PK
        int order_id FK
        int product_id FK
        int quantity
    }
    payments {
        int payment_id PK
        int order_id FK
        varchar payment_mode
        decimal amount
        date payment_date
    }
```

## 8. Data Analysis and Technical Implementation

- **Relational Integrity (`creating_tables.sql`):** Separates `orders` from `order_items` to model one-to-many line items cleanly and enforces `email UNIQUE` on `customers`.
- **Implemented Queries (`db_queries.sql`):**
  1. Total revenue from `payments`: `SUM(amount)`.
  2. Revenue by product for **delivered** orders (`order_items` joined to `products` and `orders`, filtered `WHERE order_status = 'Delivered'`).
  3. Total spend per customer (`customers` -> `orders` -> `payments`).
  4. Total units sold per product (`order_items` -> `products`).
  5. Count of cancelled orders (`WHERE order_status = 'Cancelled'`).

> **Accuracy correction:** The previous README described a different single-table schema (`ecom`, `orders`, `sellers`) and claimed transactions, views, stored procedures, triggers, subqueries, and CSV import/export. None of those exist in the repository's SQL files. This README documents only what is actually implemented.

## 9. Key Findings and Insights

Sample dataset totals verified directly from `insert_data_2.sql`:

| Metric | Verified Value |
| --- | ---: |
| Customers / Products | 20 / 20 |
| Orders Breakdown | 20 total (`15` Delivered, `3` Cancelled, `2` Pending) |
| Order Items | 20 |
| Recorded Payments | 15 payments totaling `₹21,225.00` |

## 10. Dashboard / Application Preview

This project has **no image screenshots** committed. The previous README embedded `![Database_Schema](Database_schema)`, which rendered as a broken image because `Database_schema` is actually a **UTF-8 plain-text CLI query output file**, not an image.

### Data-Grounded Visual Summary

> *Visual summary generated directly from this repository's verified source files.*

![MySQL ecommerce 5-Table ERD & Order Status Summary](images/ecommerce_erd_and_summary.svg)

### Key Deliverables & Quick Links

| Deliverable | File |
| --- | --- |
| Schema DDL | [`creating_tables.sql`](creating_tables.sql) |
| Seed Data Scripts | [`inserting_data.sql`](inserting_data.sql) · [`insert_data_2.sql`](insert_data_2.sql) |
| Analytical Queries | [`db_queries.sql`](db_queries.sql) |
| CLI Query Output Snapshot | [`Database_schema`](Database_schema) |

## 11. Business Recommendations / Practical Applications

Because the database holds synthetic practice records, it demonstrates schema modeling rather than real business trends. Its 5-table pattern generalizes directly to small retail order-management reporting and SQL training exercises.

## 12. Project Structure

```text
e_commerce_table_design/
├── creating_tables.sql             # Database & 5-table DDL with foreign keys
├── inserting_data.sql              # 20 customer INSERT rows
├── insert_data_2.sql               # Products (20), orders (20), order_items (20), payments (15)
├── db_queries.sql                  # Table inspection + 5 analytical SELECT queries
├── Database_schema                 # Plain-text MySQL CLI output dump (not an image)
└── README.md
```

## 13. How to Run the Project

### Prerequisites
- MySQL 8.x (and MySQL Workbench or `mysql` CLI)

### Setup & Execution
Run the SQL scripts strictly in dependency order:
```sql
SOURCE creating_tables.sql;
SOURCE inserting_data.sql;
SOURCE insert_data_2.sql;
SOURCE db_queries.sql;
```
Or execute each file sequentially inside MySQL Workbench. No API keys or environment files are required.

## 14. Challenges and Key Design Decisions

- **Normalized order line items:** Splitting `orders` and `order_items` avoids repeating customer/order metadata across multi-item orders.
- **Separating seed scripts:** Keeping `customers` in `inserting_data.sql` and dependent tables in `insert_data_2.sql` respects foreign-key insertion order.
- **Filtering delivered orders for product revenue:** `db_queries.sql` restricts product revenue calculations to `order_status = 'Delivered'`, avoiding inflation from cancelled orders.

## 15. Limitations and Future Improvements

### Current Limitations
- Small practice dataset (`15–20` rows per table).
- `Database_schema` is a misnamed plain-text CLI dump rather than an ERD image or `.sql` script.
- No views, CTEs, window functions, stored procedures, triggers, or CSV datasets are currently included.
- Previous README contained a double `# #` heading typo, a broken image link, and claims describing a different `ecom` database.

### Future Improvements
- Export an actual ERD diagram image (e.g., `images/erd.png`) from MySQL Workbench and rename `Database_schema` to `query_outputs.txt`.
- Add analytical queries using CTEs, window functions (`RANK`, running totals), and `LEFT JOIN` checks for unpaid or pending orders.
- Expand `db_queries.sql` with order-item price snapshots (`unit_price`) to protect historical revenue if catalog prices change.

## 16. Skills Demonstrated

- Relational database normalization (1NF–3NF concepts)
- MySQL DDL (`PRIMARY KEY`, `FOREIGN KEY`, `AUTO_INCREMENT`, `UNIQUE`, `DECIMAL`)
- Multi-table SQL `JOIN`s, filtering (`WHERE`), grouping (`GROUP BY`), and aggregations (`SUM`, `COUNT`)

## 17. Author

**Sai Divyashree.B**  
GitHub: [https://github.com/saiworks0311](https://github.com/saiworks0311)
