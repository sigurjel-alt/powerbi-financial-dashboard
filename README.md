# 💰 Financial Performance Dashboard (Power BI)

An interactive Power BI dashboard that gives management a one-page view of **financial performance**, showing which customer segments, products and countries drive profit, and how discounting affects margins.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4)
![Focus](https://img.shields.io/badge/Focus-Financial%20Analysis-2ea44f)

![Financial Dashboard](screenshots/dashboard.png)

---

## 🎯 Objective
Help stakeholders quickly answer:
- Which **segments, products and countries** generate the most profit?
- How do **discounts** affect profitability?
- When did sales and profit **peak**?

## 📦 Dataset
- **Source:** based on Microsoft's publicly available *Financial Sample* dataset
- **Size:** 647 transactions
- **Period:** September 2013 – December 2014
- **Coverage:** 5 countries (United States, Canada, France, Germany, Mexico), 6 products (Paseo, VTT, Amarilla, Velo, Montana, Carretera) and 5 segments (Government, Small Business, Enterprise, Midmarket, Channel Partners)

## 📊 Headline Numbers

| Metric | Value |
|--------|-------|
| Gross Sales | $119.99M |
| Net Sales (after discounts) | $110.78M |
| Total Discounts | $9.21M |
| Total Profit | $15.16M |
| Profit Margin | 13.7% |
| Units Sold | 1.04M |

## 🧩 Dashboard Components
- **KPI cards:** Sales, Profit, Units Sold and Discounts (Amount)
- **Sales by Product & Segment:** clustered column chart comparing revenue contribution
- **Sales vs. Profit Trend:** combo chart (columns + line) over time
- **Units Sold by Product:** bar chart of volume leaders
- **Profit & Discount:** scatter plot of discount percentage against profit, by product and segment
- **Profit by Country:** map showing geographic profitability
- **Slicers:** Product, Country, Segment and Date

## 🔍 Key Insights

1. **Government drives the business.** It generated **$10.27M in profit, about 68% of the company total**, at a 21.2% margin.
2. **Enterprise is the only loss-making segment.** It lost **$0.68M (−3.7% margin)** on $18.1M of sales. All **58 loss-making transactions** in the dataset belong to Enterprise, across every product.
3. **Discounts erode profit.** Margin falls from **17.9% (low discount band) to 14.4% (medium) to 9.1% (high)**. Discount % and profit show a negative correlation (−0.22).
4. **Paseo is the flagship product.** It earns **$31.1M in sales (28% of total)** and **$4.29M in profit**, the highest of any product. Amarilla has the best margin (15.4%), while Carretera and Velo trail at roughly 12.4–12.5%.
5. **Sales and profit rank countries differently.** The United States has the highest sales ($24.6M) but the second-lowest margin (11.9%). France earns the most profit ($3.22M) on lower sales. Mexico is the weakest in profit ($2.77M).
6. **Channel Partners are a hidden gem.** Their margin is **72.9%**, but sales are only $1.6M, which suggests room to grow this channel.
7. **Peak performance came in Q4 2014.** October 2014 was the strongest month with **$12.4M in sales and $1.78M in profit**. *(2013 covers only September–December, so year-over-year growth is not directly comparable.)*

## 💡 Recommendations
- Review Enterprise pricing and discount rules, since this segment loses money on every product.
- Cap discounts in the high band, or require approval, to protect margin.
- Explore scaling Channel Partners and Midmarket (26.9% margin) given their strong profitability.

## 🛠️ How to Open the Dashboard
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Click **Code → Download ZIP** on this repository page, or clone it with Git.
3. Open [`Financial_Dashboard.pbix`](Financial_Dashboard.pbix) in Power BI Desktop.

Use the slicers to filter, and click chart elements to cross-filter the other visuals.

## 🧰 Skills Demonstrated
Data modeling · KPI design · Dashboard layout and storytelling · Time-series, geographic and correlation analysis · Business insight and recommendation writing

> The dataset is public sample data, used here for learning and portfolio purposes only.
