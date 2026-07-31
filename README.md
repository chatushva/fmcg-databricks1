# 🏀 SportsBar Data Engineering Pipeline

An end-to-end Data Engineering project built using **Databricks Free Edition** and **Amazon S3**, following the **Medallion Architecture (Bronze → Silver → Gold)**.

## 📌 Business Scenario

- **Parent Company:** Atlikon
- **Child Company:** SportsBar

SportsBar processes raw sales data through the Medallion Architecture and shares the final Gold analytics with the parent company (Atlikon) for enterprise reporting.

---

## 🏗️ Architecture

![Project Architecture]!project_architecture.png


---

## 🛠️ Tech Stack

- Databricks Free Edition
- Apache Spark (PySpark)
- Delta Lake
- Amazon S3
- Unity Catalog
- Lakeflow Jobs
- SQL
- Databricks Dashboards
- Databricks Genie

---

## 🔄 Data Pipeline

```
Amazon S3 (Raw Data)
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
- Medallion Architecture implementation
- Data cleaning and transformation using PySpark
- Delta Lake tables
- Unity Catalog for governance
- Parent-Child company analytics integration
- Dashboard-ready Gold layer
- Natural language analytics using Databricks Genie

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

## 🚀 Outcome

This project demonstrates an enterprise-style Data Engineering workflow by integrating **AWS S3**, **Databricks**, **Delta Lake**, **Unity Catalog**, and **Lakeflow Jobs** to build a scalable ETL pipeline for analytics and reporting.

---

## 👨‍💻 Author

**Chatushva Immidisetti**
