# Coffee Sales Dashboard

When should a coffee shop schedule extra staff, and which drinks should it stock for the rush? This Power BI report explores sales by hour, weekday, drink and payment method.

[Download the Power BI report](./Coffee_Sales.pbix) · [View the full-size dashboard](./dashboard_screenshot.jpg)

![Power BI dashboard showing coffee sales by product, time and payment method](./dashboard_screenshot.jpg)

## Findings

| Question | Result in this dataset |
| --- | --- |
| How much income was recorded? | 9.99K |
| Which day led sales? | Tuesday |
| Which hour led sales? | 9 AM |
| Which drinks were most popular? | Latte, Americano with Milk and Cappuccino |
| How did sales vary across the day? | Morning and night sales each exceeded afternoon sales. |
| How did customers pay? | All recorded payments were by card. |

## Staffing decision

Check hourly sales for each weekday before adding a shift. Tuesday and 9 AM lead their respective rankings, but those totals alone do not tell us whether Tuesday at 9 AM was the busiest slot.

## Explore the report

Open `Coffee_Sales.pbix` in Power BI Desktop to explore the visuals and inspect the DAX calculations for weekday classification and peak sales hour. The report uses Excel/CSV data. Refreshing it may require reconnecting the original source file.
