# 🛒 Blinkit Sales Analysis Dashboard | Power BI

## 📌 Project Overview

This Power BI project focuses on analyzing Blinkit's sales performance, customer satisfaction, and inventory distribution. The dashboard transforms raw grocery sales data into meaningful business insights through interactive visualizations and KPI tracking.

The objective of this project is to help stakeholders understand sales trends, customer preferences, outlet performance, and inventory distribution, enabling data-driven business decisions.

---

## 🎯 Business Requirement

To conduct a comprehensive analysis of Blinkit's sales performance, customer satisfaction, and inventory distribution in order to identify key insights and opportunities for optimization using Power BI dashboards and visual analytics.

---

## 🛠️ Project Workflow

The project was completed following a structured data analytics process:

### 1. Requirement Gathering / Business Understanding

* Understanding business goals and stakeholder requirements.
* Identifying KPIs and reporting needs.

### 2. Data Walkthrough

* Reviewing the Blinkit grocery dataset.
* Understanding available fields and business context.

### 3. Data Connection

* Importing data into Power BI.
* Establishing data sources and connections.

### 4. Data Cleaning & Quality Check

* Handling missing values.
* Removing duplicates.
* Standardizing data formats.
* Validating data quality.

### 5. Data Modeling

* Creating relationships between tables.
* Building an optimized data model.

### 6. Data Processing

* Transforming and preparing data using Power Query.

### 7. DAX Calculations

* Creating calculated measures and KPIs.
* Implementing business logic using DAX.

### 8. Dashboard Layout Design

* Designing dashboard structure and navigation.
* Ensuring user-friendly visualization placement.

### 9. Charts Development & Formatting

* Creating interactive charts and visualizations.
* Applying consistent formatting and themes.

### 10. Dashboard Development

* Integrating KPIs, filters, slicers, and visual elements.

### 11. Insights Generation

* Extracting meaningful business insights.
* Identifying trends, opportunities, and performance indicators.

---

# 📊 Key Performance Indicators (KPIs)

The dashboard tracks the following business metrics:

### 💰 Total Sales

Overall revenue generated from all products sold.

### 📈 Average Sales

Average revenue generated per transaction.

### 📦 Number of Items

Total count of items sold across all outlets.

### ⭐ Average Rating

Average customer rating received for products.

---

# 📉 Dashboard Visualizations

## 1. Total Sales by Fat Content

### Objective

Analyze how fat content influences total sales performance.

### Visualization

Donut Chart

### Metrics Evaluated

* Total Sales
* Average Sales
* Number of Items
* Average Rating

---

## 2. Total Sales by Item Type

### Objective

Identify top-performing product categories based on sales.

### Visualization

Bar Chart

### Metrics Evaluated

* Total Sales
* Average Sales
* Number of Items
* Average Rating

---

## 3. Fat Content by Outlet for Total Sales

### Objective

Compare total sales across different outlets segmented by fat content.

### Visualization

Stacked Column Chart

### Metrics Evaluated

* Total Sales
* Average Sales
* Number of Items
* Average Rating

---

## 4. Total Sales by Outlet Establishment

### Objective

Evaluate how outlet establishment year impacts sales performance.

### Visualization

Line Chart

### Metrics Evaluated

* Total Sales Trends
* Outlet Growth Analysis

---

## 5. Sales by Outlet Size

### Objective

Analyze the relationship between outlet size and sales generation.

### Visualization

Donut Chart / Pie Chart

### Metrics Evaluated

* Total Sales Distribution
* Outlet Size Contribution

---

## 6. Sales by Outlet Location

### Objective

Understand geographic sales distribution across locations.

### Visualization

Funnel Map

### Metrics Evaluated

* Location-wise Sales Performance

---

## 7. All Metrics by Outlet Type

### Objective

Provide a complete comparison of business performance across outlet types.

### Visualization

Matrix Card

### Metrics Evaluated

* Total Sales
* Average Sales
* Number of Items
* Average Rating

---

# 🧮 DAX Measures Used

The dashboard includes custom DAX calculations such as:

```DAX
Total Sales = SUM(BlinkIT[Sales])

Average Sales = AVERAGE(BlinkIT[Sales])

Number of Items = COUNT(BlinkIT[Item Identifier])

Average Rating = AVERAGE(BlinkIT[Rating])
```

---

# 🔍 Key Business Insights

### Sales Performance

* Identified high-revenue product categories.
* Evaluated overall sales contribution by outlet type.

### Customer Preferences

* Analyzed sales distribution based on fat content.
* Compared customer ratings across product categories.

### Outlet Analysis

* Compared performance across outlet sizes.
* Evaluated outlet establishment trends and growth.

### Geographic Distribution

* Identified high-performing outlet locations.
* Assessed regional sales contribution.

### Inventory Understanding

* Examined item distribution and product category performance.



# 💻 Tools & Technologies Used

* Power BI Desktop
* Power Query
* DAX (Data Analysis Expressions)
* Microsoft Excel
* Data Modeling
* Data Visualization

# 🚀 Project Outcomes

This dashboard helps business stakeholders:

✔ Monitor overall sales performance

✔ Track customer satisfaction metrics

✔ Compare outlet performance

✔ Identify profitable product categories

✔ Understand geographic sales distribution

✔ Make informed business decisions through data visualization



# 👩‍💻 Author

**Jayashri Suryawanshi**

Aspiring Data Analyst | Power BI Developer

### Skills

* Power BI
* SQL
* Excel
* Data Visualization
* DAX
* Data Analytics



⭐ If you found this project useful, feel free to star the repository.
