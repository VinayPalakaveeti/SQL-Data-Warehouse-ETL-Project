# Data Warehouse and Analytics Project

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/maruthi-vinay-kumar-palakaveeti-729244244/) [![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)](scripts) [![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge)](LICENSE) [![Built with Data With Baraa](https://img.shields.io/badge/Built_with-Data_With_Baraa-F5B301?style=for-the-badge)](https://github.com/DataWithBaraa/sql-data-warehouse-project)

A data warehouse in SQL Server that takes raw files from two systems, a CRM and an ERP, and turns them into one clean star schema, ready for analysis.

**In numbers:** 6 CSV files and 116,294 raw rows go in. One sales fact and two dimensions come out, covering 27,659 orders from December 2010 to January 2014.

**Want to run it? Go to [Run it yourself](#run-it-yourself).** It lists the scripts in order.

```
SQL-Data-Warehouse-ETL-Project/
├── datasets/               the six source files the project loads
│   ├── source_crm/         three files from the CRM system
│   └── source_erp/         three files from the ERP system
├── scripts/                the project scripts
│   ├── init_database.sql   creates the database: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the views for analysis
└── tests/                  checks the quality of the silver and gold data
```

This project follows the data warehouse course by **Baraa Khatib Salkini** ([Data With Baraa](https://www.youtube.com/@datawithbaraa)). The project structure, scripts and dataset come from his course.

<details>
<summary><b>The 45 chapters of the course</b>: the minute in Baraa's video and the files of each one</summary>

Links marked ↗ open outside this repository.

| # | Chapter | Video | Files |
|--:|:--|:--|:--|
| 1 | Intro | [0:00:00](https://youtu.be/9GVqKuTVANE?t=0) |  |
| 2 | Types of SQL Projects | [0:01:27](https://youtu.be/9GVqKuTVANE?t=87) |  |
| 3 | What is Data Warehouse | [0:02:50](https://youtu.be/9GVqKuTVANE?t=170) |  |
| 4 | What is ETL | [0:09:41](https://youtu.be/9GVqKuTVANE?t=581) | [ETL.png ↗](https://github.com/DataWithBaraa/sql-data-warehouse-project/blob/main/02_docs/ETL.png) |
| 5 | Project Materials | [0:20:29](https://youtu.be/9GVqKuTVANE?t=1229) | [the setup guide ↗](https://github.com/DataWithBaraa/sql-data-warehouse-project/tree/main/00_setup) |
| 6 | Project Plan Using Notion | [0:23:14](https://youtu.be/9GVqKuTVANE?t=1394) | [Notion template ↗](https://www.notion.com/templates/sql-data-warehouse-project) |
| 7 | Analyzing Requirements | [0:30:54](https://youtu.be/9GVqKuTVANE?t=1854) | [Project requirements](#-project-requirements) |
| 8 | Design The Data Architecture | [0:34:10](https://youtu.be/9GVqKuTVANE?t=2050) | [Data architecture](#-data-architecture) |
| 9 | Choose the Right Approach | [0:35:20](https://youtu.be/9GVqKuTVANE?t=2120) |  |
| 10 | Design the Layers of DWH | [0:40:43](https://youtu.be/9GVqKuTVANE?t=2443) | [data_layers.pdf ↗](https://github.com/DataWithBaraa/sql-data-warehouse-project/blob/main/02_docs/data_layers.pdf) |
| 11 | Draw the Architecture using Draw.io | [0:47:37](https://youtu.be/9GVqKuTVANE?t=2857) | [Data architecture](#-data-architecture) |
| 12 | Project Initialization | [0:56:00](https://youtu.be/9GVqKuTVANE?t=3360) |  |
| 13 | Define Naming Conventions | [0:56:56](https://youtu.be/9GVqKuTVANE?t=3416) | [naming_conventions.md ↗](https://github.com/DataWithBaraa/sql-data-warehouse-project/blob/main/02_docs/naming_conventions.md) |
| 14 | Prepare Your GIT Repository | [1:03:26](https://youtu.be/9GVqKuTVANE?t=3806) |  |
| 15 | Create Database & Schemas | [1:07:54](https://youtu.be/9GVqKuTVANE?t=4074) | [init_database.sql](scripts/init_database.sql) |
| 16 | Commit Code in Git Repo | [1:10:33](https://youtu.be/9GVqKuTVANE?t=4233) |  |
| 17 | Build Bronze Layer | [1:13:14](https://youtu.be/9GVqKuTVANE?t=4394) |  |
| 18 | Analyze Source Systems | [1:14:36](https://youtu.be/9GVqKuTVANE?t=4476) | [datasets](datasets) |
| 19 | Create DDL for Bronze Tables | [1:18:40](https://youtu.be/9GVqKuTVANE?t=4720) | [ddl_bronze.SQL](scripts/bronze/ddl_bronze.SQL) |
| 20 | Develop SQL Load Scripts | [1:24:21](https://youtu.be/9GVqKuTVANE?t=5061) | [proc_load_bronze.sql](scripts/bronze/proc_load_bronze.sql) |
| 21 | Create Bronze Stored Procedure | [1:32:18](https://youtu.be/9GVqKuTVANE?t=5538) | [proc_load_bronze.sql](scripts/bronze/proc_load_bronze.sql) |
| 22 | Document: Bronze Data Flow | [1:45:28](https://youtu.be/9GVqKuTVANE?t=6328) | [Data flow](#data-flow) |
| 23 | Build Silver Layer | [1:50:31](https://youtu.be/9GVqKuTVANE?t=6631) |  |
| 24 | Explore & Understand The Data | [1:52:08](https://youtu.be/9GVqKuTVANE?t=6728) | [data_integration.png ↗](https://github.com/DataWithBaraa/sql-data-warehouse-project/blob/main/02_docs/data_integration.png) |
| 25 | Create DDL for Silver Tables | [2:03:05](https://youtu.be/9GVqKuTVANE?t=7385) | [ddl_silver.sql](scripts/silver/ddl_silver.sql) |
| 26 | Clean & Load crm_cust_info | [2:06:52](https://youtu.be/9GVqKuTVANE?t=7612) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 27 | Clean & Load crm_prd_info | [2:22:03](https://youtu.be/9GVqKuTVANE?t=8523) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 28 | Clean & Load crm_sales_details | [2:42:48](https://youtu.be/9GVqKuTVANE?t=9768) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 29 | Clean & Load erp_cust_az12 | [2:59:38](https://youtu.be/9GVqKuTVANE?t=10778) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 30 | Clean & Load erp_loc_a101 | [3:08:38](https://youtu.be/9GVqKuTVANE?t=11318) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 31 | Clean & Load erp_px_cat_g1v2 | [3:14:16](https://youtu.be/9GVqKuTVANE?t=11656) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 32 | Create Silver Stored Procedure | [3:18:38](https://youtu.be/9GVqKuTVANE?t=11918) | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) |
| 33 | Document: Silver Data Flow | [3:24:29](https://youtu.be/9GVqKuTVANE?t=12269) | [Data flow](#data-flow) |
| 34 | Build Gold Layer | [3:28:09](https://youtu.be/9GVqKuTVANE?t=12489) |  |
| 35 | What is Data Modeling? | [3:29:39](https://youtu.be/9GVqKuTVANE?t=12579) |  |
| 36 | Star Schema vs. Snowflake Schema | [3:32:17](https://youtu.be/9GVqKuTVANE?t=12737) |  |
| 37 | Dimensions vs Facts | [3:34:06](https://youtu.be/9GVqKuTVANE?t=12846) |  |
| 38 | Explore the Business Objects | [3:35:10](https://youtu.be/9GVqKuTVANE?t=12910) |  |
| 39 | Create Dimension Customers | [3:39:04](https://youtu.be/9GVqKuTVANE?t=13144) | [ddl_gold.sql](scripts/gold/ddl_gold.sql) |
| 40 | Create Dimension Products | [3:55:30](https://youtu.be/9GVqKuTVANE?t=14130) | [ddl_gold.sql](scripts/gold/ddl_gold.sql) |
| 41 | Create Fact Sales | [4:02:43](https://youtu.be/9GVqKuTVANE?t=14563) | [ddl_gold.sql](scripts/gold/ddl_gold.sql) |
| 42 | Build The Star Schema Model | [4:08:48](https://youtu.be/9GVqKuTVANE?t=14928) | [Data model](#data-model) |
| 43 | Data Catalog | [4:13:58](https://youtu.be/9GVqKuTVANE?t=15238) | [data_catalog.md ↗](https://github.com/DataWithBaraa/sql-data-warehouse-project/blob/main/02_docs/data_catalog.md) |
| 44 | Data Flow | [4:16:40](https://youtu.be/9GVqKuTVANE?t=15400) | [Data flow](#data-flow) |
| 45 | End of Project | [4:21:45](https://youtu.be/9GVqKuTVANE?t=15705) |  |

</details>

---

## 🧱 Data Architecture

The warehouse follows the Medallion Architecture, with **Bronze**, **Silver** and **Gold** layers:

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        CRM["CRM<br/>3 CSV files"]
        ERP["ERP<br/>3 CSV files"]
    end
    subgraph DWH["SQL Server data warehouse"]
        B["Bronze<br/>raw data, as is<br/>6 tables"]
        S["Silver<br/>cleaned data<br/>6 tables"]
        G["Gold<br/>star schema<br/>3 views"]
    end
    subgraph USE["Use"]
        Q["SQL analysis"]
        R["Reports"]
    end
    CRM --> B
    ERP --> B
    B --> S
    S --> G
    G --> Q
    G --> R
    classDef source fill:#E8EEF5,stroke:#5B7083,color:#1B2733
    classDef bronze fill:#E3B58A,stroke:#8A5A2B,color:#2B1A0A
    classDef silver fill:#D5DAE0,stroke:#6B7580,color:#1B2026
    classDef gold fill:#F3D36B,stroke:#94750F,color:#2B2200
    class CRM,ERP,Q,R source
    class B bronze
    class S silver
    class G gold
```

1. **Bronze Layer**: Stores the raw data as is. A stored procedure loads the CSV files with `BULK INSERT`.
2. **Silver Layer**: Cleans, standardizes and normalizes the data. A stored procedure does a full load from bronze.
3. **Gold Layer**: Holds business-ready data as a star schema, built as views on top of silver.

Both load procedures empty each table before loading it, print how long each table took, and catch and print errors.

### Data flow

Where each gold view gets its data:

```mermaid
flowchart LR
    subgraph BL["Bronze"]
        b1["crm_cust_info"]
        b2["erp_cust_az12"]
        b3["erp_loc_a101"]
        b4["crm_sales_details"]
        b5["crm_prd_info"]
        b6["erp_px_cat_g1v2"]
    end
    subgraph SL["Silver"]
        s1["crm_cust_info"]
        s2["erp_cust_az12"]
        s3["erp_loc_a101"]
        s4["crm_sales_details"]
        s5["crm_prd_info"]
        s6["erp_px_cat_g1v2"]
    end
    subgraph GL["Gold"]
        g1["dim_customers"]
        g2["fact_sales"]
        g3["dim_products"]
    end
    b1 --> s1 --> g1
    b2 --> s2 --> g1
    b3 --> s3 --> g1
    b4 --> s4 --> g2
    b5 --> s5 --> g3
    b6 --> s6 --> g3
    classDef bronze fill:#E3B58A,stroke:#8A5A2B,color:#2B1A0A
    classDef silver fill:#D5DAE0,stroke:#6B7580,color:#1B2026
    classDef gold fill:#F3D36B,stroke:#94750F,color:#2B2200
    class b1,b2,b3,b4,b5,b6 bronze
    class s1,s2,s3,s4,s5,s6 silver
    class g1,g2,g3 gold
```

`fact_sales` also looks up its `customer_key` and `product_key` in the two dimensions.

### Data model

The gold layer is a star schema with one fact and two dimensions:

```mermaid
erDiagram
    direction LR
    dim_customers ||--o{ fact_sales : "customer_key"
    fact_sales }o--|| dim_products : "product_key"
    dim_customers {
        bigint customer_key PK
        int customer_id
        nvarchar customer_number
        nvarchar first_name
        nvarchar last_name
        nvarchar country
        nvarchar marital_status
        nvarchar gender
        date birthdate
        date create_date
    }
    fact_sales {
        nvarchar order_number
        bigint product_key FK
        bigint customer_key FK
        date order_date
        date shipping_date
        date due_date
        int sales_amount
        int quantity
        int price
    }
    dim_products {
        bigint product_key PK
        int product_id
        nvarchar product_number
        nvarchar product_name
        nvarchar category_id
        nvarchar category
        nvarchar subcategory
        nvarchar maintenance
        int cost
        nvarchar product_line
        date start_date
    }
```

---

## 🧹 What the Cleaning Fixes

The source files have real quality problems. The silver layer handles each one:

| Source file | Problem | Rows | Fix |
|:--|:--|--:|:--|
| `cust_info` | No customer ID, or an older duplicate | 10 | Keep only the latest record of each customer |
| `cust_info` | Extra spaces in names | 29 | Trim them |
| `prd_info` | End date is before the start date | 200 | Rebuild it from the start date of the next version |
| `sales_details` | Order date is not a valid date | 19 | Set it to `NULL` |
| `sales_details` | Sales is missing, or is not quantity × price | 23 | Calculate it again |
| `sales_details` | Price is missing or negative | 12 | Work it out from sales and quantity |
| `CUST_AZ12` | Customer ID has an extra `NAS` prefix | 11,042 | Remove it, so the ID matches the CRM |
| `CUST_AZ12` | Birthdate is in the future | 16 | Set it to `NULL` |
| `LOC_A101` | Customer ID has an extra dash | 18,484 | Remove it, so the ID matches the CRM |
| `LOC_A101` | Country is blank | 337 | Set it to `n/a` |

Codes also become readable values: `S` and `M` become Single and Married, and `DE`, `US` and `USA` become full country names.

Joining the two systems fills gaps too: 4,569 customers have no gender in the CRM, and the gold layer takes it from the ERP for 4,554 of them.

---

## 📊 Results

| Gold view | Rows | One row is |
|:--|--:|:--|
| `gold.dim_customers` | 18,484 | a customer, with CRM and ERP details together |
| `gold.dim_products` | 295 | a current product (older versions are left out) |
| `gold.fact_sales` | 60,398 | a product line in an order |

Every sales row matches a customer and a product.

An example of what the gold layer can answer, sales by category:

```sql
SELECT
    p.category,
    SUM(f.sales_amount) AS total_sales
FROM gold.fact_sales f
LEFT JOIN gold.dim_products p
    ON f.product_key = p.product_key
GROUP BY p.category
ORDER BY total_sales DESC;
```

| category | total_sales |
|:--|--:|
| Bikes | 28,316,272 |
| Accessories | 700,262 |
| Clothing | 339,716 |

Bikes bring in 96% of all sales.

**Known gap:** the 7 pedal products have no category, because their category ID (`CO_PE`) is not in the ERP category file. None of them has any sales.

---

## 📖 Project Overview

This project covers:

1. **The architecture:** a modern data warehouse with three layers, bronze, silver and gold.
2. **The ETL pipelines:** load the source files and move the data through the layers.
3. **The data model:** facts and dimensions, ready for reports.
4. **The analysis (next step):** answer business questions with SQL on top of the gold layer.

---

## 🔧 Important Links & Tools

- **SQL Server and SSMS:** [Baraa's setup guide](https://github.com/DataWithBaraa/sql-data-warehouse-project/tree/main/00_setup) has the links and every step.
- **[Git](https://github.com/):** to save and share the project.
- **[Mermaid](https://mermaid.js.org/):** the diagrams on this page are written as code.
- **[Notion template](https://www.notion.com/templates/sql-data-warehouse-project):** Baraa's project plan, ready to copy.

### Run it yourself

1. Install SQL Server and SSMS, then clone this repository.
2. In `scripts/bronze/proc_load_bronze.sql`, change the six file paths to the folder where you saved `datasets`.
3. Run the scripts in this order:

| # | Run | What it does |
|--:|:--|:--|
| 1 | [`init_database.sql`](scripts/init_database.sql) | Creates the `DataWarehouse` database and the three schemas |
| 2 | [`ddl_bronze.SQL`](scripts/bronze/ddl_bronze.SQL) | Creates the bronze tables |
| 3 | [`proc_load_bronze.sql`](scripts/bronze/proc_load_bronze.sql), then `EXEC bronze.load_bronze;` | Loads the CSV files |
| 4 | [`ddl_silver.sql`](scripts/silver/ddl_silver.sql) | Creates the silver tables |
| 5 | [`proc_load_silver.sql`](scripts/silver/proc_load_silver.sql), then `EXEC silver.load_silver;` | Cleans and loads the data |
| 6 | [`quality_checks_silver.sql`](tests/quality_checks_silver.sql) | Checks the silver data |
| 7 | [`ddl_gold.sql`](scripts/gold/ddl_gold.sql) | Creates the gold views |
| 8 | [`quality_checks_gold.sql`](tests/quality_checks_gold.sql) | Checks the gold data |

> **Warning:** `init_database.sql` deletes any database named `DataWarehouse` and creates it again. Back up your data first if you already have one.

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

### BI: Analytics & Reporting (Data Analysis)

#### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights empower stakeholders with key business metrics, enabling strategic decision-making.

---

## 🎓 Learn from Baraa

Thanks to **Baraa Khatib Salkini** for the course, the project structure and the dataset. If you want to build this project too, start with [his video](https://youtu.be/9GVqKuTVANE) and [his repository](https://github.com/DataWithBaraa/sql-data-warehouse-project).

<details>
<summary><b>All of Baraa's courses and SQL projects</b></summary>

| Course | YouTube | His Academy | Udemy |
|:--|:--|:--|:--|
| **SQL** | [Full course](https://youtu.be/SSKVgrwhzus) · [Playlist](https://www.youtube.com/playlist?list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe) | [Full Package](https://www.datawithbaraa.com/course/sql-full-course-for-beginners) · [Handbook](https://academy.datawithbaraa.com/l/digital_download/1087406/the-sql-handbook) | [SQL Bootcamp](https://www.udemy.com/course/the-complete-sql-bootcamp-30-hours-go-from-zero-to-hero/?referralCode=D20781228C2EB8B98339) · [SQL for Analytics](https://www.udemy.com/course/sql-mastery-for-data-analytics-and-business-intelligence/) |
| **Python** | [Full course](https://youtu.be/Rq5gJVxz55Q) · [Playlist](https://www.youtube.com/playlist?list=PLNcg_FV9n7qZGfFl2ANI_zISzNp257Lwn) | [Full Package](https://www.datawithbaraa.com/course/the-ultimate-python-mastery) · [Handbook](https://academy.datawithbaraa.com/l/digital_download/998313/the-python-handbook) | [Python Bootcamp](https://www.udemy.com/course/the-complete-python-bootcamp-13hours-go-from-zero-to-hero/?referralCode=776491A4119FF8AF41CA) |
| **Tableau** | [Full course](https://youtu.be/K3pXnbniUcM) · [Playlist](https://www.youtube.com/playlist?list=PLNcg_FV9n7qZJqrKcUUCWCWPYCrlcVm9v) | [Full Package](https://www.datawithbaraa.com/course/tableau-ultimate-full-course-for-beginners) | [Tableau Course](https://www.udemy.com/course/the-tableau-ultimate-course-from-zero-to-hero/?referralCode=6544726FDC491A6B25EC) · [Chart Masterclass](https://www.udemy.com/course/the-tableau-ultimate-chart-masterclass-63-tableau-charts/) |
| **Power BI** | [Full course](https://www.youtube.com/playlist?list=PLNcg_FV9n7qZge4KDGqGtqgiuVuhVZWzu) | | |
| **Databricks** | [Full course](https://www.youtube.com/playlist?list=PLNcg_FV9n7qZWchr-GE5iPPBmOjiffK6O) | | |

### His SQL projects

| Project | YouTube | Materials | Udemy |
|:--|:--|:--|:--|
| **Data Warehouse** | [Watch](https://youtu.be/9GVqKuTVANE) | [Repository](https://github.com/DataWithBaraa/sql-data-warehouse-project) | [Building a Modern Data Warehouse](https://www.udemy.com/course/building-a-modern-data-warehouse-data-engineering-bootcamp/) |
| **Exploratory Data Analysis** | [Watch](https://youtu.be/6cJ5Ji8zSDg) | [Repository](https://github.com/DataWithBaraa/sql-data-analytics-project) | [SQL for Exploratory Data Analysis](https://www.udemy.com/course/sql-for-exploratory-data-analysis-eda-real-world-project/) |
| **Advanced Data Analytics** | [Watch](https://youtu.be/2jGhQpbzHes) | same repository as above | |

</details>

---

## 🤝 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/maruthi-vinay-kumar-palakaveeti-729244244/) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VinayPalakaveeti) [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maruthivinay19@gmail.com)

## 📄 License

[MIT](LICENSE). The original project is by Baraa Khatib Salkini, used here with attribution.

## 🌟 About Me

Hi there! I'm **Maruthi Vinay Kumar Palakaveeti**, an **Associate Data & Analytics Engineer** focused on building reliable data systems.

- 🔧 I work on **ETL pipelines, data validation, and data modelling**
- 🏗️ I've built **end-to-end data pipelines** that feed user-facing data in production products
- 🎯 I'm growing toward **Data Engineering and Data Modelling** as my core focus
- 🛠️ Tools: SQL, SQL Server, Python
