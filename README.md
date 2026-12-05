# 🚀 End-to-End Data Engineering Pipeline using Databricks & Amazon S3

An end-to-end **Data Engineering** project built using **Databricks Free Edition** and **Amazon S3**, implementing the **Medallion Architecture (Bronze → Silver → Gold)** to process raw data into business-ready analytics.

---

## 📌 Business Scenario

**Parent Company:** Atlikon

**Child Company:** SportsBar

SportsBar generates transactional sales data that is stored in Amazon S3. The data is processed in Databricks using the Medallion Architecture, where it is cleaned, transformed, and loaded into analytical tables. The final Gold layer is shared with the parent company, **Atlikon**, to support enterprise-wide reporting and business intelligence.

---

## 🏗️ Project Architecture

> **Place your architecture image in the same folder as the README and name it `project_architecture.png`.**

![Project Architecture](project_architecture.png)

---

## 🛠️ Tech Stack

- Databricks Free Edition
- Apache Spark (PySpark)
- Amazon S3
- Delta Lake
- Unity Catalog
- Lakeflow Jobs
- SQL
- Databricks Dashboards
- Databricks Genie

---

## 🔄 Data Pipeline

```text
Amazon S3 (Landing)
        │
        ▼
 Lakeflow Jobs
        │
        ▼
 Bronze Layer
        │
        ▼
 Silver Layer
        │
        ▼
 Gold Layer (SportsBar)
   
```

---

## ✨ Features

- Automated data ingestion from Amazon S3
- ETL pipeline using Databricks
- Medallion Architecture implementation
- Data cleansing and transformation using PySpark
- Delta Lake tables for reliable storage
- Unity Catalog for governance
- Full Load and Incremental Load processing
- Business-ready Gold layer
- Dashboard and Genie integration for analytics

---

# 📂 Repository Structure

```text
📦 Consolidated-Pipeline
│
├── 📁 1_setup
│   ├── 📄 setup_.ipynb
│   ├── 📄 utilities.ipynb
│   └── 📄 dim_date_table_creation.ipynb
│
├── 📁 2_dim_folder
│   ├── 📄 customer_data_processing.ipynb
│   ├── 📄 2_products_data_processing.ipynb
│   └── 📄 3_pricing_data_processing.ipynb
│
├── 📁 3_fact_data_processing
│   ├── 📄 1_full_load.ipynb
│   └── 📄 2_incremental_load_fact.ipynb
│
├── 📄 project_architecture.png
└── 📄 README.md
```

---

## 📖 Folder Description

### 📁 1_setup

Contains project initialization and common utilities.

- **setup_.ipynb** – Configures the Databricks environment and project settings.
- **utilities.ipynb** – Reusable helper functions used across notebooks.
- **dim_date_table_creation.ipynb** – Creates the Date Dimension table.

---

### 📁 2_dim_folder

Processes source data and creates Dimension tables.

- **customer_data_processing.ipynb** – Builds the Customer Dimension.
- **2_products_data_processing.ipynb** – Builds the Product Dimension.
- **3_pricing_data_processing.ipynb** – Builds the Pricing Dimension.

---

### 📁 3_fact_data_processing

Processes transactional data to create Fact tables.

- **1_full_load.ipynb** – Performs the initial full load into the Fact table.
- **2_incremental_load_fact.ipynb** – Processes new and updated records using incremental loading.

---

## 🎯 Project Outcome

This project demonstrates the implementation of a modern **Data Engineering pipeline** using Databricks and Amazon S3.

Through this project, I gained practical experience in:

- Building end-to-end ETL pipelines
- Integrating Amazon S3 with Databricks
- Implementing the Medallion Architecture (Bronze, Silver, and Gold)
- Performing data transformation and cleansing using PySpark
- Creating Dimension and Fact tables for analytical reporting
- Using Delta Lake for reliable and efficient data storage
- Managing data assets with Unity Catalog
- Implementing Full Load and Incremental Load strategies
- Automating data workflows with Lakeflow Jobs
- Delivering business-ready datasets for dashboards and analytics

This project strengthened my understanding of modern Data Engineering concepts, scalable ETL design, cloud-based data processing, and enterprise data warehouse workflows.

---

## 🚀 Future Enhancements

- Real-time data ingestion using Auto Loader
- Workflow scheduling with Databricks Workflows
- CI/CD integration using GitHub
- Data quality monitoring
- Automated alerts and notifications
- Power BI/Tableau dashboard integration

---

## 👨‍💻 Author

**Chatushva Immidisetti**

**B.Tech – Computer Science & Engineering**

**Technologies:** Databricks • Apache Spark (PySpark) • Amazon S3 • Delta Lake • Unity Catalog • Lakeflow Jobs
