# 🏀 SportsBar Data Engineering Pipeline

An end-to-end Data Engineering project built using **Databricks Free Edition** and **Amazon S3**, following the **Medallion Architecture (Bronze → Silver → Gold)**.

## 📌 Business Scenario

- **Parent Company:** Atlikon
- **Child Company:** SportsBar

SportsBar processes raw sales data through the Medallion Architecture and shares the final Gold analytics with the parent company (Atlikon) for enterprise reporting.

---

## 🏗️ Architecture

![Project Architecture]![Uploading project_architecture.png…]()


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
        │
        ▼
 Parent Gold Analytics (Atlikon)
        │
        ▼
 Dashboards & Genie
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

## 📂 Repository Structure

```
📦 SportsBar-Data-Engineering
├── notebooks/
├── sql/
├── screenshots/
├── sample_data/
├── project_architecture.png
└── README.md
```

---

## 🚀 Outcome

This project demonstrates an enterprise-style Data Engineering workflow by integrating **AWS S3**, **Databricks**, **Delta Lake**, **Unity Catalog**, and **Lakeflow Jobs** to build a scalable ETL pipeline for analytics and reporting.

---

## 👨‍💻 Author

**Chatushva Immidisetti**
