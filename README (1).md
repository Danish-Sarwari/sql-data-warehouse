# Data Warehouse and Analytics Project

[![GitHub](https://img.shields.io/badge/GitHub-Danish--Sarwari-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Danish-Sarwari) [![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server) [![Stars](https://img.shields.io/github/stars/Danish-Sarwari/sql-data-warehouse?style=for-the-badge&color=F5B301)](https://github.com/Danish-Sarwari/sql-data-warehouse) [![License](https://img.shields.io/github/license/Danish-Sarwari/sql-data-warehouse?style=for-the-badge&color=2EA043)](LICENSE)

A modern data warehouse built in SQL Server, using the Medallion Architecture (Bronze, Silver, Gold). It takes raw files from two source systems, a CRM and an ERP, and turns them into clean, analysis-ready data.

⭐ If you find this project useful, consider giving the repository a star.

---

## 📁 Repository Structure

```
sql-data-warehouse/
├── datasets/               the six source CSV files the project loads
│   ├── source_crm/         three files from the CRM system
│   └── source_erp/         three files from the ERP system
├── docs/                   requirements, diagrams and notes
├── scripts/                the SQL scripts
│   ├── init_database.sql   creates the database and schemas: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the tables for analysis
├── tests/                  data quality checks for silver and gold
└── README.md
```

> Adjust the folder names above if yours are different.

The bronze load script reads the CSV files from a local path. Update the file paths in the bronze load procedure to match where you keep the `datasets` folder on your machine.

---

## 🏗️ Data Architecture

The project follows the Medallion Architecture with **Bronze**, **Silver** and **Gold** layers.

![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV files into the SQL Server database.
2. **Silver Layer**: Data cleansing, standardization and normalization to prepare the data for analysis.
3. **Gold Layer**: Business-ready data modeled into a star schema for reporting and analytics.

---

## 📖 Project Overview

This project covers:

1. **Data Architecture**: designing a modern data warehouse with Bronze, Silver and Gold layers.
2. **ETL Pipelines**: extracting, transforming and loading data from the source systems into the warehouse.
3. **Data Modeling**: building fact and dimension tables optimized for analytical queries.
4. **Analytics & Reporting**: SQL-based reports to answer business questions.

---

## 🛠️ Tools Used

- **SQL Server Express**: the database server that hosts the warehouse.
- **SQL Server Management Studio (SSMS)**: to run and manage the SQL scripts.
- **CSV files**: the ERP and CRM source data.
- **Git & GitHub**: version control and sharing.
- **draw.io**: for the architecture, data flow and data model diagrams.

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues before analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model for business stakeholders and analytics teams.

---

### BI: Analytics & Reporting (Data Analysis)

#### Objective
Develop SQL-based analytics to deliver insights into:

- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights give stakeholders key business metrics for strategic decision-making.

For more details, see [docs/requirements.md](docs/requirements.md).

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Danish-Sarwari/sql-data-warehouse.git
   ```
2. Install SQL Server and SSMS.
3. Run `scripts/init_database.sql` to create the database and the `bronze`, `silver` and `gold` schemas.
4. Run the bronze scripts to create the tables and load the raw CSV data.
5. Run the silver scripts to clean and transform the data.
6. Run the gold scripts to create the dimension and fact views.
7. Run the quality checks in the `tests` folder to validate the data.

---

## 🙏 Acknowledgements

This project was built while following the SQL Data Warehouse project by [Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project). Thanks to Baraa for the excellent teaching material and datasets.

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify and share it with attribution.

---

## 🌟 About Me

Hi, I'm **Danish Sarwari**. I'm learning and building data engineering projects with SQL, and this repository is part of that journey.

[![GitHub](https://img.shields.io/badge/GitHub-Danish--Sarwari-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Danish-Sarwari)
