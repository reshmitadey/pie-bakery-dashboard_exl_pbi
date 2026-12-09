# Pie Bakery Dashboard

*Excel data cleaning and Power BI dashboard analysing pie sales by order type, flavor and time.*

## Business problem
A bakery wanted to understand how pie revenue
varies by order channel (in-store vs. pre-order), pie type (whole vs. slice),
flavor and season.

## Tools
Excel (data cleaning) | Power BI | DAX

## Data
2,431 records covering 7,323 orders.

## Approach
1. **Data cleaning (Excel):** - Removed duplicate records so each order is counted once.
   - Fixed data types (dates as dates, revenue as currency, quantities as numbers) so calculations and time-based charts work correctly.
   - Standardised flavor names (consistent spelling and capitalization) so each flavor appears as a single category in charts.
   - Handled blank values by filling or removing them, depending on the column.
   - Split combined columns into separate fields (for example, separating date and time or splitting a combined text field) to make the data easier to filter and analyse.
2. **Modelling (Power BI):** Loaded the cleaned table into Power BI.
   - Created a dedicated measure table to hold all DAX measures in one place, which keeps the field list organised and makes the measures easy to find and maintain.
3. **Measures (DAX):** total revenue, total orders, average revenue,
   yearly revenue, in-store vs. pre-order share, whole vs. slice share,
   organic vs. non-organic revenue, cumulative revenue, and year-over-year difference.
4. **Dashboard:** two pages, Overview and Comparison, with navigation buttons
   and a year slicer.

## Key findings
- Total revenue was $85.14K across 7,323 orders, an average of $35.02 per record.
- Revenue grew from $39.22K in 2020 to $45.92K in 2021.
- Whole pies make up 89.7% of orders and slices 10.3%.
- Orders are split almost evenly between pre-order (51.1%) and in-store (48.9%).
- Organic products generate 76.95% of revenue ($65.52K).
- Apple is the top flavor ($22K), followed by Strawberry Rhubarb ($19K) and Pumpkin ($15K).
- Revenue peaks in spring (April) and autumn (November), with Q2 the strongest
  quarter in both years.

## Recommendations
1. **Upsell slice customers to whole pies.** Slice orders are about 48% of all orders (3,504 of 7,323) but only 10.3% of revenue. A slice order brings in about $2.50 on average, against about $20 for a whole pie. Bundles, "add a whole pie" offers or combo deals could lift revenue per order.
2. **Stock up and promote ahead of the spring and autumn peaks.** April is the strongest month ($13.8K), followed by March ($10.2K) and November ($9.5K). Q2 is the strongest quarter in both 2020 (14.6%) and 2021 (16.8%). Plan inventory and staffing for these periods.
3. **Run promotions in the slow months.** Revenue is lowest in late summer and early winter, with September at $4.3K and Q3 the weakest quarter in 2020 (8.4%). Seasonal flavors or discounts could smooth demand.
4. **Focus on the top flavors and review the weakest.** Apple ($22K), Strawberry Rhubarb ($19K) and Pumpkin ($15K) generate most of the revenue. Keep these always in stock, and review whether low performers (Blueberry $6K, Other $3K) justify their place on the menu.
5. **Keep growing organic products.** Organic items already bring in 76.95% of revenue ($65.52K), so expanding this range builds on a proven strength.
6. **Encourage in-store sales without hurting pre-orders.** Pre-orders (51.1% of revenue) and in-store (48.9%) are almost equal, so both channels matter. Pre-orders also make demand easier to forecast, so promoting them can help with planning.

## Dashboard preview
### Overview
![Overview](images/overview_page.png)

### Comparison
![Comparison](images/comparison_page.png)

## Key DAX measures
| Measure | Purpose |
|---|---|
| Total Revenue | Sum of revenue |
| Total Orders | Count of orders |
| Average Revenue | Revenue per record |
| Revenue 2020 / Revenue 2021 | Revenue for each year |
| Yearly 2 diff | Change between years |
| In Store % / Pre Order % | Share of orders by channel |
| Whole Pie % / Sliced Pie % | Share of orders by pie type |
| Yes Organic % / No Organic % | Share of revenue by organic status |
| Cumulative revenue | Running total for the daily view |
| First Trans_date / Last transaction date | Date range of the data |
| Today | Current date shown on the dashboard |

## Files
- `images/`: dashboard screenshots
