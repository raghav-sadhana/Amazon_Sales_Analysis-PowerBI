# Amazon Product Sales Analysis (Power BI Project)

## Overview
This project analyzes Amazon product listing data using **Power BI** to uncover business insights such as sales trends, category-wise performance, top products, and customer interest. The project covers data modelling, a custom date table, time-intelligence DAX measures (YTD and QTD), and an interactive dashboard with KPI cards, charts, and a year slicer.

![Dashboard](Dashboard.png)

## Objective
The goal of this project is to answer key business questions such as:
- What are the year-to-date (YTD) and quarter-to-date (QTD) sales?
- How many products have been sold and how many reviews have been received year to date?
- How do YTD sales build up month by month and week by week?
- What are the total sales by product category?
- Which are the top 5 products by YTD sales and by YTD reviews?

## Dataset
The dataset (`Amazon_Combined_Data.xlsx`) contains 89,082 product-listing records from 3 Jan 2019 to 31 Dec 2022, with the following columns:

| Column | Description |
|---|---|
| Product Category | Category of the product (8 categories: Men Shoes, Men Clothes, Camera, Toys, Car Accessories, Mobile & Accessories, Audio Video, Laptop) |
| Product Description | Name of the product |
| Price(Dollar) | Price of the product listing in US dollars |
| Number of reviews | Number of customer reviews for the product |
| Shipment | Shipping text (mostly "Ships to Bangladesh") |
| Order Date | Date of the order |

## Tools Used
- **Power BI Desktop**
- Power BI concepts: data modelling, calendar (date) table, relationships, DAX time intelligence, KPI cards, Top N filters, slicers, custom dashboard design

## Project Workflow

### 1. Data Loading
Loaded the Excel dataset into Power BI as the `Amazon_Data` table.

### 2. Data Modelling
- Created a calendar table (`Calendar_Table`) using DAX and marked it as a date table
- Created a one-to-many relationship between `Calendar_Table[Date]` and `Amazon_Data[Order Date]`
- Added Year, Month, Quarter, and week number columns

### 3. DAX Measures (Key Measures)

**1. Total sales**
```DAX
Total_sales = SUM( Amazon_Data[Price(Dollar)] )
```

**2. Year-to-date sales**
```DAX
YTD_sales = TOTALYTD( SUM( Amazon_Data[Price(Dollar)] ), Calendar_Table[Date] )
```

**3. Quarter-to-date sales**
```DAX
QTD_sales = TOTALQTD( SUM( Amazon_Data[Price(Dollar)] ), Calendar_Table[Date] )
```

**4. Year-to-date products sold (each row is one product listing)**
```DAX
YTD_product_sold = TOTALYTD( COUNT( Amazon_Data[Product Category] ), Calendar_Table[Date] )
```

**5. Year-to-date reviews**
```DAX
YTD_reviews = TOTALYTD( SUM( Amazon_Data[Number of  reviews] ), Calendar_Table[Date] )
```

**6. Calendar table**
```DAX
Calendar_Table = CALENDAR( MIN( Amazon_Data[Order Date] ), MAX( Amazon_Data[Order Date] ) )
```

**7. Week number (Monday start)**
```DAX
WEEKNUM = WEEKNUM( Calendar_Table[Date], 2 )
```

### 4. Dashboard Design
- **KPI cards:** YTD Sales, QTD Sales, YTD Products Sold, YTD Reviews
- **Total Sales by Product Category** (column chart)
- **Top 5 Products by YTD Sales** and **Top 5 Products by YTD Reviews** (bar charts using a Top N filter on Product Description)
- **YTD Sales by Month** (line chart) and **YTD Sales by Week** (column chart)
- **Year slicer** that filters every visual
- Custom layout with a navy and blue theme, icons, and rounded cards

### 5. Validation
Checked that the December YTD value for a year equals that year's total sales, and that the visuals agree when a single year is selected.

## Assumptions
- The dataset has no quantity or sales column, so **sales = the sum of Price**, treating each row as one product listing.
- **Reviews are used as an indicator of customer interest.** They are a proxy, because a product listed for longer can collect more reviews.
- With no year selected, the YTD and QTD measures use the latest date in the data (2022).

## Key Insights
- 2022 YTD sales are **$2.18M**, with QTD sales of **$811.09K**.
- 2022 YTD products sold are **27.75K**, with **19.42M** YTD reviews.
- Camera and Men Shoes are the two highest-selling product categories by total sales.
- A small number of products receive most of the reviews, with SanDisk products leading the top 5 by YTD reviews.
- YTD sales build steadily through the year, which shows consistent growth through the months.

## Repository Structure
```
Amazon_Sales_Analysis-PowerBI/
│── Amazon_Sales_Analysis.pbix
│── Amazon_Combined_Data.xlsx
│── Dashboard.png
│── README.md
```

## How to Use
1. Clone or download this repository
2. Open `Amazon_Sales_Analysis.pbix` in Power BI Desktop
3. If prompted, point the data source to `Amazon_Combined_Data.xlsx` (Home → Transform data → Data source settings)
4. Use the Year slicer to explore the dashboard for each year

## Author
*Raghav Sadhana*  
[LinkedIn](https://www.linkedin.com/in/raghav-sadhana-710a1a318) | [GitHub](https://github.com/raghav-sadhana)
