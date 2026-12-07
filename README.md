# Sales Performance & KPI Dashboard | Power BI

I built a Power BI report to track gross sales, discounts, profit, and sales performance against a 150M target. The report uses 700 records from a financial sample workbook covering 2013 and 2014.

## Sales Analysis report

- KPI cards show gross sales, discounts, and profit.
- A gauge compares gross sales with the 150M target defined by a DAX measure.
- Charts show monthly gross sales, gross sales versus COGS, units sold, and gross sales by product.
- Slicers let viewers filter the report by year, country, and customer segment.

## Results from the source workbook

| Metric | 2013 | 2014 |
| --- | ---: | ---: |
| Gross sales | 28.56M | 99.37M |
| Discounts | 2.15M | 7.06M |
| Profit | 3.88M | 13.02M |

Gross sales reached 99.37M in 2014, about 66% of the report's 150M target. Profit increased to 13.02M as discounts rose to 7.06M. The dataset covers different reporting periods for 2013 and 2014, so the totals reflect the available records for each year.

## Open the report

Download [financial-sales-analysis.pbix](financial-sales-analysis.pbix) and open it in Power BI Desktop. To refresh the report, download [Finance.xlsx](data/Finance.xlsx) and update the Excel source path in Power Query to point to your local copy.
