# **📊 Commercial Performance Dashboard 2024–2025**
### Executive Power BI dashboard analyzing revenue, profitability, margins, and commercial performance trends across regions, products, and customer segments from 2024 to 2025.

Company: Andes Retail Group  
Tool: Power BI Desktop

## 🧩 Project Description
This project develops an executive commercial performance dashboard for Andes Retail Group, aimed at analyzing revenue, costs, profitability, and margin performance between 2024 and 2025.

The analysis combines data modeling, Power Query transformations, strategic dashboard design, and executive storytelling to support business decision-making.

## 🎯 Project Objective
Build a professional dashboard capable of answering the following business question:

**How has commercial performance evolved between 2024 and 2025, and which factors explain the observed variations?**

## 🛠️ Methodology
### 1. Data Connection and Exploration

- Imported the Excel dataset into Power BI Desktop
- Reviewed and corrected data types
- Identified key columns for analysis
- Explored the overall dataset structure

### 2. Data Transformation in Power Query

- Converted the Order_Date field to Spanish (Latin America) locale format
- Corrected numeric data types
- Created a conditional column: Sales_Level

Rules:

- Revenue ≥ 1000 → High Sales
- Revenue < 1000 → Low Sales

Additional tasks:

- Validated data quality using Column Profile View
- Prepared the dataset for analysis and modeling

### 3. 🧠 Dashboard Design and Planning
## 🖥️ Overview Page

Business Question:  
**How has total revenue evolved between 2024 and 2025?**

### Selected KPIs

1. Total Revenue → Primary indicator of commercial performance.
2. Total Cost → Measures operational efficiency.
3. Total Profit → Value generated after covering costs.
4. Profit Margin (%) → Relationship between profit and revenue.

### Visualizations and Business Justification
- Monthly Revenue Trend (Line Chart)

Displays trends, seasonality patterns, and comparisons between 2024 and 2025.

- Revenue by Product Category (Bar Chart)

Highlights categories with the greatest impact on revenue and profitability.

- Revenue by Customer Type (Bar Chart)

Evaluates high-value and low-value customer segments.

- Revenue by Country (Bar Chart)

Identifies strong and weak markets.

### Visual Hierarchy
- Dashboard Title: Commercial Performance 2024–2025
- Primary KPIs displayed as top cards
- Central time-series chart
- Comparative charts for categories, countries, and customers
- Main slicer: Year

## 🔍 Detail Page

Business Question
**Which factors explain revenue declines, growth, or stability?**

### Visualizations
- Profitability by Month and Category (Seasonality Analysis)

Identifies peaks, declines, and seasonal behavior across categories.

- Revenue by Country and Region

Detects markets driving growth and those limiting performance.

- Detailed Orders Table (Fact Table)
Includes:

  Order_ID
  Customer_ID
  Year
  Region
  Customer Type
  Sales Level
  Country
  Revenue
  Cost
  Profit

Purpose:  
  Audit data quality
  Identify anomalies
  Analyze key customers
  Explain performance variations
  
Slicers

  Region
  Year

## 🧵 Executive Storytelling (SCQA Framework)
### 🖥️ Overview Page
**Situation**
The business's overall performance between 2024 and 2025 is evaluated through revenue, cost, profitability, and margin metrics.

**Complication**
Revenue shows significant fluctuations and notable differences across countries, categories, and customer segments.

**Question**
How has total revenue evolved, and what factors are influencing these changes?

**Answer**
The trend reveals strong seasonality patterns, with peaks and declines explained by variations in key product categories and differences between markets.

### 🔎 Detail Page
**Situation**
Orders, customers, regions, product categories, and monthly performance are analyzed at a granular level.

**Complication**
Performance variation is not uniform. Some markets drive growth, while others hinder it.

**Question**
Which specific elements explain revenue declines, growth, or stability?

**Answer**
Performance fluctuations are driven by unequal results across countries, category seasonality, and differences between customer segments. The detailed table enables the identification of key customers and high-impact orders.

## 💬 Executive Message (Slack – SCQA Framework)
📊 Commercial Performance Update

Team,

During 2024–2025, we observed significant revenue fluctuations, including a substantial decline during the first half of the period and a recovery toward year-end.

Growth is primarily driven by Peru and the Sports and Electronics categories, while Colombia and lower-margin customer segments are contributing to declining performance.

There are clear opportunities to optimize underperforming regions and further strengthen premium customer segments.

## 🚀 Final Deliverables
The project can be explored through:

🔗 Dashboard screenshots included at the end of this repository

✔️ Power BI file included directly in this repository

## 🛠️ Skills Demonstrated
- Power BI
- Power Query
- Data Cleaning
- Data Transformation
- Data Modeling
- KPI Design
- Business Analytics
- Executive Storytelling (SCQA)
- Dashboard Design
- Data Visualization
- Stakeholder Communication

<p align="center">
  <img src="Vista_General.png" width="700">
</p>

<p align="center">
  <img src="Vista_Detalle.png" width="700">
</p>
