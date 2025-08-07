# Formula 1 Data Engineering Project with Azure Databricks

This is a hands-on project where I built a complete data engineering solution using **Azure Databricks**, **PySpark**, **Delta Lake**, and **Azure Data Factory (ADF)**. The goal was to work with real-world Formula 1 racing data .

> Tools used: Azure Databricks, PySpark, Delta Lake, Azure Data Lake Storage Gen2, Azure Data Factory

---

## Overview

- Built an end-to-end pipeline using **Azure Databricks** to process Formula 1 racing data.
- Ingested data from multiple file formats like **CSV** and **JSON** into **Azure Data Lake Storage Gen2**.
- Cleaned and transformed data using **PySpark** and **Spark SQL**.
- Used **Delta Lake** for storing data with support for versioning, updates, and incremental loads.
- Automated notebook runs and scheduled pipelines using **Azure Data Factory**.

---

## Key Features

### Data Ingestion & Processing
- Loaded CSV and JSON files into ADLS Gen2.
- Performed data cleaning and transformations like joins, filters, aggregations, and window functions.
- Created views and tables using Spark SQL and PySpark.

### 🔹 Delta Lake (Lakehouse Architecture)
- Stored data in **Delta format** to allow updates, deletes, merges, and time travel.
- Used **incremental loading** to avoid reprocessing all data every time.

### 🔹 Automation with Azure Data Factory
- Created pipelines to run Databricks notebooks automatically.
- Set up triggers and error handling to run jobs on schedule and handle failures.

## Based On

This project is part of the [Azure Databricks & Spark For Data Engineers](https://www.udemy.com/course/azure-databricks-spark-core-for-data-engineers/) course on Udemy by Ramesh Retnasamy.

