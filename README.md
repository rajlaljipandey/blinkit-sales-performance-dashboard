# 🛒 Blinkit Sales Performance Dashboard

> An interactive Power BI dashboard designed to analyze Blinkit's sales performance, revenue trends, product demand, and delivery efficiency through data-driven insights.

---

## 📌 Project Overview

This project focuses on analyzing Blinkit's sales data using **Power BI**, **DAX**, and **Data Modeling** techniques.

The dashboard provides a comprehensive view of:

- Revenue performance
- Order trends
- Product demand
- Delivery status analysis
- Customer purchasing patterns

The goal is to help business stakeholders identify high-performing categories, monitor operational efficiency, and support strategic decision-making.

---

## 🚀 Dashboard Preview

![Dashboard Preview](dashboard_screenshot.png)

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|--------|----------|
| Power BI | Dashboard Development |
| DAX | KPI Calculations & Measures |
| Power Query | Data Transformation |
| Data Modeling | Relationship Management |
| CSV Files | Data Source |

---

## 📊 Key Performance Indicators (KPIs)

| Metric | Value |
|----------|----------|
| Total Revenue | ₹2.66M |
| Total Orders | 1,214 |
| Products Sold | 2,458 |
| Average Order Value | ₹2.19K |

---

## 📈 Dashboard Features

### 1️⃣ Revenue Analysis
- Revenue by Product Category
- Monthly Revenue Trend Analysis
- High Revenue Generating Categories

### 2️⃣ Product Performance Analysis
- Top 10 Products by Quantity Sold
- Product Demand Comparison
- Best-Selling Product Identification

### 3️⃣ Delivery Performance Analysis
- On-Time Deliveries
- Slightly Delayed Deliveries
- Significantly Delayed Deliveries
- Delivery Status Distribution

### 4️⃣ Interactive Filters
Users can dynamically filter dashboard insights using:

- Category
- Brand
- Payment Method

---

## 📂 Data Model

The dashboard uses a relational data model consisting of:

### blinkit_orders
Contains:
- Order Details
- Customer Information
- Payment Method
- Delivery Status
- Order Date

### blinkit_order_items
Contains:
- Product IDs
- Quantity Sold
- Unit Price

### blinkit_products
Contains:
- Product Information
- Category
- Brand
- Price Details

---

## 📌 DAX Measures Used

### Total Revenue

```DAX
Total Revenue =
SUMX(
    blinkit_order_items,
    blinkit_order_items[quantity] *
    blinkit_order_items[unit_price]
)
```

### Total Orders

```DAX
Total Orders =
DISTINCTCOUNT(blinkit_orders[order_id])
```

### Products Sold

```DAX
Products Sold =
SUM(blinkit_order_items[quantity])
```

### Average Order Value

```DAX
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders]
)
```

---

## 🔍 Key Insights

### 📌 Revenue Insights
- Dairy & Breakfast generated the highest revenue.
- Revenue remained relatively stable across the analyzed period.
- Some categories significantly outperformed others in sales contribution.

### 📌 Product Insights
- A small set of products contributed heavily to total sales volume.
- Top-selling products consistently drove category performance.

### 📌 Operational Insights
- Approximately 69% of orders were delivered on time.
- Delivery delays represented a smaller portion of total orders.
- Delivery performance can be monitored for operational improvement.

---

## 💡 Business Impact

This dashboard enables businesses to:

- Monitor overall sales performance
- Identify high-performing product categories
- Track delivery efficiency
- Improve inventory planning
- Support data-driven business decisions
- Enhance operational performance

---

## 📁 Repository Structure

```text
blinkit-sales-performance-dashboard
│
├── blinkit_orders.csv
├── blinkit_order_items.csv
├── blinkit_products.csv
├── blinkit_sales_analysis.pbix
├── dashboard_screenshot.png
└── README.md
```

---

## 🎯 Skills Demonstrated

- Power BI Dashboard Development
- Data Modeling
- DAX Calculations
- Power Query
- Data Visualization
- Business Intelligence Reporting
- KPI Design
- Interactive Dashboard Design

---

## 👨‍💻 Author

**Raj Lalji Pandey**

📧 Open to Data Analyst, Business Analyst, and BI Analyst opportunities.

### Connect with Me

- LinkedIn: [www.linkedin.com/in/raj-lalji-pandey](https://www.linkedin.com/in/rajlaljipandey/)
- GitHub: https://github.com/rajlaljipandey

---

⭐ If you found this project useful, consider giving it a star!
