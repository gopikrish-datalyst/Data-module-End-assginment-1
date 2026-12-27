# Sales Data Analysis Using Excel

## Project Overview
Cleaned and analyzed sales data using Microsoft Excel to understand product performance, store sales, quantities, and profits.

## Data Cleaning & Preparation

**Customer Dimension**
- Removed unwanted spaces using TRIM.
- Standardized names using PROPER.
- Replaced inconsistent values.
- Filled missing loyalty values using MODE.

**Product Dimension**
- Standardized Product IDs.
- Filled missing Cost and Stock values using category-wise averages.
- Calculated Stock Value using the PRODUCT function.

**Sales Fact**
- Removed the unnecessary Sales ID column.
- Filled missing values in Quantity, Unit Price, and Discount.
- Formatted dates as DD-MM-YYYY.
- Used XLOOKUP to retrieve product cost.
- Calculated Profit.

**Store Dimension**
- Calculated Total Sales using SUMIF.
- Added Total Quantity, Total Discount, and Total Profit by Store ID.

## Data Analysis
- Performed Descriptive Statistics on Sales Amount vs. Stock Value.
- Created Pivot Tables for Store Sales, Quantity Ordered, and Profit.

## Dashboard
- Created an interactive Excel Dashboard.
- Added charts and slicers.
- Used Report Connections to filter all charts with a single slicer.

## Tools & Functions Used
Microsoft Excel | TRIM | PROPER | MODE | AVERAGE | PRODUCT | XLOOKUP | SUMIF | Pivot Tables | Charts | Slicers

## Outcome
Created a cleaned dataset, analyzed sales performance, and developed an interactive dashboard to support data-driven insights.