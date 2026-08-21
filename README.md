# Super Store Sales Dashboard (Power BI)

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)](DAX_MEASURES.md)
[![Data Modeling](https://img.shields.io/badge/Data_Modeling-Star_Schema-green?style=for-the-badge)](DATASET_DICTIONARY.md)

An interactive, executive-level Power BI dashboard analyzing **Super Store Sales** operations. This solution transforms raw transactional data into actionable business intelligence across sales performance, profit margins, shipping modes, geographic trends, and customer segment dynamics.

---

## Dashboard Preview

![Super Store Sales Dashboard Preview](dashboard_preview.png)

---

## Executive Summary & Key Insights

- **Gross Revenue**: Generated over **.56M+ Total Sales** across all regions and categories.
- **Net Profitability**: Achieved ** Total Profit**, driven predominantly by high-margin product categories.
- **Volume & Fulfillment**: Processed **22K+ items sold** with an average fulfillment cycle of **~4 Delivery Days**.
- **Top Product Category**: **Office Supplies** generated the highest overall order volume and steady margins, followed by **Technology** and **Furniture**.
- **Logistics Preference**: **Standard Class** was the dominant shipping choice (>60% of volume), proving cost-effective for standard retail orders.
- **Primary Segment**: The **Consumer** segment contributed the highest share of gross revenue (~50%+ of overall sales).

---

## Key Performance Indicators (KPIs)

| Metric | Business Value | Visual Representation | Reference Formula |
| :--- | :--- | :--- | :--- |
| **Total Sales** | **.6M** | Card Visual | SUM(Sales) |
| **Total Profit** | **** | Card Visual | SUM(Profit) |
| **Total Quantity** | **22K** | Card Visual | SUM(Quantity) |
| **Avg Delivery** | **~4 Days** | Card Visual | AVERAGE(AvgDelivery) |

---

## Dashboard Architecture & Visual Breakdown

The dashboard is structured on a 16:9 canvas featuring **14 analytical visuals**:

### 1. Executive KPI Header Banner
- **Sales Card**: Highlighting total revenue (.6M).
- **Quantity Card**: Highlighting total units sold (22K).
- **Profit Card**: Highlighting total net profit ().
- **Avg Delivery Card**: Highlighting mean fulfillment lead time (~4 days).

### 2. Comparative Category Analysis
- **Sales by Category**: Clustered bar chart comparing revenue across Office Supplies, Furniture, and Technology.
- **Sales by Sub-Category**: Horizontal bar chart detailing top-performing sub-categories (Phones, Chairs, Storage, Binders, Paper).
- **Sales by Ship Mode**: Bar chart categorizing orders across Standard Class, Second Class, First Class, and Same Day shipping.

### 3. Time Series & YoY Trend Analysis
- **Monthly Sales by YoY**: Area chart tracking monthly revenue fluctuations across multi-year cycles.
- **Monthly Profit by YoY**: Area chart evaluating profit margins and seasonal dips month-over-month.

### 4. Demographics & Geographic Insights
- **State-wise Sales Map**: Interactive bubble map displaying geographic sales distribution and profit intensity across US states.
- **Sales by Segment**: Donut chart detailing revenue share between Consumer, Corporate, and Home Office segments.
- **Sales by Payment Mode**: Donut chart tracking order settlement methods (COD, Online, Cards).
- **Region Slicer**: Interactive global filter enabling dynamic slice-and-dice by West, East, Central, and South regions.

---

## Dataset & Schema Overview

The dashboard utilizes the SuperStore_Sales_Dataset table comprising **12 core transactional attributes**:

- **Temporal**: Order Date
- **Financial Metrics**: Sales, Profit, Quantity, AvgDelivery
- **Taxonomic Dimensions**: Category, Sub-Category
- **Operational Dimensions**: Ship Mode, Payment Mode, Segment
- **Geographic Dimensions**: Region, State

> For full field definitions, types, and descriptions, inspect the [DATASET_DICTIONARY.md](DATASET_DICTIONARY.md) guide.  
> A sample CSV dataset is available at [SuperStore_Sales_Dataset.csv](SuperStore_Sales_Dataset.csv).

---

## DAX Measures Reference

All business logic and key calculations are defined using custom DAX expressions.

`dax
Total Sales = SUM('SuperStore_Sales_Dataset'[Sales])
Total Profit = SUM('SuperStore_Sales_Dataset'[Profit])
Total Quantity = SUM('SuperStore_Sales_Dataset'[Quantity])
Avg Delivery Days = AVERAGE('SuperStore_Sales_Dataset'[AvgDelivery])
`

> For the full catalog of measures including YoY time intelligence and percentage ratios, view [DAX_MEASURES.md](DAX_MEASURES.md).

---

## How to Open & Use the Dashboard

1. **Prerequisites**:
   - Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (latest version recommended).
2. **Launch Dashboard**:
   - Open [Super store sales dashboard.pbix](Super store sales dashboard.pbix) in Power BI Desktop.
3. **Interactivity**:
   - Use the **Region Slicer** to filter all visual containers by region.
   - Click on any bar or pie slice to cross-highlight connected trends across sales, profit, and state maps.

---

## Project Structure

`
Power-BI-Super-store-sales-dashboard/
├── README.md                        # Master project documentation
├── Super store sales dashboard.pbix # Interactive Power BI Dashboard file
├── dashboard_preview.png            # High-resolution dashboard screenshot
├── DAX_MEASURES.md                  # Comprehensive DAX calculation catalog
├── DATASET_DICTIONARY.md            # Dataset field specifications and data types
├── sample_data/
│   └── SuperStore_Sales_Dataset.csv  # Sample transactional CSV dataset
└── .gitignore                       # Git exclusion rules for Power BI workspace
`

---

## Author

**Vikas Adhikari**  
*Data Analyst & Power BI Developer*
