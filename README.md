# Azure Data Engineering Platform for E-Commerce Analytics

##  Project Overview

ShopVista, a rapidly growing e-commerce company, faced challenges managing fragmented datasets across orders, shipments, returns, and multiple dimension tables. Manual reconciliation processes caused reporting delays and inconsistent business insights.

This project modernizes the data ecosystem by implementing a **scalable Azure Lakehouse architecture** using the **Bronze → Silver → Gold Medallion framework**, enabling a centralized, automated, and analytics-ready data platform.

---

## 🏗️ Solution Architecture

The platform is built using Azure Data Lake Storage Gen2 (ADLS) and Azure Databricks, following a Medallion architecture design pattern.

### 🔹 High-Level Architecture

![Azure Pipeline Architecture](resources/project_architecture.png)

### Architecture Flow:

1. **Source Systems (ShopVista ERP)**
   - Orders
   - Shipments
   - Returns
   - Dimension tables (Customers, Products, Categories, Brands, Date)

2. **Azure Data Lake Storage (ADLS Gen2)**
   - Centralized data lake
   - Raw file ingestion (CSV)

3. **Azure Databricks**
   - ETL / ELT Processing
   - Batch & Streaming pipelines
   - Schema enforcement
   - Data quality validation

4. **Medallion Layers**
   - 🥉 Bronze – Raw ingested data
   - 🥈 Silver – Cleaned & validated data
   - 🥇 Gold – Integrated fact & dimension tables

5. **Power BI**
   - Interactive dashboards
   - Automated refresh
   - Business-ready insights

---

## 🧱 Medallion Architecture

### 🥉 Bronze Layer
- Raw ingestion from source systems
- Metadata tracking & ingestion status
- Schema inference with minimal transformation

### 🥈 Silver Layer
- Data cleansing & standardization
- Null handling & deduplication
- Referential integrity checks
- Enforced schemas

### 🥇 Gold Layer
- Star schema modeling
- Fact tables:
  - Orders
  - Shipments
  - Returns
- Dimension tables:
  - Customers
  - Products
  - Categories
  - Brands
  - Date
- Optimized tables for Power BI consumption

---

## ⚙️ Key Features

- ✅ Automated daily ingestion pipelines
- ✅ Batch & streaming processing using Databricks Autoloader
- ✅ Structured Streaming for incremental updates
- ✅ Data quality validation & governance using Unity Catalog
- ✅ Star schema data modeling
- ✅ Scalable Azure Lakehouse design
- ✅ Power BI integration with automated refresh

---

## 📊 Business Impact

- 💰 ₹22B+ Sales Analyzed
- 📦 1.6M+ Units Processed
- 👥 299K+ Customers Tracked
- 🔁 66% Repeat Customer Rate
- ⏱ Reduced manual reporting effort by ~70%
- 📈 Enabled near real-time business insights
- 🏢 Established single source of truth

---

## 📈 Analytics Dashboard

The platform powers interactive Power BI dashboards for business stakeholders.

![E-Commerce Analytics Dashboard](resources/ecommerce_analytics_report.jpg)

### Dashboard Highlights:
- Sales by Brand, Category, and Country
- Monthly Revenue Trend
- Return Patterns by Product & Category
- Customer Distribution by Region
- Channel-wise Revenue Analysis

---

## 🛠️ Tech Stack

- **Azure Data Lake Storage Gen2 (ADLS)**
- **Azure Databricks**
- **PySpark**
- **Structured Streaming**
- **Delta Lake**
- **Unity Catalog**
- **SQL**
- **Power BI**

---

## 🔐 Data Governance & Security

- Role-based access control
- Secure access via Azure Access Connector
- Managed permissions using Unity Catalog
- Controlled access to Bronze, Silver, and Gold layers

---
## 🧠 Key Learning Highlights

- Implementing Medallion Architecture in Azure
- Designing star schema for analytics
- Handling batch & streaming pipelines
- Data quality validation strategies
- Performance optimization for BI tools

---
