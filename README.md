# Samsung Electronics Distribution Analysis | Supply Chain & Logistics BI

## 📌 Project Overview

This project presents a **Business Intelligence analysis of Samsung Electronics distribution operations**, designed to evaluate sales, profitability, logistics performance, delivery efficiency, and regional distribution activities.

The project uses data analytics and visualization techniques to transform raw distribution data into actionable business insights. The analysis focuses on understanding how products move through the supply chain, identifying operational inefficiencies, and supporting data-driven decisions.

The project was developed as a **Supply Chain & Logistics Business Intelligence portfolio project** using Microsoft Excel and Power BI.

---

## 📑 Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Project Objectives](#project-objectives)
4. [Project Scope](#project-scope)
5. [Tools & Technologies](#tools--technologies)
6. [Repository Structure](#repository-structure)
7. [Data Sources & Dataset](#data-sources--dataset)
8. [Data Preparation & Cleaning](#data-preparation--cleaning)
9. [Data Model & Schema](#data-model--schema)
10. [Data Analysis & KPIs](#data-analysis--kpis)
11. [Dashboard Development](#dashboard-development)
12. [Key Insights](#key-insights)
13. [Business Recommendations](#business-recommendations)
14. [Assumptions & Limitations](#assumptions--limitations)
15. [Future Enhancements](#future-enhancements)
16. [Project Deliverables](#project-deliverables)
17. [Author](#author)

---

## 1. Business Problem

Effective distribution management is critical to ensuring that products reach customers on time while maintaining profitability and controlling logistics costs.

The objective of this project is to analyze Samsung Electronics distribution data and identify patterns in:

* Order and sales performance
* Revenue and profitability
* Product distribution
* Regional performance
* Freight and logistics costs
* Delivery performance
* On-time delivery
* Customer and order activity
* Distribution trends over time

The analysis provides a centralized view of distribution performance and helps identify areas where operational efficiency can be improved.

---

## 2. Project Objectives

The major objectives of this project are to:

* Analyze overall distribution performance.
* Track revenue, profit, and order volume.
* Evaluate logistics and freight costs.
* Measure delivery performance.
* Identify regional and product-level performance.
* Analyze monthly and yearly distribution trends.
* Identify operational inefficiencies.
* Develop interactive Power BI dashboards.
* Provide data-driven recommendations for improving supply chain performance.

---

## 3. Project Scope

The analysis covers key areas of Samsung Electronics distribution operations, including:

### Sales & Revenue

* Total Revenue
* Total Orders
* Sales trends
* Product performance
* Regional performance

### Profitability

* Total Profit
* Profit Margin
* Revenue vs Profit
* Year-over-Year performance

### Logistics

* Freight Cost
* Delivery performance
* On-time delivery
* Delivery delays
* Transportation activity

### Distribution

* Regional distribution
* Product distribution
* Order volume
* Customer activity
* Distribution trends

---

## 4. Tools & Technologies

| Tool                | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| **Microsoft Excel** | Data preparation, cleaning and validation                  |
| **Power Query**     | Data transformation and preparation                        |
| **Power BI**        | Data modelling, DAX calculations and dashboard development |
| **DAX**             | KPI calculations and business intelligence metrics         |
| **GitHub**          | Project documentation and portfolio presentation           |

---

## 5. Repository Structure

```text
samsung-electronics-distribution-analysis/
│
├── Data/
│   └── Samsung_Distribution_Data.xlsx         # Cleaned and transformed data used for analysis and dashboard 
│
├── Dashboard/
│   └── Samsung_Distribution_Analysis.pbix    # Contains the interactive Excel dashboard  
│
├── Dashboard_Images/
│   ├── Overview_Dashboard.png
|   ├── Logistics_Analysis.png
│   └── Data_Model.Png                       # Dashboard screenshots and exported visuals        
│
├── Documentation/
│   └── Project_Documentation.pdf           # Contains the business insights report
│
└── README.md                               # Project documentation and overview
```

---

## 6. Data Sources & Dataset

The dataset was structured to be Simulated for academic/portfolio purposes and not affiliated with or provided by Samsung Electronics.

The dataset contains transactional and operational information required to evaluate distribution performance.

### Key Data Fields

* Order Date
* Delivery Date
* Product
* Product Category
* Customer
* Region
* Country
* Quantity
* Unit Price
* Revenue
* Cost
* Profit
* Freight Cost
* Delivery Status
* Delivery Days
* Order Status

The dataset was prepared specifically for portfolio-based **Supply Chain & Logistics Business Intelligence analysis**.

---

## 7. Data Preparation & Cleaning

Before analysis, the dataset was prepared and validated to improve data quality and consistency.

### Data Cleaning Activities

* Removed duplicate records.
* Checked for missing values.
* Standardized product names.
* Standardized regional classifications.
* Corrected date formats.
* Validated numerical fields.
* Checked revenue and cost calculations.
* Created calculated columns where required.
* Standardized categorical values.
* Checked delivery and order status values.

Power Query was used to support data transformation and preparation before loading the data into Power BI.

---

## 8. Data Model & Schema

The Power BI model was structured to support efficient analysis of distribution and logistics performance.

The model connects transactional data with relevant dimensions such as:

```text
                 ┌──────────────┐
                 │    Date      │
                 └──────┬───────┘
                        │
                        │
┌──────────────┐   ┌────▼─────────┐   ┌──────────────┐
│   Product    │───│ Distribution │───│   Customer   │
└──────────────┘   │ Transactions │   └──────────────┘
                   └────┬─────────┘
                        │
                        │
                 ┌──────▼───────┐
                 │    Region    │
                 └──────────────┘
```

The model was designed to allow interactive filtering and analysis across different dimensions of the distribution operation.

---

## 9. Data Analysis & KPIs

The analysis uses DAX measures to calculate important business performance indicators.

### Core KPIs

* Total Revenue
* Total Cost
* Total Profit
* Profit Margin
* Total Orders
* Total Quantity
* Average Order Value
* Total Freight Cost
* Average Freight Cost
* On-Time Delivery %
* Delayed Orders
* Delivery Performance

### Time Intelligence

The dashboard also supports time-based analysis including:

* Monthly Revenue
* Monthly Profit
* Year-to-Date Revenue
* Year-to-Date Profit
* Previous Year Revenue
* Previous Year Profit
* Year-over-Year Growth

These metrics enable management to compare current performance with previous periods.

---

## 10. Dashboard Development

The Power BI solution consists of two major dashboard pages.

### 📊 Page 1 — Distribution Overview

The Overview dashboard provides a high-level summary of distribution performance.

Key components include:

* Revenue KPI
* Profit KPI
* Orders KPI
* Quantity KPI
* Profit Margin
* Monthly Revenue Trend
* Monthly Profit Trend
* Revenue vs Profit
* Regional Performance
* Product Performance

The page is designed to give decision-makers a quick understanding of overall business performance.


### 🚚 Page 2 — Logistics Analysis

The Logistics Analysis dashboard focuses specifically on supply chain and distribution operations.

Key analysis includes:

* Freight Cost
* Delivery Performance
* On-Time Delivery %
* Delayed Orders
* Delivery Trends
* Regional Logistics Performance
* Product Distribution
* Transportation Performance

This page helps identify operational issues that may affect customer satisfaction and distribution efficiency.

---

## 11. Key Insights

The analysis is designed to answer important business questions such as:

### Sales Performance

* Which products generate the highest revenue?
* Which regions contribute the most to sales?
* How does revenue change over time?

### Profitability

* Which products generate the highest profit?
* Which regions have the strongest profit margins?
* Are increasing sales translating into higher profits?

### Logistics Performance

* What percentage of orders are delivered on time?
* Which regions experience the most delivery delays?
* How much is being spent on freight?
* Which products or regions have higher logistics costs?

### Distribution Performance

* Which products have the highest order volume?
* Which regions have the strongest distribution activity?
* Where are operational improvements required?

---

## 12. Business Recommendations

Based on the analysis, management can use the findings to:

### 1. Optimize Freight Costs

Review transportation routes, carriers, and shipment volumes to identify opportunities for reducing freight expenditure.

### 2. Improve Delivery Performance

Investigate regions and operational areas with high delivery delays and develop targeted improvement strategies.

### 3. Focus on High-Performing Products

Prioritize products that consistently generate strong revenue and profitability.

### 4. Improve Regional Distribution

Use regional performance data to optimize inventory allocation and distribution resources.

### 5. Monitor Profitability

Track profit margins alongside revenue to ensure that sales growth is contributing to sustainable business performance.

### 6. Strengthen Data-Driven Decision Making

Use Power BI dashboards to provide management with an interactive and centralized view of distribution performance.

---

## 13. Assumptions & Limitations

* The dataset is designed for analytical and portfolio purposes.
* Some operational values may represent simulated business scenarios.
* The analysis is dependent on the quality and completeness of the available data.
* External factors such as fuel prices, exchange rates, geopolitical events, and supplier disruptions are outside the scope of this analysis.
* The dashboard focuses primarily on distribution and logistics performance rather than the complete Samsung global supply chain.

---

## 14. Future Enhancements

Future versions of the project could include:

* Real-time logistics tracking.
* Predictive demand forecasting.
* Inventory optimization.
* Supplier performance analysis.
* Route optimization.
* Transportation cost forecasting.
* Machine learning-based delivery delay prediction.
* Automated Power BI data refresh.
* Integration with real-world logistics APIs.
* What-if analysis for logistics cost optimization.

---

## 15. Project Deliverables

The project deliverables include:

* Cleaned distribution dataset
* Data transformation workflow
* Power BI data model
* DAX measures
* Distribution Overview dashboard
* Logistics Analysis dashboard
* Business insights
* Supply chain recommendations
* Project documentation

---

## 16. Author

**Adeyemi Kaosarat Odunayo**

**Aspiring Business Intelligence Analyst | Supply Chain & Logistics Analytics**

### Skills

* Microsoft Excel
* SQL
* Power BI
* DAX
* Power Query
* Data Cleaning
* Data Visualization
* Business Intelligence
* Supply Chain & Logistics Analytics

### Connect With Me

* **LinkedIn:** (https://www.linkedin.com/in/adeyemi-kaosarat-451ab635a/)
* **GitHub:** (https://github.com/adeyemikaosarat)

---

## ⭐ Project Summary

This project demonstrates how **Business Intelligence can be applied to Supply Chain & Logistics operations** to transform distribution data into meaningful insights.

By combining **Excel, Power Query, Power BI, and DAX**, the project provides an interactive analytical solution for monitoring sales, profitability, logistics costs, delivery performance, and regional distribution.

> **Turning distribution data into actionable business intelligence.**
# template
