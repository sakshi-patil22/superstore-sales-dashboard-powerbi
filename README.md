# Superstore Sales Dashboard (Power BI)

An interactive 3-page Power BI dashboard that analyses four years of retail sales (2015–2018) to find what drives revenue, which regions and segments perform best, and where the business should focus.

## Dataset
- **Source:** Superstore Sales Dataset (Kaggle, by Rohit Sahoo)
- **Size:** 9,800 rows, 18 columns
- **Covers:** orders, customers, products, categories, regions, states, segments, sales

## Tools Used
- Power BI Desktop (Power Query, data modelling, DAX, visuals)

## What I Did

### 1. Data cleaning (Power Query)
- Profiled the full dataset and checked every column
- Found 11 rows with a missing Postal Code, all from Burlington, Vermont, and filled them with the correct code (05401) instead of deleting the rows
- Confirmed there were no duplicate rows (9,800 unique Row IDs)

### 2. Data model
- Created a Date table with DAX (Year, Month, Month Number, Quarter) and marked it as the date table
- Connected it to the sales table with a one-to-many relationship on Order Date
- Sorted Month by Month Number so charts show Jan to Dec in order

### 3. DAX measures
```
Total Sales         = SUM(train[Sales])
Total Orders        = DISTINCTCOUNT(train[Order ID])
Average Order Value = DIVIDE([Total Sales], [Total Orders])
Total Orders Text   = FORMAT([Total Orders], "#,0")
```
The Total Orders Text measure displays the full order count (4,922) on the Sales Overview card.

### 4. Dashboard pages
- **Page 1, Sales Overview:** KPI cards, monthly sales trend by year, sales by category, sales by region, Top 10 products, and a Year slicer that filters the whole page
- **Page 2, Customer Insights:** Top 10 customers, Top 10 states, sales by customer segment
- **Page 3, Insights:** written findings and recommendations

## Key Numbers
| Metric | Value |
|---|---|
| Total Sales | 2.26M |
| Total Orders | 4,922 |
| Average Order Value | 459.48 |

## Key Insights and Recommendations

1. **Sales peak in the second half of the year.** Sales are lowest in the first half and rise to their highest levels from September to December in each year from 2015 to 2018. *Recommendation:* build stock and start campaigns from August, so you're ready for the peak.
2. **West and East bring in about 61% of sales.** West (710K, 31.4%) and East (670K, 29.6%) lead, while South is weakest at 389K (17.2%). *Recommendation:* study what works in West and East, and test targeted offers in South.
3. **Technology is the top category.** Technology (about 0.83M) is ahead of Furniture (0.73M) and Office Supplies (0.71M). *Recommendation:* prioritise Technology in promotions and protect its stock levels.
4. **Consumers drive half of all sales.** Consumer brings in 1.15M (50.76%), Corporate 0.69M (30.44%) and Home Office 0.42M (18.79%). *Recommendation:* keep Consumer campaigns as the core, and build a Corporate bulk-order offer to grow Corporate sales.

## Files
- `Superstore_Sales_Dashboard.pbix`: the Power BI report
- `train.csv`: the dataset
- Screenshots of all three pages

## How to Open
Download the `.pbix` file and open it with the free Power BI Desktop (Windows).
