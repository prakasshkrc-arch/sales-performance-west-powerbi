# 📊 Retail Sales & Profit Analytics: West Region (Power BI)

An interactive Power BI dashboard that analyzes four years (2011–2014) of West region retail sales, showing what drives profit, where risk is concentrated, and how performance changes by year and quarter.

## 📌 Business Problem
Management needs a clear view of sales and profit trends across states, cities, categories and quarters, so they can protect high-margin products, reduce dependence on a few markets, and plan stock and promotions.

## 🖼️ Dashboard Preview
![West Region Dashboard](screenshots/West-Sales-Dashboard.png)

▶️ [Watch the demo video](Demo/West-Sales-Demo.mp4)

## 📈 Key Numbers
| Total Sales | Total Profit | Profit Margin | YoY Growth | Order Lines | Avg Order Value |
|---|---|---|---|---|---|
| 1.28M | 272.28K | 21.2% | 37.8% | 5,727 | 224 |

Also tracked: Total Quantity (22K) and Average Delivery Days (3.92).

## 💡 Key Insights
- 🖨️ **Copiers** earn a 49% margin vs 21.2% overall, making them the profit engine
- 📍 **California** drives 62.5% of profit, which is a concentration risk
- 📉 Sales fell 8.5% in 2012, then grew 34% and 37.8% in the following years
- 📆 **Q3 + Q4** deliver 62% of profit, so plan stock and promotions around them
- 🪑 **Tables** earn only a 12.2% margin, so pricing and discounts need review

## 🛠️ Tools & Techniques
- Power BI: DAX measures (YoY growth, profit margin, average order value), data modeling
- Slicers: State, City, Year, Category
- KPI cards, area chart, bar charts, pie chart, and a key-insights text panel
- Data cleaning and preparation

## 📁 Files
- `West_Sales_Performance_Dashboard.pbix`: full interactive report (open in Power BI Desktop)
- `screenshots/`: dashboard image
- `Demo/`: short walkthrough video

*Note: the dataset is not included in this repository. The .pbix file contains the data used in the report.*

## 📬 Contact
Prakash Choudhary | [LinkedIn](https://www.linkedin.com/in/dataanalystprakash) | prakassh.krc@gmail.com

*Source: sample retail dataset (West region, 2011–2014).*
