# Data Warehouse and Analytics Project

```text

sql-data-warehouse-project/
├── datasets/            the six source files the project loads
│   ├── source_crm/         three files from the CRM system
│   └── source_erp/         three files from the ERP system
├── docs/                the requirements, the diagrams and the notes
├── scripts/             the project scripts, in the order of execution
│   ├── init_database.sql   creates the database: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the tables for analysis
└── tests/               checks the quality of the silver and gold data
└── README.md            project overview and documentation
```

---
## 🏗️ Data Architecture

The data architecture for this project follows Medallion Architecture **Bronze**, **Silver**, and **Gold** layers:
<img width="782" height="671" alt="Dataarchitecture" src="https://github.com/user-attachments/assets/50d31c05-0e91-4ca0-83cc-8a36b4f7ed21" />

1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database using `BULK INSERT`.
2. **Silver Layer**: Includes data cleansing, standardization, and normalization processes via T-SQL stored procedures to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema (fact and dimension views) required for reporting and analysis.

---
## 📖 Project Overview

In this project, I built an end-to-end SQL Server data warehouse from scratch:

1. **Designed the architecture:** Built a modern data warehouse with three layers, bronze, silver and gold.
2. **Built SQL-based ETL pipelines:** Extracted raw CRM/ERP  CSV files via `BULK INSERT` and transformed them across layers using T-SQL stored procedures.
3. **Modeled the data:** Created analytical facts and dimensions views(Star Schema), ready for reporting.
4. **Validated data quality:** Implemented SQL test Scripts to verify accuracy and consistency across Silver and Gold layers.

---

## 🛠️ Tools & References

- **SQL Server and SSMS:** Local Microsoft SQL Server database engine and SQL Server Management Studio for T-SQL development.
- **[Git & GitHub](https://github.com/):** Version control and Repository hosting.
- **[Draw.io](https://www.drawio.com/):** Used to design the data architecture, data flow, and Star Schema diagrams.
- **[Notion project template](https://notion.com):** Project planning and task tracking reference.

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
Deliver SQL-based analytics on the Gold layer to generate detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights empower stakeholders with key business metrics, enabling strategic decision-making.  
---
## 🙏 Acknowledgments & References

* **Project Inspiration & Architecture:** This project was built following the Medallion Architecture and data warehousing concepts taught by **Baraa Khatib Salkini ([Data with Baraa](https://github.com))**. 
* **Implementation:** All ETL scripts, stored procedures, data quality checks, and documentation in this repository were independently implemented, adapted, and tested in a local Windows/Microsoft SQL Server environment.
*
