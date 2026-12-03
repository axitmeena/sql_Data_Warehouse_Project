# 🏢 SQL Data Warehouse Project
### Building an End-to-End Data Warehouse Using Microsoft SQL Server

<p align="center">
  <img src="https://img.shields.io/badge/SQL-Microsoft%20SQL%20Server-blue?style=for-the-badge&logo=microsoftsqlserver" />
  <img src="https://img.shields.io/badge/Architecture-Medallion-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ETL-Data%20Engineering-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 📌 Project Overview

This project demonstrates the development of a modern **SQL Data Warehouse** using Microsoft SQL Server. It integrates data from two different source systems (CRM and ERP), processes raw data through ETL pipelines, and transforms it into structured, analytics-ready datasets.

The project follows the **Medallion Architecture (Bronze, Silver, and Gold)** to organize data processing into three distinct layers, ensuring better data quality, consistency, and accessibility.

The primary objective is to build a centralized data warehouse that supports efficient data analysis and business intelligence.

## 🎯 Project Objectives

- Design and implement a modern SQL-based data warehouse.
- Integrate data from multiple CRM and ERP source systems.
- Develop ETL pipelines for data extraction, transformation, and loading.
- Implement the Bronze, Silver, and Gold Medallion Architecture.
- Perform data cleansing, standardization, and validation.
- Develop analytical data models using a Star Schema.
- Implement SQL-based data quality checks.

## 🏗️ Data Architecture

The project follows the **Medallion Architecture**, consisting of three layers:

```mermaid
flowchart TD
    A["CRM Source Data"] --> B["Bronze Layer"]
    C["ERP Source Data"] --> B
    B --> D["Silver Layer"]
    D --> E["Gold Layer"]
    E --> F["Analytics & Reporting"]

    style B fill:#CD7F32,color:#fff
    style D fill:#A7A9AC,color:#000
    style E fill:#D4AF37,color:#000
```

### 🥉 1. Bronze Layer – Raw Data

- Stores raw data directly from CRM and ERP source systems.
- Maintains the original structure of source data.
- Loads data into SQL Server using ETL processes.
- Acts as the initial landing zone for incoming data.

### 🥈 2. Silver Layer – Cleaned Data

- Cleans and standardizes raw datasets.
- Handles missing and inconsistent values.
- Removes duplicate records where required.
- Applies data transformation and integration rules.
- Produces reliable and consistent datasets.

### 🥇 3. Gold Layer – Business-Ready Data

- Organizes transformed data for analytical purposes.
- Implements dimensional data modeling.
- Uses Fact and Dimension structures.
- Provides structured datasets for reporting and business intelligence.

## 📂 Repository Structure

```text
sql_Data_Warehouse_Project/
│
├── datasets/
│   ├── source_crm/
│   │   ├── cust_info.csv
│   │   ├── prd_info.csv
│   │   └── sales_details.csv
│   │
│   └── source_erp/
│       ├── CUST_AZ12.csv
│       ├── LOC_A101.csv
│       └── PX_CAT_G1V2.csv
│
├── documents/
│   └── Project Documentation
│
├── scripts/
│   ├── bronze layer/
│   │   ├── ddl_bronze.sql
│   │   └── procedure_bronze_layer
│   │
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   │
│   ├── gold/
│   │   └── ddl_gold.sql
│   │
│   └── init_database.sql
│
└── tests/
    ├── quality_checks_silver.sql
    └── quality_checks_gold.sql
```

## 📊 Data Sources

The project uses two different source systems:

### 1. CRM (Customer Relationship Management)

| Dataset | Description |
|---|---|
| `cust_info.csv` | Customer information |
| `prd_info.csv` | Product information |
| `sales_details.csv` | Sales transaction details |

### 2. ERP (Enterprise Resource Planning)

| Dataset | Description |
|---|---|
| `CUST_AZ12.csv` | Customer demographic information |
| `LOC_A101.csv` | Customer location information |
| `PX_CAT_G1V2.csv` | Product category information |

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Database management |
| SQL | Data querying and manipulation |
| SQL Server Management Studio (SSMS) | Database development |
| T-SQL | ETL and data transformation |
| Stored Procedures | Automated data loading |
| Git & GitHub | Version control |

## 🚀 Project Execution Guide

### Prerequisites

Before running the project, make sure you have:

- Microsoft SQL Server installed.
- SQL Server Management Studio (SSMS).
- Basic knowledge of SQL and T-SQL.
- Access to the project datasets.

### Step 1: Clone the Repository

```bash
git clone https://github.com/axitmeena/sql_Data_Warehouse_Project.git
```

Navigate to the project directory:

```bash
cd sql_Data_Warehouse_Project
```

### Step 2: Initialize the Database

Open SSMS and execute:

```text
scripts/init_database.sql
```

### Step 3: Create and Load the Bronze Layer

Execute the Bronze layer DDL script:

```text
scripts/bronze layer/ddl_bronze.sql
```

Next, execute the Bronze loading procedure script.

**Note:** Update the CSV file paths inside the loading procedure according to your local project directory before execution.

### Step 4: Create and Load the Silver Layer

Execute:

```text
scripts/silver/ddl_silver.sql
```

Then execute:

```text
scripts/silver/proc_load_silver.sql
```

Run the Silver loading procedure defined in the script.

### Step 5: Create the Gold Layer

Execute:

```text
scripts/gold/ddl_gold.sql
```

This creates the analytical structures used for business-oriented data analysis.

### Step 6: Perform Data Quality Checks

Execute the validation scripts:

```text
tests/quality_checks_silver.sql
```

```text
tests/quality_checks_gold.sql
```

These scripts help validate data consistency, accuracy, and integrity.

## 🧪 Data Quality & Validation

Data quality is an important part of the warehouse development process.

The project includes SQL validation scripts to check:

- Data consistency.
- Duplicate records.
- NULL values.
- Data integrity.
- Relationships between tables.
- Accuracy of transformed data.

## 💡 Key Learning Outcomes

Through this project, I explored and practiced:

- End-to-end Data Warehouse Development.
- SQL Server database design.
- ETL pipeline development.
- Medallion Architecture.
- Data cleaning and transformation.
- CRM and ERP data integration.
- Dimensional Modeling.
- Data Quality Testing.
- Writing optimized SQL queries.

## 🔮 Future Enhancements

- Develop interactive Power BI dashboards.
- Automate ETL pipeline execution.
- Implement incremental data loading.
- Add advanced performance optimization.
- Introduce automated data quality monitoring.

## 👨‍💻 Author

**Axit Meena**

Aspiring Data Engineer | SQL Developer | Data Analytics Enthusiast

🔗 **GitHub:** [@axitmeena](https://github.com/axitmeena)

📁 **Project Repository:** [SQL Data Warehouse Project](https://github.com/axitmeena/sql_Data_Warehouse_Project)

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
  <br/>
  <b>Thank you for visiting my project! 🚀</b>
</p>
