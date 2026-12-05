# 📊 Power BI Dashboard Portfolio

Two interactive Power BI dashboards that turn raw business data into clear, decision-ready insights: one on **financial performance and discount strategy**, the other on **retail sales, product profitability and shipping efficiency**.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20Columns-0078D4)
![Focus](https://img.shields.io/badge/Focus-Business%20Intelligence-2ea44f)

---

## 📁 Projects at a Glance

| # | Project | Business Question | Data Scope | File |
|---|---------|-------------------|-----------|------|
| 1 | [Financial Dashboard](#1--financial-dashboard) | Which segments, products and countries drive profit, and what do discounts cost us? | 647 transactions · 5 countries · 6 products · Sep 2013 – Dec 2014 | [`Financial_Dashboard.pbix`](Financial_Dashboard/Financial_Dashboard.pbix) |
| 2 | [Superstore Dashboard](#2--superstore-dashboard) | Where does a US retailer make or lose money, and how fast does it ship? | 9,994 order lines · 5,009 orders · 2017 – 2020 | [`Superstore_Dashboard.pbix`](Superstore_Dashboard/Superstore_Dashboard.pbix) |

---

## 1. 💰 Financial Dashboard

![Financial Dashboard](Financial_Dashboard/screenshots/dashboard.png)

### Objective
Give management a one-page view of financial performance, showing which customer segments, products and countries generate profit, and how discounting affects margins.

### Headline Numbers

| Metric | Value |
|--------|-------|
| Gross Sales | $119.99M |
| Net Sales (after discounts) | $110.78M |
| Total Discounts | $9.21M |
| Total Profit | $15.16M |
| Profit Margin | 13.7% |
| Units Sold | 1.04M |

### Dashboard Components
- **KPI cards**: Sales, Profit, Units Sold and Discounts (Amount)
- **Sales by Product & Segment**: clustered column chart comparing revenue contribution
- **Sales vs. Profit Trend**: combo chart (columns + line) over time
- **Units Sold by Product**: bar chart of volume leaders
- **Profit & Discount**: scatter plot of discount percentage against profit, by product and segment
- **Profit by Country**: map showing geographic profitability
- **Slicers**: Product, Country, Segment and Date

### 🔍 Key Insights

1. **Government drives the business.** It generated **$10.27M in profit, about 68% of the company total**, at a 21.2% margin.
2. **Enterprise is the only loss-making segment.** It lost **$0.68M (−3.7% margin)** on $18.1M of sales. All **58 loss-making transactions** in the dataset belong to Enterprise, across every product.
3. **Discounts erode profit.** Margin falls from **17.9% (low discount band) to 14.4% (medium) to 9.1% (high)**. Discount % and profit show a negative correlation (−0.22).
4. **Paseo is the flagship product.** It earns **$31.1M in sales (28% of total)** and **$4.29M in profit**, the highest of any product. Amarilla has the best margin (15.4%), while Carretera and Velo trail at roughly 12.4–12.5%.
5. **Sales and profit are not the same ranking by country.** The United States has the highest sales ($24.6M) but the second-lowest margin (11.9%). France earns the most profit ($3.22M) on lower sales. Mexico is the weakest in profit ($2.77M).
6. **Channel Partners are a hidden gem.** Their margin is **72.9%**, but sales are only $1.6M, which suggests room to grow this channel.
7. **Peak performance came in Q4 2014.** October 2014 was the strongest month with **$12.4M in sales and $1.78M in profit**. *(2013 covers only Sep–Dec, so year-over-year growth is not directly comparable.)*

### 💡 Recommendations
- Review Enterprise pricing and discount rules, since this segment is losing money on every product.
- Cap discounts in the high band, or require approval, to protect margin.
- Explore scaling Channel Partners and Midmarket (26.9% margin) given their strong profitability.

---

## 2. 🛒 Superstore Dashboard

![Superstore Dashboard](Superstore_Dashboard/screenshots/dashboard.png)

### Objective
Analyze a US retailer's sales, profitability and delivery performance to uncover which products, regions and shipping modes create or destroy value.

### Headline Numbers

| Metric | Value |
|--------|-------|
| Total Sales | $2.30M |
| Total Profit | $286.4K |
| Profit Margin | 12.5% |
| Quantity Sold | 37,873 units |
| Transactions (unique orders) | 5,009 |
| Average Revenue per Order | ≈ $459 |

### Dashboard Components
- **KPI cards**: Total Sales, Total Profit, Total Quantity, Total Transactions, Revenue per Transaction
- **Sales & Profit by Segment**: donut charts
- **Profit by Category & Sub-Category**: clustered bar chart
- **Monthly Sales & Profit**: combo chart for trend and seasonality
- **Top 5 / Bottom 5 Selling Products**: ranked tables
- **Profit Map**: filled map by state
- **Shipping Analysis**: Sales & Profit by Ship Mode, Average SLA by Ship Mode, Orders by Ship Mode and Segment, and a scatter plot of Order Quantity vs. SLA
- **Drillthrough page + Back button**: drill into discount details and return easily
- **Slicers**: Category, Segment, Product Name and Order Date

### 🧮 DAX & Modeling
- `SLA` (calculated column): `DATEDIFF(Order_Date, Ship_Date, DAY)`, the number of days from order to shipment
- `Avg SLA` and `Revenue Per Transaction` (measures)
- Drillthrough configured on `Discount`

### 🔍 Key Insights

1. **Healthy growth.** Sales rose from **$484K in 2017 to $733K in 2020 (+51%)** and profit nearly doubled from **$49.5K to $93.4K**.
2. **Furniture is a margin problem.** Furniture generates $742K in sales but only **$18.5K in profit (2.5% margin)**, versus **17.4% for Technology** and **17.0% for Office Supplies**.
3. **Three sub-categories lose money.** **Tables (−$17.7K)**, **Bookcases (−$3.5K)** and **Supplies (−$1.2K)** are unprofitable. Copiers (+$55.6K), Phones (+$44.5K) and Accessories (+$41.9K) lead in profit.
4. **Heavy discounts are the main profit leak.** Orders with no discount earned **$321K in profit**. Orders discounted above 20% lost **about $135K** (−$35.8K for 20–40% and −$99.6K for over 40%).
5. **Regional gaps are large.** The West leads with a **14.9% margin**, while the Central region manages only **7.9%**. Texas (−$25.7K), Ohio (−$17.0K) and Pennsylvania (−$15.6K) are the biggest loss-making states, while California (+$76.4K) and New York (+$74.0K) lead.
6. **Segments:** Consumer is the largest (51% of sales, 11.5% margin), while Home Office has the best margin (14.0%).
7. **Shipping:** Standard Class carries **59% of sales** with an average SLA of 5.0 days. First Class averages 2.2 days, Second Class 3.2 days and Same Day under 0.1 days. Profit margins are similar across modes (12–14%), so faster shipping does not cost margin.
8. **Order size does not affect delivery time.** The correlation between quantity and SLA is about **0.02**, so larger orders are not shipped more slowly.
9. **Seasonality is strong.** November ($352K), December ($325K) and September ($308K) are the peak months, while January and February are the slowest.
10. **Top vs. bottom products.** The Canon imageCLASS 2200 Advanced Copier is the best seller ($61.6K sales, $25.2K profit). The Cisco TelePresence System EX90 sells well ($22.6K) but runs at a loss.

### 💡 Recommendations
- Limit discounts above 20%, which consistently destroy profit.
- Reprice or renegotiate supplier costs for Tables and Bookcases.
- Investigate the Central region and the loss-making states (Texas, Ohio, Pennsylvania).
- Stock up and plan staffing ahead of the September–December peak.

---

## 🛠️ How to Open the Dashboards

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Click **Code → Download ZIP** on this repository page, or clone it with Git.
3. Open any `.pbix` file in Power BI Desktop.

> Each dashboard has one report page. Use the slicers to filter, click chart elements to cross-filter, and use drillthrough on the Superstore dashboard.

## 📚 Data Sources
- **Financial Dashboard:** based on Microsoft's publicly available *Financial Sample* dataset.
- **Superstore Dashboard:** based on the widely used *Superstore* retail sample dataset.

Both datasets are public sample data, used here for learning and portfolio purposes only.

## 🧰 Skills Demonstrated
Data modeling · DAX measures and calculated columns · KPI design · Dashboard layout and storytelling · Drillthrough and navigation · Time-series, geographic and correlation analysis · Business insight and recommendation writing

---
⭐ If you find this portfolio useful, feel free to star the repository!
