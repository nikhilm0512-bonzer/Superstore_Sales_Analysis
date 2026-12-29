# Superstore Sales Analysis & Business Intelligence Dashboard

## 1. Project Overview

This project focuses on analyzing retail sales data to identify business trends, evaluate sales and profitability, and build interactive dashboards using Microsoft Excel and Power BI.

The project follows an end-to-end data analytics workflow, starting with data cleaning and exploratory analysis and progressing to relational data modelling, database management, and business intelligence reporting.

## 2. Business Objectives

- Analyze overall sales, profit, orders, and quantity.
- Understand sales performance across product categories and sub-categories.
- Evaluate profitability across different regions.
- Analyze monthly sales and profit trends.
- Compare sales performance across shipping modes.
- Identify patterns in discounts and profitability.
- Build interactive dashboards to support data-driven decision-making.

## 3. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, formulas, VLOOKUP, PivotTables, Power Query, and dashboard creation |
| Python | Data cleaning and exploratory data analysis |
| Pandas | Data manipulation and transformation |
| SQLite | Relational database creation and storage |
| Power BI | Interactive dashboard development and visualization |
| DAX | KPI calculations and analytical measures |
| CSV | Data exchange and model table exports |

## 4. Project Workflow

1. Imported and inspected the raw Superstore dataset using Microsoft Excel.
2. Performed data cleaning, calculations, PivotTable analysis, and created an initial Excel dashboard.
3. Used Python and Pandas for data cleaning and exploratory data analysis.
4. Designed a relational data model using fact and dimension tables.
5. Exported the model tables into CSV files.
6. Created and verified a SQLite database.
7. Imported the model tables into Power BI.
8. Established relationships between fact and dimension tables.
9. Created DAX measures and developed an interactive Power BI dashboard.
10. Tested dashboard interactivity using Year, Region, and Category slicers.

## 5. Data Model

The project uses a fact-and-dimension table structure.

### Fact Table
- Fact_Sales

### Dimension Tables
- Dim_Customer
- Dim_Product
- Dim_Date
- Dim_Geography
- Dim_ShipMode

The model separates transactional sales data from descriptive business dimensions to support structured analysis and reporting.

## 6. Key Performance Indicators (KPIs)

- Total Sales
- Total Profit
- Total Orders
- Total Quantity

## 7. Dashboard Features

### Excel Dashboard
- Sales and profit analysis
- Category and regional performance
- PivotTable-based reporting
- Interactive business summaries

### Power BI Dashboard
- Monthly Sales Trend
- Monthly Profit Trend
- Sales by Category
- Sales by Sub-Category
- Profit by Region
- Sales by Ship Mode
- Interactive Year, Region, and Category slicers

## 8. Repository Structure

```text
Superstore_Sales_Analysis/
│
├── PowerBI/
│   ├── Superstore_Dashboard.pbix
│   └── Screenshots/
│       └── dashboard.png
│
├── Data_Model_Tables/
│
├── superstore_model.db
│
├── README.md
│
└── Python_Notebooks/
```

*Note: The repository structure can be updated to reflect the final notebook and Excel file locations.*

## 9. Learning Outcomes

- Practical experience in data cleaning and preprocessing.
- Exploratory data analysis using Python and Pandas.
- Excel-based business reporting and dashboard development.
- Understanding of fact and dimension tables.
- Relational data modelling and SQLite database management.
- Power BI data relationships and DAX measures.
- Interactive dashboard development and business reporting.

## 10. Conclusion

This project demonstrates an end-to-end data analytics workflow, combining spreadsheet-based analysis, Python programming, relational data modelling, database management, and business intelligence visualization.

It showcases practical skills in transforming raw retail data into structured information and interactive dashboards that support business analysis and decision-making.
