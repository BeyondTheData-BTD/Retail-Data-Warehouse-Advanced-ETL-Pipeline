# Retail Data Warehouse & ETL Pipeline

An end-to-end Retail Data Warehouse project built using **Microsoft SQL Server, SSIS, SQL, and Power BI**. This project demonstrates practical data engineering and analytics skills, including ETL development, data cleansing, data quality validation, dimensional modeling, Slowly Changing Dimensions (SCD Type 2), and business intelligence reporting.

---

## Project Overview

The goal of this project is to build a structured data pipeline that transforms raw retail data into clean, reliable, and analysis-ready information.

The solution covers the following stages:

1. Extracting data from Excel and CSV source files.
2. Loading raw data into staging tables.
3. Cleaning and validating source records.
4. Separating invalid records for data quality management.
5. Building a dimensional data warehouse using a Star Schema.
6. Implementing SCD Type 2 for historical dimension tracking.
7. Creating analytical SQL views.
8. Connecting the data warehouse to Power BI for reporting and analysis.

---

## Architecture

The project follows a layered ETL architecture:

```text
Excel / CSV Source Files
          |
          v
     SSIS ETL Pipeline
          |
          v
   Data Cleansing & Validation
          |
          v
       Staging Tables
          |
          v
   Dimensional Data Warehouse
          |
          v
     Analytical SQL Views
          |
          v
       Power BI Reports
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Database development and data storage |
| SQL | Data transformation, validation, and analytical queries |
| SQL Server Integration Services (SSIS) | ETL pipeline development and orchestration |
| Power BI | Data modeling and interactive reporting |
| Excel / CSV | Source data files |
| Git & GitHub | Version control and project documentation |

---

## ETL Process

The ETL solution is developed using SSIS packages.

### Source Data Loading

Separate packages are used to process:

- Customer data
- Product data
- Sales data

Each pipeline performs the required extraction, validation, and staging operations.

### Data Quality Management

The ETL process identifies invalid records and separates them from valid records.

Examples of validation rules include:

- Missing or invalid required values
- Invalid numeric values
- Negative prices or quantities
- Invalid date formats
- Invalid Boolean values

Rejected records are stored separately for inspection and data quality management.

### Master Package

A master SSIS package orchestrates the main ETL workflows in sequence:

1. Customer data loading
2. Product data loading
3. Sales data loading
4. SCD Type 2 dimension processing

Success precedence constraints control the execution sequence.

---

## Data Warehouse Design

The warehouse follows a **Star Schema** dimensional modeling approach.

### Dimension Tables

- `DimCustomer`
- `DimProduct`
- `DimDate`

### Fact Table

- `FactSales`

The fact table stores sales transactions and connects to the dimensions through surrogate keys.

### Measures

The fact table includes calculated measures:

- Gross Amount
- Discount Amount
- Net Amount

The model supports analysis by customer, product, date, and payment method.

---

## Slowly Changing Dimension (SCD Type 2)

SCD Type 2 is implemented for both customer and product dimensions.

The implementation uses SQL stored procedures to:

- Detect changes in dimension attributes.
- Expire previous dimension records.
- Insert new versions of changed records.
- Maintain historical records.
- Identify the current version using `IsCurrent`.

The implementation was tested using controlled changes to customer and product records.

---

## SQL Analytics

Six analytical SQL views were created:

- `vw_FactSalesDetails`
- `vw_MonthlySalesSummary`
- `vw_ProductSalesSummary`
- `vw_CustomerSalesSummary`
- `vw_CitySalesSummary`
- `vw_SalesKPI`

These views provide reusable business-level data for reporting and analysis.

---

## Data Quality & Validation Results

The following results were verified during project execution:

| Dataset | Total Records | Valid Records | Rejected Records |
|---|---:|---:|---:|
| Products | 23 | 17 | 6 |
| Sales | 30 | 24 | 6 |

### Data Warehouse Validation

| Validation | Result |
|---|---:|
| Fact Sales Records | 24 |
| Unique Sale IDs | 24 |
| Total Units Sold | 61 |
| Gross Sales | 2,256.50 |
| Total Discounts | 83.00 |
| Net Sales | 2,173.50 |
| Missing Date References | 0 |
| Missing Customer References | 0 |
| Missing Product References | 0 |

All 24 fact records passed the tested referential integrity checks.

---

## Power BI

Power BI is connected to the SQL Server database and uses the dimensional tables and analytical views.

The data model includes the core relationships:

- `FactSales` → `DimCustomer`
- `FactSales` → `DimProduct`
- `FactSales` → `DimDate`

The date dimension is configured as a Date Table, with appropriate sorting for month and day names.

The dashboard provides a foundation for retail sales analysis and business reporting.

---

## Project Structure

```text
RetailDataWarehouseETL/
│
├── SSIS/
│   └── RetailDataWarehouseETL/
│       ├── Connection Managers/
│       ├── SSIS Packages/
│       ├── RetailDataWarehouseETL.dtproj
│       └── RetailDataWarehouseETL.sln
│
├── SQL/
│   ├── 01_Database/
│   ├── 02_Staging/
│   ├── 03_Dimensions/
│   ├── 04_Fact/
│   ├── 05_Views/
│   └── 06_Loading/
│
├── PowerBI/
│
├── SourceData/
│
├── Screenshots/
│
└── README.md
```

---

## Key Skills Demonstrated

- ETL Pipeline Development
- SQL Server Database Development
- SSIS Package Design and Orchestration
- Data Cleansing and Validation
- Data Quality Management
- Dimensional Data Modeling
- Star Schema Design
- Slowly Changing Dimensions (SCD Type 2)
- SQL Stored Procedures and Views
- Data Warehousing
- Power BI Data Modeling
- Business Intelligence and Reporting

---

## How to Run the Project

1. Install Microsoft SQL Server and SQL Server Data Tools (SSDT) with SSIS support.
2. Restore or create the required SQL Server database objects using the provided SQL scripts.
3. Configure the SSIS connection managers for your local environment.
4. Verify the source file paths in the connection managers.
5. Execute the master SSIS package.
6. Open the Power BI project and configure the SQL Server connection if necessary.

**Note:** Connection strings and file paths may need to be updated to match your local environment.

