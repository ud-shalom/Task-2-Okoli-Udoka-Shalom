****Project 2**: Exploratory Data Analysis (EDA) Report
📌 **Project Overview**
This project covers the discovery and diagnostic phase of the data analytics workflow.

The objective is to analyze transaction patterns, calculate baseline descriptive statistics, and organize data structures using Excel Pivot Tables to uncover critical business trends.

📈 **Detailed Descriptive Statistics & KPI Breakdown**
Total Transaction Volume: The dataset contains a total record count of 1,200 transactions across all monitored customer interactions.

Financial Revenue Metrics:

The business generated a cumulative Total Price sum of $1,264,761.96.

The Mean (Average Order Value) stands at $1,053.97 per transaction.

The Median order value sits at $823.615, while the most recurring order value (Mode) is $635.90.

Transaction values range from a Minimum Order Value of $11.39 up to a Maximum Order Value of $3,456.40, showing a widespread range (Range of $3,445.01).

The standard deviation is $819.86, showing high variance in customer spending.

Product Unit Pricing:

The cumulative sum of all individual unit prices is $427,695.30.

The average (Mean) Unit Price for products is $356.41.

The Median unit price is $364.21, and the Mode is $127.18.

Individual product prices range from a Minimum of $11.39 to a Maximum of $699.93.

Order Quantities:

A total of 3,535 individual items were purchased across all orders.

The average (Mean) quantity per line item is 2.95 units, with a Median of 3 units and a Mode of 1 unit.

The purchase volume per item line ranges from a Minimum of 1 unit to a Maximum of 5 units.

Shopping Cart Volumes:

A total sum of 6,582 items were processed through checkouts.

The average (Mean) volume per shopping cart session is 5.49 items, with a Median of 5 items and a Mode of 5 items.

Basket sizes scale from a Minimum of 1 item per cart to a Maximum of 10 items per cart.

🔍 **Deep-Dive Statistical Analysis (What the Skewness Means)**
Total Price Skewness (0.89 - Right/Positively Skewed): Because the skewness is positive and the Mean ($1,053.97) is notably higher than the Median ($823.615), the data distribution has a long tail to the right. This proves that while most customer orders are for smaller or mid-tier amounts, a small number of high-value enterprise bulk purchases are pulling the overall average upward.

Quantity Skewness (0.03 - Near-Perfect Symmetry): This value is almost exactly zero, meaning customer purchase quantities are perfectly balanced around the middle. Consumers uniformly buy across the 1-to-5 unit range without heavy extremes on either side.

Unit Price Skewness (-0.03 - Near-Perfect Symmetry): This minor negative value shows that individual product prices are evenly distributed across the catalog, with a very slight, negligible tilt toward higher-priced individual items.

Items Per Cart Skewness (0.00 - Perfect Normal Distribution): With an absolute zero skewness value, cart sizes reflect a textbook normal distribution curve. The Mean (5.49) and Mode (5) match up perfectly, proving that a typical customer checkout session reliably contains 5 items.

🗂️ **Pivot Table Arrangements & Structural Summary**
Excel Pivot Tables were structured to summarize data across the following business categories:

Product Sales Analysis: Identifies top-tier revenue streams, revealing that Laptops ($192,126.56) and Printers ($195,612.61) drive the highest sales volumes.

Fulfillment Status Tracking: Monitors operational pipelines for all 1,200 orders, showing 231 delivered and 235 shipped, while flagging 250 cancellations and 247 returns as major supply chain bottlenecks.

Monthly Revenue Trends: Maps business seasonality, highlighting May ($135,142.59), January ($124,313.23), and March ($123,840.93) as peak performance windows, while September marks the lowest revenue valley at $69,321.65.

Payment Method Breakdown: Focuses on customer preferences at checkout, with Online payments leading at 258 transactions and Cash following closely at 246, while Credit, Debit, and Gift cards split the remaining transactions evenly.

Coupon Code Performance: Evaluates marketing campaign impact on cart volumes, proving that untracked orders ("Unknown") average 5.56 items per cart, closely rivaled by "Freeship" campaigns at 5.53 items per cart.

Top 10 High-Value Customers: Isolates the highest-spending buyers, led by Customer ID C38840 ($3,729.25) down to C25276 ($3,313.90), collectively contributing a core block of $36,002.13 in sales.
