# 🌦️ Australian Weather Data Warehouse & BI - Assignment 1

## 📌 Overview
This project implements a complete Data Warehouse solution using the 
Australian Weather Dataset from Kaggle. The dataset contains 145,460 
daily weather observations from 49 stations across Australia spanning 
from 2007 to 2017. The goal was to design and build a full ETL pipeline 
loading data into a star schema dimensional model using SQL Server and SSIS.

---

## ✅ What I Did - Step by Step

### Step 1 - Dataset Selection
Downloaded the Australian Weather Dataset from Kaggle containing 145,460 
rows and 23 columns of daily weather observations across 49 Australian 
weather stations.

### Step 2 - Data Source Preparation
Split the dataset into 4 different source types to simulate a real-world 
multi-source environment:
- **SQL Server** — main weather observations (145,460 rows)
- **Excel** — weather station master data (49 stations)
- **CSV** — season definitions (4 seasons)
- **Text File** — wind direction lookup codes (16 directions)

### Step 3 - Database Setup
Created 3 databases in SQL Server:
- **WeatherSourceDB** — holds the raw source data
- **Weather_Staging** — intermediate staging area
- **Weather_DW** — the final data warehouse

### Step 4 - Data Warehouse Design
Designed a Star Schema with 1 fact table and 4 dimension tables:
- **FactWeather** — 145,460 daily weather observations
- **DimDate** — date dimension pre-populated from 1990 to 2099
- **DimStation** — 49 weather stations with SCD Type 2
- **DimSeason** — 4 Australian seasons
- **DimWindDirection** — 16 wind direction codes

### Step 5 - ETL Development (SSIS)
Built 3 SSIS packages:

**Package 1 - Weather_Load_Staging.dtsx**
Extracts data from all 4 sources and loads into staging tables.
Each task has an OnPreExecute event handler that truncates the 
staging table before loading to prevent duplicates.

**Package 2 - Weather_Load_DW.dtsx**
Transforms and loads data from staging to the data warehouse.
Key transformations include:
- Date format conversion (yyyy-MM-dd → dd/MM/yyyy)
- Month extraction for season lookup
- Surrogate key lookups for all dimensions
- NULL and NA value handling
- Type casting from NVARCHAR to FLOAT
- Automatic timestamp columns

**Package 3 - Weather_Update_Accumulating_Fact.dtsx**
Updates the fact table with transaction completion timestamps.

### Step 6 - Accumulating Fact Table
Extended FactWeather with 3 special columns:
- **accm_txn_create_time** — set automatically when record is loaded
- **accm_txn_complete_time** — updated when transaction completes
- **txn_process_time_hours** — computed column, auto-calculates hours

Created 1,000 sample completion records and built a separate SSIS 
package to update the fact table demonstrating the accumulating 
fact pattern.

### Step 7 - Data Profiling
Built a data profiling package using the SSIS Data Profiling Task 
to analyze all staging tables. This revealed high NULL ratios in 
several columns and confirmed the NA value issue in the source data.

## 😤 Struggles & How I Solved Them

🔴 Struggle 1 - Unicode vs Non-Unicode Type Mismatch
 SSIS kept throwing this error repeatedly throughout the project
🔴 Struggle 2 - NA Values in Numeric Columns
 The source CSV used the text NA instead of NULL for missing values
 🔴 Struggle 3 - SSAS Service Account Permissions
When deploying the SSAS cube deployment failed with



markdown# 🌦️ Australian Weather Data Warehouse & BI - Assignment 2

## 📌 Overview
Building on the data warehouse from Assignment 1, this project implements
a complete Business Intelligence solution using SQL Server Analysis Services,
Microsoft Excel and Power BI. The goal was to create an OLAP cube, demonstrate
five OLAP operations in Excel and build four interactive Power BI reports
published to Power BI Service.

POWER BI REPORT
https://app.powerbi.com/links/OLauL8aaqo?ctid=44e3cf94-19c9-4e32-96c3-14f5bf01391a&pbi_source=linkShare
---

## ✅ What I Did - Step by Step

### Step 1 - Data Source
Used the Weather_DW data warehouse built in Assignment 1 as the data source.
The warehouse contains 145,460 weather observations across 49 stations
with a complete star schema dimensional model.

### Step 2 - SSAS Cube Creation
Created an SSAS Multidimensional cube named Cube_Weather using Visual Studio 2022.

**Process:**
- Created Data Source connecting to Weather_DW
- Created Data Source View with FactWeather and all 4 dimension tables
- Built the cube selecting 17 measures from FactWeather
- Added attributes to all 4 dimensions
- Created a Date Hierarchy: Year → Quarter → Month → Day
- Deployed the cube to Analysis Services on ITSME\SQL19DEV

**Dimensions in the cube:**
- Dim Date — with Date Hierarchy
- Dim Station — station details
- Dim Season — 4 seasons
- Wind Gust Dir SK — role-playing dimension
- Wind Dir9am SK — role-playing dimension
- Wind Dir3pm SK — role-playing dimension

### Step 3 - OLAP Operations in Excel
Connected Microsoft Excel to the SSAS cube and demonstrated 

### Step 4 - Power BI Reports
Built 4 interactive reports in Power BI Desktop connected 
directly to Weather_DW and published all reports to Power BI Service.

Struggles & How I Solved Them

🔴 Struggle 1 - Analysis Services Extension Not Available
When trying to create a new Analysis Services project in Visual Studio 2022 the template was not available
🔴 Struggle 2 - Weather_DW Not Available on SQL19DEV
 SSAS was running on ITSME\SQL19DEV but Weather_DW was only on ITSME\SQLEXPRESS. When creating the Data Source the Weather_DW database was not visible in the dropdown.
🔴 Struggle 3 - SSAS Service Account Permission Error
Cube deployment failed with this error
🔴 Struggle 4 - Role-Playing Dimensions Confusion
When creating the cube SSAS created 3 separate dimensions from DimWindDirection instead of one:
- Wind Gust Dir SK
- Wind Dir9am SK
- Wind Dir3pm SK

