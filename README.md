# Ecommerce Sales and Analysis Dashboard

An interactive Microsoft Excel dashboard built to analyze multi-year e-commerce order, sales, profit, and regional fulfillment performance (2011–2014) across **9,994 orders** and **37,873 units**.

## Dashboard Preview
![Ecommerce Sales and Analysis Dashboard](dashboard_screenshot.png)

## Key Metrics Tracked
- **Total Sales:** $2,297,200.86 (`+20.62%` YoY in 2014 vs. 2013)
- **Total Profit:** $286,397.02 (`+14.41%` YoY)
- **Total Quantity:** 37,873 units (`+27.45%` YoY)
- **Total Orders:** 9,994 (`+28.64%` YoY)
- **Overall Profit Margin:** 12.47%

## Dashboard Features & Visualizations
- **Executive KPI Cards:** Sales, Profit, Quantity, Order Count, and Profit Margin cards with embedded trend line charts and Year-over-Year (`▲` / `▼`) growth indicators.
- **Sales & Profit Analysis (`Combo Chart`):** Monthly breakdown of sales and profit trends (Jan–Dec).
- **Category-wise Profit (`Waterfall Chart`):** Profit contribution across *Technology*, *Office Supplies*, and *Furniture*.
- **Category-wise Sales Share (`Doughnut Chart`):** Revenue split across *Technology* (36.40%), *Furniture* (32.30%), and *Office Supplies* (31.30%).
- **Top 5 Sub-Categories by Sales (`Bar Chart`):** Ranks top-performing product lines (*Phones*, *Chairs*, *Storage*, *Tables*, *Binders*).
- **State-wise Sales (`Map Chart`):** Geographic sales distribution across US states.
- **Interactive Slicers:** Dynamic filtering on the main `Dashboard` sheet for slice-and-dice exploration.

## Workbook Structure
| Sheet | Purpose |
| :--- | :--- |
| `Dashboard` | Main executive view combining KPI cards, charts, and slicers |
| `Data` | Raw transactional dataset (Order ID, Order/Ship Dates, Ship Mode, Customer, Geography, Category, Sales, Quantity, Discount, Profit) |
| `KPI` & `KPI YOY` | Pivot-driven monthly and annual KPI calculations using `GETPIVOTDATA` |
| `Combo Chart`, `Waterfall Chart`, `Doughnut Chart`, `Map Chart`, `Bar Chart` | Dedicated PivotTable and chart staging sheets |

## Excel Techniques Used
- **PivotTables & `GETPIVOTDATA`** for dynamic, error-resistant KPI aggregation
- **Date Extraction (`YEAR`)** for multi-year trend grouping
- **Custom Number Formatting** (`[GREEN]▲0.00%;[RED]▼0.00%`, `$ 0.00,"K"`) for visual KPI indicators
- **Slicers & Sparkline-style Line Charts** for interactive filtering and trend visibility

## How to Use
1. Download the `.xlsx` workbook from this repository.
2. Open it in **Microsoft Excel 2010 or later** (required for interactive slicers).
3. Use the **Filters** panel on the `Dashboard` tab to slice metrics by your selected dimensions.
