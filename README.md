# SQL Server Data Warehouse & ETL Project

A university Data Warehousing and Business Intelligence project demonstrating data extraction, transformation, staging, and data warehouse loading using Microsoft SQL Server Integration Services (SSIS).

## 📌 Project Overview

This project implements an ETL workflow for a retail data warehouse. It uses SQL Server Integration Services (SSIS) to extract retail data from source databases and flat files, load the data into staging tables, and perform transformations before loading customer and product-related data into the data warehouse.

## 🏗️ ETL Architecture

**Retail Source Database & Flat Files → SSIS Extraction → Staging Database → SSIS Transformation & Loading → Retail Data Warehouse**

The project separates data extraction and staging from subsequent transformation and warehouse loading.

## ⚙️ Technologies Used

- Microsoft SQL Server
- SQL Server Integration Services (SSIS)
- Visual Studio
- Transact-SQL (T-SQL)
- Excel and flat-file data sources

## 🔄 SSIS Packages

### 1. SLIIT_Retail_Load_Staging.dtsx

Extracts retail source data and loads it into staging tables.

Data areas include:
- Customer information
- Customer addresses
- Order headers
- Order details
- Products
- Product categories
- Product subcategories

The package includes SQL tasks to truncate staging tables before loading and uses OLE DB and Flat File components for data extraction and loading.

### 2. SLIIT_Retail_Load_DW.dtsx

Transforms and loads customer and product-related data from staging into the data warehouse.

Components identified in the package include:
- Sort
- Merge Join
- Derived Column
- Lookup
- Slowly Changing Dimension (SCD)
- Union All
- OLE DB Command
- OLE DB Destination

The customer transformation includes handling NULL values and customer dimension updates.

### 3. Data_Profiling.dtsx

Contains an SSIS Data Profiling Task for data profiling.

### 4. DateMaster.sql

Contains a SQL script for generating a date dimension covering the years 1990–2099.

## 📂 Project Structure

```text
SLIIT-Data-Warehouse-Labs/
│
├── Integration Services Project1/
│   ├── SLIIT_Retail_Load_Staging.dtsx
│   ├── SLIIT_Retail_Load_DW.dtsx
│   ├── Data_Profiling.dtsx
│   ├── Package1.dtsx
│   ├── DateMaster.sql
│   ├── CustomerAddress.txt
│   ├── Data Descriptions.xlsx
│   └── Integration Services Project1.dtproj
│
├── Integration Services Project1.sln
├── .gitignore
└── .gitattributes
```

## 📋 Supporting Resources

- `CustomerAddress.txt` – Flat-file customer address source.
- `Data Descriptions.xlsx` – Data description reference.
- `DateMaster.sql` – Date dimension generation script.

## 🛠️ Prerequisites

The original development environment used SQL Server connections configured for `localhost` and Windows Authentication.

To explore or execute the packages, the following are required:

- Microsoft SQL Server
- SQL Server Integration Services
- Visual Studio with the SSIS Projects extension
- The required retail source, staging, and data warehouse databases
- Appropriate source files and updated connection configurations

**Note:** The original database backup files are not included in this repository. Database restoration and connection configuration are therefore required before attempting package execution.

The flat-file connection paths may also need to be updated to match the local environment.

## 🎯 Learning Outcomes

This project demonstrates practical exposure to:

- ETL pipeline development
- Data extraction from SQL Server and flat files
- Staging database workflows
- Data transformation using SSIS components
- Slowly Changing Dimensions
- Lookup and Merge Join transformations
- SQL-based data manipulation
- Data profiling concepts
- Date dimension generation

## 📚 Project Context

Developed as part of university coursework in Data Warehousing and Business Intelligence at SLIIT.

---

**Note:** This repository preserves the original academic project files. The documentation describes the implementation found in the supplied SSIS packages and does not claim that the original database environment is currently available or that package execution has been revalidated.
