# Dream 2000 Sales and Operations Dashboard

A five-page Power BI dashboard for Dream 2000, a consumer electronics and appliances retailer (practice dataset). It answers one question: where is the business growing, what is it costing, and which movements actually matter?

## Pages
- Sales: realized sales, orders, average order value, growth, category, brand and product mix
- Profit and Products: profit, margin, units, average unit price, price bands
- Customers: active and first-time buyers, monthly first-time vs returning mix, acquisition channels, loyalty tiers
- Orders and Delivery: order volume, delivery days, failed and late delivery, governorates, couriers
- Returns: returned and refunded value, return rate, categories, brands, reasons, refund status

Every card and chart is a live DAX measure (Power BI HTML Content visuals for the KPI cards, insight cards and custom charts, native visuals for the monthly charts).

## What the data says (and what it does not)
- Sales grew 22.1% to 221.4M, but active customers grew only 6.0% and units 6.0%. Average unit price rose 14.4%, so growth comes from price and mix more than volume.
- November is the biggest month (27.3M, 48% above the average month). It is not what drives the growth: without November growth is higher (24.2%), and November itself is only 9% above last November.
- November margin drops to 10% against 15 to 17% in other months. Discounts explain it: about 14% of gross sales in November and December against about 3% in the other months. Orders double but the business gives up margin to get them.
- Returned value is up 25.4%, but the return rate is flat (2.36% vs 2.34%). Returns grew with sales. This is not a quality problem.
- Average delivery days looks worse in red (3.67 vs 3.66) but is flat. The failed delivery rate is the real change (6.01% vs 5.25%).
- Total profit grew faster than sales (27.5% vs 22.1%) and margin is up 0.7 points.

## Modeling and measure decisions
- First-time buyers are customers whose first order ever falls in the selected year. The data starts at the beginning of last year, so every customer from last year looks "new". I removed the first-time vs last year comparison because it would mislead.
- Monthly returning buyers = active buyers in the month minus first-time buyers in that month. The built-in repeat measure under a month filter counts only repeat buyers inside that month, which gives a different number.
- Returns are tied to the original order month, not the return date, so the return rate compares returns with the sales they came from.
- The monthly charts compare the current year with last year, so each native chart needs a visual-level year filter. Without it the bars add both years together.
- Average order value uses net sales, while profit margin uses gross sales. Both are labeled on the cards.
- "Delivered after 5 days" uses a 5-day threshold that I proposed. It is not a contractual SLA, and the page footer says so.
- Cards show "current year vs last year" with the right direction for each: lower is better for returns, failures and delivery days.

## Limitations
- Selecting a month on a native chart filters the whole page. The custom cards compare against last year, so those comparisons go blank for a single month. This version is built for a full-year view.
- The dataset is synthetic. The patterns are a practice for analysis, not a real business.

## Tools
Power BI, DAX, HTML and CSS in HTML Content visuals, Power Query.

![Sales](images/01-sales.jpg)
![Profit and Products](images/02-profit.jpg)
![Customers](images/03-customers.jpg)
![Orders and Delivery](images/04-orders.jpg)
![Returns](images/05-returns.jpg)
