# Amazon Product Sales Analysis | Power BI Dashboard

An interactive Power BI dashboard that analyses Amazon product listings from 2019 to 2022. It tracks sales and customer-interest KPIs (YTD, QTD), compares product categories, and surfaces the top products by sales and reviews.

![Dashboard](Dashboard.png)

## Project Overview

- **Goal:** turn raw product-listing data into a clear, interactive report that answers common business questions about sales performance and customer interest.
- **Tool:** Power BI Desktop (DAX, data modelling, report design).
- **Data:** `Amazon_Combined_Data.xlsx`, with 89,082 rows covering orders from 3 Jan 2019 to 31 Dec 2022.

## Dataset

| Column | Description |
|---|---|
| Product Category | 8 categories: Men Shoes, Men Clothes, Camera, Toys, Car Accessories, Mobile & Accessories, Audio Video, Laptop |
| Product Description | Product name |
| Price(Dollar) | Price of the product listing in US dollars |
| Number of reviews | Number of customer reviews for the product |
| Shipment | Shipping text (mostly "Ships to Bangladesh") |
| Order Date | Date of the order |

## Business Questions Answered

**KPIs**
1. What are the year-to-date (YTD) sales?
2. What are the quarter-to-date (QTD) sales?
3. How many products have been sold year to date?
4. How many reviews have been received year to date?

**Charts**
5. How do YTD sales build up month by month?
6. How do YTD sales build up week by week?
7. What are the total sales by product category?
8. Which are the top 5 products by YTD sales?
9. Which are the top 5 products by YTD reviews?

## Data Model

- **Amazon_Data**: fact table (the product listings).
- **Calendar_Table**: date table created in DAX, marked as a date table, and related to `Amazon_Data[Order Date]` (one-to-many).
- Date columns added: Year, Month, Quarter and Week number (`WEEKNUM`, Monday start).

```DAX
Calendar_Table = CALENDAR( MIN(Amazon_Data[Order Date]), MAX(Amazon_Data[Order Date]) )
```

## Key DAX Measures

```DAX
Total_sales      = SUM( Amazon_Data[Price(Dollar)] )

YTD_sales        = TOTALYTD( SUM( Amazon_Data[Price(Dollar)] ), Calendar_Table[Date] )

QTD_sales        = TOTALQTD( SUM( Amazon_Data[Price(Dollar)] ), Calendar_Table[Date] )

-- Each row is one product listing, so counting rows gives products sold
YTD_product_sold = TOTALYTD( COUNT( Amazon_Data[Product Category] ), Calendar_Table[Date] )

YTD_reviews      = TOTALYTD( SUM( Amazon_Data[Number of  reviews] ), Calendar_Table[Date] )
```

## Dashboard Features

- KPI cards for YTD Sales, QTD Sales, YTD Products Sold and YTD Reviews
- Total Sales by Product Category (column chart)
- Top 5 Products by YTD Sales and by YTD Reviews (Top N filter on Product Description)
- YTD Sales by Month (line chart) and by Week (column chart)
- Year slicer that filters every visual
- Custom layout, navy and blue theme, and icons

## Assumptions

- The dataset has no quantity or sales column, so **sales = the sum of Price**, treating each row as one product listing.
- **Reviews are used as an indicator of customer interest.** They are a proxy, because a product listed for longer can collect more reviews.
- With no year selected, the YTD and QTD measures use the latest date in the data (2022).

## Key Insights (2022)

- YTD sales: **$2.18M**, QTD sales: **$811.09K**
- YTD products sold: **27.75K**, YTD reviews: **19.42M**
- Camera and Men Shoes are the two highest-selling product categories by total sales.

## Skills Demonstrated

Power BI, DAX (time intelligence: `TOTALYTD`, `TOTALQTD`), data modelling (date table and relationships), data visualisation, dashboard design.

## Files

```
├── Amazon_Sales_Analysis.pbix      # Power BI report
├── Amazon_Combined_Data.xlsx       # Source dataset
├── dashboard.png                   # Dashboard screenshot
└── README.md
```

## Author

**Raghav Sadhana**
- [LinkedIn](https://www.linkedin.com/in/raghav-sadhana-710a1a318)
- [GitHub](https://github.com/raghav-sadhana)
