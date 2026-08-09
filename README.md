# Sales Analytics Project (Power BI Dashboard)

## Overview

This project presents an interactive **Sales Analytics** report built in Power BI. It provides insights into sales performance, profitability, and trends using data modeling, DAX, and visual dashboards.

## Project Structure

### 1. Dataset
Includes the following columns:
- Date  
- Region  
- Product  
- Units Sold  
- Unit Price  
- Cost per Unit
- <a href="https://github.com/NafizNewaz/Sales_Dashboard_Power_BI/blob/main/dataset.xlsx">Dataset</a> 

### 2. Data Preparation (Power Query)
- Created calculated columns:
  - Total Sales  
  - Total Cost  
  - Profit  
  - Profit Margin  
- Added **Sales Status** using a conditional column  

### 3. Data Modeling (Table View)
- Created a measure:
  - Average Sales  

### 4. Report View
<a href="https://github.com/NafizNewaz/Sales_Dashboard_Power_BI/blob/main/Sales%20Dashboard%20Task.pbix">Dashboard</a> view

#### Page 1
- Slicers: Region, Product  
- Line Chart: Total Sales & Profit by Month-Year  
- Bar Chart: Sales & Profit by Product  
- Table: Month, Total Sales, Profit, Sales Status  

#### Page 2
- Matrix Table: Day, Product, Total Sales, Cost per Unit  
- Table: Month, Product, Total Sales, Average Sales, Units Sold, Sales Status  

## Tools Used

- Power BI  
- Power Query  
- DAX  
- Data Visualization  

## Usage

Open the Power BI file → Navigate between report pages → Use slicers to explore insights.
