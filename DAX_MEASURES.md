# DAX Measures Reference Guide

This document details the DAX (Data Analysis Expressions) measures and key performance metrics used in the **Super Store Sales Dashboard**.

---

## Key Performance Indicators (KPIs)

### 1. Total Sales
Calculates the aggregate gross revenue across all completed customer orders.

```dax
Total Sales = SUM('SuperStore_Sales_Dataset'[Sales])
```
- **Format**: Currency (`$#,##0`)
- **Visual Type**: Card Visual / KPI Banner
- **Benchmark Value**: ~$1.6M

---

### 2. Total Profit
Calculates net profit realized from all product sales after accounting for costs and discounts.

```dax
Total Profit = SUM('SuperStore_Sales_Dataset'[Profit])
```
- **Format**: Currency (`$#,##0`)
- **Visual Type**: Card Visual / KPI Banner
- **Benchmark Value**: ~$175K

---

### 3. Total Quantity
Calculates total units sold across all sub-categories and product line transactions.

```dax
Total Quantity = SUM('SuperStore_Sales_Dataset'[Quantity])
```
- **Format**: Whole Number (`#,##0`)
- **Visual Type**: Card Visual / KPI Banner
- **Benchmark Value**: ~22K units

---

### 4. Average Delivery Time (Days)
Measures average order fulfillment duration from order placement to shipment date.

```dax
Avg Delivery Days = AVERAGE('SuperStore_Sales_Dataset'[AvgDelivery])
```
- **Format**: Decimal / Integer (`0.0 Days`)
- **Visual Type**: Card Visual
- **Benchmark Value**: ~4 Days

---

## Analytical & Time Intelligence Measures

### 5. Profit Margin %
Measures overall profitability margin ratio.

```dax
Profit Margin % = 
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```
- **Format**: Percentage (`0.0%`)

---

### 6. Sales Year-over-Year (YoY) Growth
Calculates the percentage change in monthly sales compared to the same month in the prior year.

```dax
Sales YoY Growth % = 
VAR CurrentSales = [Total Sales]
VAR PriorYearSales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('SuperStore_Sales_Dataset'[Order Date]))
RETURN
DIVIDE(CurrentSales - PriorYearSales, PriorYearSales, 0)
```
- **Format**: Percentage (`+0.0%;-0.0%;0.0%`)

---

### 7. Total Orders Count
Measures total distinct transaction orders recorded.

```dax
Total Orders = DISTINCTCOUNT('SuperStore_Sales_Dataset'[Order ID])
```
- **Format**: Whole Number (`#,##0`)
