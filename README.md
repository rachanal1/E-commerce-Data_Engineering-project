# E-Commerce Data Engineering Pipeline using Azure, Databricks & PySpark

## 1. Project Overview

This project focuses on building a cloud-based data engineering pipeline for e-commerce sales analytics using Microsoft Azure services.

The project was implemented during my technical training at UST. It involved working with Azure Data Factory, Azure Blob Storage, Azure Cosmos DB, Azure Databricks, PySpark, and Azure SQL Database.

The pipeline follows an ETL (Extract, Transform, Load) approach to ingest raw e-commerce data, perform data cleaning and transformation, and prepare structured data for business analytics and reporting.

## 2. Project Objectives

- Build an automated data ingestion pipeline using Azure Data Factory.
- Store raw datasets in Azure Blob Storage.
- Use Azure Cosmos DB as a NoSQL landing and staging zone.
- Perform data cleaning and transformation using PySpark.
- Analyze e-commerce sales data to identify business trends.
- Prepare transformed data for reporting using Azure SQL Database.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing |
| PySpark | Data cleaning and transformation |
| Spark SQL | Data analysis |
| Azure Data Factory | Data ingestion and pipeline orchestration |
| Azure Blob Storage | Raw data storage |
| Azure Cosmos DB | NoSQL data staging |
| Azure Databricks | Distributed data processing |
| Azure SQL Database | Structured data storage for reporting |
| Kaggle API | Dataset ingestion |

## 4. Dataset Description

**Dataset:** Unlock Profits with E-commerce Sales Data (Kaggle)

The dataset contains e-commerce sales information from multiple sales channels, including Shiprocket and INCREFF.

It includes information such as:

- SKU codes
- Product categories
- Product sizes and colors
- Stock information
- Order details
- Sales amounts
- Shipping information
- Expenses and profits

## 5. Project Workflow

The project follows a multi-stage ETL pipeline.

### Phase 1: Data Ingestion using Azure Data Factory

- Created an Azure Storage Account and Blob Storage container.
- Configured Azure Data Factory.
- Established an HTTP linked service to access the Kaggle dataset.
- Created pipelines using Copy Data activities.
- Ingested raw CSV files into Azure Blob Storage.

### Phase 2: NoSQL Landing Zone using Azure Cosmos DB

- Created an Azure Cosmos DB for NoSQL account.
- Created a database and multiple containers for different datasets.
- Configured linked services between Azure Data Factory and Cosmos DB.
- Used Copy Data activities to transfer data from Blob Storage into Cosmos DB.

### Phase 3: Data Transformation using Azure Databricks and PySpark

Connected Azure Databricks with Azure Cosmos DB to process the ingested datasets.

Performed the following transformations:

- Loaded raw data into PySpark DataFrames.
- Standardized column names by removing whitespace and converting them to lowercase.
- Handled missing and inconsistent values.
- Identified invalid customer records and separated them for auditing.
- Removed unwanted index and ID columns.
- Converted string columns into appropriate numeric and date data types.
- Removed duplicate records.
- Created derived columns such as total revenue.
- Handled null values in important columns.

### Phase 4: Data Analysis and Visualization

Performed exploratory data analysis and generated business insights using PySpark.

Key analyses included:

- State-wise revenue analysis.
- Identifying the top 10 revenue-generating states.
- Monthly sales trend analysis.
- Revenue analysis by product category.
- Order segmentation into High Value, Medium Value, and Low Value.
- Identifying the top 10 SKUs based on revenue for shipped orders.
- Visualizing sales performance using charts.

### Phase 5: Azure SQL Database Setup

- Provisioned an Azure SQL Database.
- Prepared the database to store cleaned and aggregated data.
- Planned the use of materialized views to support efficient querying and reporting.

## 6. Key Business Insights

The project focused on extracting meaningful business insights from e-commerce sales data, including:

- Identifying top-performing states based on revenue.
- Understanding monthly sales trends.
- Identifying high-revenue product categories.
- Understanding order distribution across different order-value segments.
- Identifying top-performing products based on sales revenue.

## 7. Skills Gained

Through this project, I gained practical exposure to:

- Cloud-based data engineering workflows.
- ETL pipeline development.
- Azure Data Factory pipeline configuration.
- Cloud storage and NoSQL data management.
- Distributed data processing using PySpark.
- Data cleaning and transformation.
- Exploratory data analysis.
- Business-oriented data analysis.
- Working with multiple Azure services.

## 8. Implementation Context

This project was implemented during my technical training at UST.

The original Azure environment and development workspace are no longer accessible. Therefore, this repository is maintained as project documentation and does not contain the original executable source code or notebooks.

## 9. Future Enhancements

- Integrate Power BI for interactive dashboards.
- Implement automated pipeline scheduling and monitoring.
- Add robust error handling and logging.
- Complete and validate the SQL reporting integration.
- Optimize data processing and pipeline performance.


Interested in Data Engineering, Data Analytics, Machine Learning, and Generative AI.

