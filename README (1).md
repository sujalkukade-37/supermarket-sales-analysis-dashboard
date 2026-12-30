# Supermarket Sales Analysis Dashboard

A four-page interactive Power BI dashboard analysing supermarket sales across product categories and outlets.

**Author:** Sujal Kukade
**Project brief:** Sapphire IQ, Data Analytics Internship

## Business problem
The sales data was available only in raw form, making it hard to find the best-performing products, compare outlets and understand sales patterns.

## Dataset
8,523 records with item details (type, fat content, visibility, weight), outlet details (identifier, type, size, location, establishment year), sales and rating.

## Tools
Power BI Desktop, DAX, Excel, Python (data cleaning)

## Data preparation
- Standardised fat content: `LF` and `low fat` to `Low Fat`, `reg` to `Regular`.
- Kept blank item weights (not needed for this analysis) and zero visibility values (noted as a limitation).

## Dashboard pages
| Page | Contents |
|---|---|
| Sales Overview | Key metrics, sales by fat content, category, outlet type and location |
| Category Analysis | Top 4 vs other categories, highest and lowest category, average sales |
| Outlet Performance | Fat content by outlet, category mix, visibility vs sales |
| Statistical Analysis | Median, range, variation, unusually high records, average comparisons |

Slicers for outlet type, location and item type filter the data.

## Key insights
- Total sales are 1.20M, averaging 140.99 per record.
- The top four categories contribute 50.6% of sales.
- Fruits and Vegetables is the highest category (about 178K); Seafood is the lowest (about 9K).
- Supermarket Type1 contributes about 66% of sales.
- Low Fat products contribute 64.6% of sales.
- Visibility has almost no linear relationship with sales (correlation -0.001).
- The IQR rule finds no outliers; 14 records are more than 2 standard deviations above the mean.

## Recommendations
- Keep the top categories well stocked.
- Do not expect extra visibility alone to raise sales.
- Verify records with zero visibility.

## How to use
1. Open `Supermarket_Sales_Dashboard.pbix` in Power BI Desktop.
2. Move between pages using the sidebar (Ctrl+click) or the page tabs.
3. Use the slicers to filter.
