# 🛍️ Myntra Sales Dashboard

## 📌 Project Overview
The **Myntra Sales Dashboard** is an end-to-end Power BI project built to analyze e-commerce sales, product performance, inventory distribution, customer purchasing behavior, and order fulfillment trends.

The solution integrates multiple seasonal sales datasets (Summer, Winter, and Festive campaigns), product catalog data, and web catalog data to deliver interactive business insights for decision-makers.

---

## 🎯 Business Objectives
- Monitor overall sales performance and revenue.
- Analyze category-wise and brand-wise sales trends.
- Understand customer distribution across city tiers.
- Evaluate product inventory and product mix.
- Track order fulfillment, returns, and cancellations.
- Identify top-performing products and brands.
- Support data-driven business decisions.

---

## Dashboard Preview

<h2>Sales Overview</h2>

<p align="center">
  <img src="images/ss1.png" width="100%">
</p>

<h2>Product Analysis</h2>

<p align="center">
  <img src="images/ss2.png" width="100%">
</p>

<h2>Power Query Workflow</h2>

<p align="center">
  <img src="images/ss3.png" width="100%">
</p>

---

## 📂 Dataset Details

### Orders Data
- `myntra_summer_orders.csv`
- `myntra_winter_orders.csv`
- `myntra_festive_orders.csv`

Each file contains:
- Order ID
- SKU
- Brand Name
- Product Name
- Category
- Gender
- Order Date
- Delivered Date
- City & City Tier
- Order Status
- Quantity
- Selling Price
- Discount
- Net Revenue
- Payment Mode

### Product Catalog
`myntra_product_catalog.csv`

Contains:
- SKU
- Brand Name
- Product Name
- Category
- Base Price
- Size-wise Inventory (XS, S, M, L, XL)
- Season

### Web Catalog
`myntra_web_catalog.csv`

Contains:
- SKU
- Product Name
- Brand Name
- Category
- Web Rating
- Review Count

---

## 🔄 Power Query Workflow

### Data Preparation
1. Load Summer Orders.
2. Load Winter Orders.
3. Load Festive Orders.
4. Append all seasonal datasets into **All_Orders**.
5. Load Product Catalog.
6. Load Web Catalog.
7. Merge Product Catalog with All_Orders using SKU.
8. Perform cleaning and validation.
9. Create final analytical dataset.

### Query Flow

```text
Summer Orders ─┐
Winter Orders ─┼──► All_Orders ──┐
Festive Orders ┘                 │
                                 ├──► Final Merged Dataset
Product Catalog ────────────────┘

Web Catalog (Reference Dataset)
```

---

## 📊 Dashboard Pages

# 1. Sales Overview

### Slicers
- Brand
- Category
- City Tier

### KPI Cards
- Total Orders
- Total Revenue

### Visuals
- Orders by City Tier (Donut Chart)
- Orders by Category (Column Chart)
- Orders by Brand (Bar Chart)

### Insights
- Best-selling brands
- Most demanded categories
- City-tier contribution analysis

---

# 2. Product Analysis

### Visuals
- Brand Performance
- Product Distribution
- City Tier Analysis
- Top 10 Products by Revenue
- Order Status Distribution

### Insights
- Revenue contribution by brand
- Product category distribution
- Top revenue-generating products
- Return and cancellation analysis

---

## 📈 Key Metrics

### Sales Metrics
- Total Orders
- Total Revenue
- Gross Merchandise Value (GMV)
- Total Discount
- Quantity Sold

### Product Metrics
- Brand Performance
- Category Performance
- Inventory Distribution

### Customer Metrics
- City Tier Analysis
- Order Status Analysis

---

## 🧮 Sample DAX Measures

```DAX
Total Orders = SUM(All_Orders[Quantity])
```

```DAX
Target Orders = 400000
```

---

## 🛠️ Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- CSV Data Sources
- MySQL Data Source
- Interactive Visualizations

---

## 🚀 Business Value

This dashboard enables stakeholders to:

- Monitor sales performance efficiently.
- Identify profitable brands and categories.
- Understand customer purchasing behavior.
- Optimize inventory planning.
- Improve operational efficiency.
- Make data-driven business decisions.

---

## 👨‍💻 Project Type

**Domain:** E-Commerce Analytics

**Tool:** Power BI

**Project:** Myntra Sales Dashboard
