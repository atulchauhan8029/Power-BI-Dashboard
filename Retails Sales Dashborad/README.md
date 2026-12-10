# 🛒 Retail Sales Performance Dashboard | Power BI

> An interactive Power BI dashboard that tracks **sales, profit, margin, discounts and units sold** across countries, customer segments and products, built with DAX measures on a sales dataset of 700 transactions.

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-1E3A5F)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-16A34A)

---

## 📌 Project Overview

This project analyses retail sales performance in a single-page Power BI report. It gives a business user one place to see **how much was sold, how much profit was made, and where margin is won or lost**, and to drill into the data by **Country, Segment and Year**.

| Item | Detail |
|---|---|
| **Report page** | 1 page (1920 × 1080) |
| **Data table** | `financials`, 700 rows × 16 columns |
| **Period covered** | Sep 2013 – Dec 2014 (16 months of data) |
| **Dimensions** | 5 countries, 5 segments, 6 products, 4 discount bands |
| **Currency** | `[CURRENCY – not specified in the data; add yours, e.g. USD]` |
| **Data source** | `Financial Sample.xlsx` (table `financials`). `[VERIFY: confirm origin, e.g. Microsoft's Financial Sample workbook, and add link]` |

---

## 🎯 Business Problem

Management needs to know **which markets, customer segments and products drive revenue and, more importantly, profit**, and whether **discounting** is helping or hurting profitability. Raw transaction data cannot answer this quickly, so the dashboard consolidates the key metrics and lets users filter instantly.

## ✅ Project Objectives

- Monitor headline performance: sales, profit, profit margin, units sold, COGS and discounts
- Compare performance by **product, country and segment**
- Identify which products and countries contribute most to **profit**
- Track the **monthly sales trend**
- Let users filter the whole page by **Year, Country and Segment**

---

## 📊 Key Performance Indicators (KPIs)

The KPI card on the dashboard shows six metrics. Values below are calculated from the dataset inside the `.pbix` file.

| KPI | All data (Sep 2013 – Dec 2014) | Year 2014 only |
|---|---:|---:|
| 💰 **Total Sales** | **118.73M** | 92.31M |
| 📈 **Total Profit** | **16.89M** | 13.02M |
| 🎯 **Profit Margin** | **14.23%** | 14.10% |
| 📦 **Total Units Sold** | **1,125,806** | 861,132 |
| 🏭 **Total COGS** | 101.83M | 79.30M |
| 🏷️ **Total Discount** | 9.21M | 7.06M |

> ⚠️ `[VERIFY]` The Year slicer is saved with **2014** selected, so the dashboard likely opens on the 2014 column. Check these numbers against your screenshot before publishing. Note that 2013 contains only **4 months** (Sep–Dec), so 2013 vs 2014 is not a like-for-like comparison.

---

## 🧩 Dashboard Features

| Visual | Type | Fields used |
|---|---|---|
| KPI card | Multi-value card | Total Sales, Total Profit, Profit Margin, Units Sold, Total COGS, Total Discount |
| Sales by Product | Column chart | Product × Total Sales (green colour gradient) |
| Profit by Country | Donut chart | Country × Total Profit (shown as % of total) |
| Sales by Segment | Clustered bar chart | Segment × Total Sales (blue colour gradient) |
| Sales by Country | Bubble map | Country × Total Sales |
| Profit Contribution by Product | Treemap | Product × Total Profit |
| Monthly Sales Trend | Line + area chart | Date hierarchy (Month) × Total Sales |
| **Slicers** | Advanced slicers | **Year** (top right), **Country** and **Segment** (left navy panel) |

**Design choices:** navy header banner and side panel, light grey canvas (`#EEF2F7`), green/blue accent colours, rounded bordered visuals and a consistent bold-title style.

---

## 🖼️ Dashboard Screenshots

> 📷 Add your screenshots to the `images/` folder using these exact file names.

### Full dashboard
![Dashboard Overview](images/dashboard_overview.png)

### Filtered view: Enterprise segment (shows negative profit)
![Enterprise Segment View](images/dashboard_enterprise_segment.png)

### Data model view
![Data Model](images/data_model_view.png)

---

## 🛠️ Tools and Technologies Used

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Report design and interactivity |
| **Power Query (M)** | Loading the Excel table and setting data types |
| **DAX** | Measures and the calendar table |
| **Microsoft Excel** | Source data (`Financial Sample.xlsx`) |

---

## 🧹 Data Cleaning and Transformation

**Power Query steps found in the file:**

1. Connected to the Excel workbook and loaded the `financials` table
2. **Changed data types** for all 16 columns (numbers, whole numbers, text, date)

**Validation checks I ran on the loaded data** (reproducible in Power BI or Excel):

| Check | Result |
|---|---|
| Missing values in any column | None |
| Duplicate rows | None |
| `Gross Sales − Discounts = Sales` | Holds for all 700 rows |
| `Sales − COGS = Profit` | Holds for all 700 rows |

> Full M code: [`docs/power_query.md`](docs/power_query.md)

---

## 🗂️ Data Modelling

| Table | Type | Role |
|---|---|---|
| `financials` | Imported (Excel) | Fact table: one row per sales record |
| `DateTable` | Calculated table (DAX) | Calendar built from the min/max date in `financials`; adds `Year`, `Month`, `Month Name` |

Dimensions available for slicing: `Country`, `Segment`, `Product`, `Discount Band`, `Year`.

> ⚠️ `[VERIFY – IMPORTANT]` I could not detect a relationship between `DateTable[Date]` and `financials[Date]` in the file. The Year slicer and Monthly Sales Trend rely on `DateTable`. In Power BI Desktop open **Model view** and confirm a one-to-many relationship (`DateTable[Date]` → `financials[Date]`) exists. Then update this section and add the Model view screenshot.

---

## 🧮 Important DAX Measures

All measures are in the `financials` table and match the `.pbix` file exactly.

```DAX
Total Sales = SUM(financials[ Sales])

Total Profit = SUM(financials[Profit])

Profit Margin = DIVIDE([Total Profit], [Total Sales])

Total COGS = SUM(financials[COGS])

Total Discount = SUM(financials[Discounts])

Total Gross sales = SUM(financials[Gross Sales])

Total Unit Sold = SUM(financials[Units Sold])

Average Selling Price = DIVIDE([Total Sales], [Total Unit Sold])

Discount Rate % = DIVIDE([Total Discount], [Total Gross sales])
```

| Measure | Business meaning |
|---|---|
| **Total Sales** | Net sales after discounts (the source column is named ` Sales`, with a leading space) |
| **Total Profit** | Sales minus COGS |
| **Profit Margin** | Profit earned per unit of sales; `DIVIDE` avoids divide-by-zero errors |
| **Average Selling Price** | Net sales per unit sold |
| **Discount Rate %** | Share of gross sales given away as discounts |

**Calculated table and columns**

```DAX
DateTable = CALENDAR(MIN('Financials'[Date]), MAX('Financials'[Date]))
Year       = YEAR(DateTable[Date])
Month      = MONTH(DateTable[Date])
Month Name = FORMAT('DateTable'[Date], "MMMM")
```

> Note: `Average Selling Price`, `Discount Rate %`, `Total Gross sales` and `Total Unit Sold` exist in the model, but I did not find them on the dashboard page. The KPI card shows units sold using a direct sum of the `Units Sold` column. Full notes: [`docs/dax_measures.md`](docs/dax_measures.md).

---

## 💡 Key Business Insights

All figures are from the full dataset (Sep 2013 – Dec 2014) unless stated.

| # | Insight | Evidence |
|---|---|---|
| 1 | **Government is the profit engine** | 44.2% of sales but **67.4% of profit** (21.7% margin) |
| 2 | **Enterprise loses money** | 16.5% of sales (19.6M) but **−0.61M profit (−3.1% margin)**. All 58 loss-making records are Enterprise |
| 3 | **High discounts erode margin** | High discount band: 31.5% of sales but 20.1% of profit, **9.1% margin** vs 17.9% (Low) and 21.9% (None) |
| 4 | **Enterprise losses cluster in High discount deals** | Enterprise profit in High band: **−0.62M** |
| 5 | **Sales are evenly spread across countries** | Each of the 5 countries holds 17.7–21.1% of sales |
| 6 | **USA leads sales but has the lowest margin** | USA sales 25.03M (#1) but margin **11.97%** and highest discount rate (8.21%) |
| 7 | **France and Germany are the most profitable markets** | Margins of 15.5% and 15.7% |
| 8 | **Paseo is the top product** | 33.0M sales (27.8%) and 4.80M profit (28.4%) |
| 9 | **Strong year-end seasonality in 2014** | Oct (12.38M) and Dec (12.00M) = 26.4% of 2014 sales |
| 10 | **Small, very high-margin segments** | Channel Partners 73.1% margin and Midmarket 27.7%, but only 3.5% of sales combined |

## 📌 Business Recommendations

These are suggestions drawn from the numbers above. Test them with business context before acting.

1. **Review Enterprise pricing and discount approvals.** The segment is loss-making, mainly in high-discount deals.
2. **Set discount guardrails** for deals in the High discount band, where margin is about half of the Low band.
3. **Protect and grow Government**, which delivers two-thirds of profit.
4. **Investigate the USA's low margin** (discounting and product mix) before scaling spend there.
5. **Plan inventory and promotions around Q4**, where sales peak.
6. **Explore growth in Channel Partners and Midmarket**, which are highly profitable but small. Check whether the volume is scalable.

> Full analysis with charts: [`docs/Project_Insights_Report.pdf`](docs/Project_Insights_Report.pdf)

---

## 📁 Project Folder Structure

```
retail-sales-performance-dashboard/
│
├── README.md
├── dashboard/
│   └── Retail_Sales_Performance_Dashboard.pbix
├── data/
│   └── Financial_Sample.xlsx
├── images/
│   ├── dashboard_overview.png
│   ├── dashboard_enterprise_segment.png
│   └── data_model_view.png
└── docs/
    ├── dax_measures.md
    ├── power_query.md
    └── Project_Insights_Report.pdf
```

---

## 🎓 Skills Demonstrated

| Area | Skills |
|---|---|
| **Power BI** | Dashboard layout, advanced slicers, KPI cards, donut/column/bar/line/map/treemap visuals, conditional colour gradients |
| **DAX** | Aggregation measures, `DIVIDE`, calculated tables (`CALENDAR`), calculated columns |
| **Power Query** | Excel import, data type transformation |
| **Data Analysis** | Profitability analysis, discount impact, segment and market comparison, seasonality |
| **Business Thinking** | Turning metrics into recommendations |
| **Data Validation** | Reconciling gross sales, discounts, sales, COGS and profit |

---

## 🚀 How to Use or Explore the Project

1. **Download** `dashboard/Retail_Sales_Performance_Dashboard.pbix`
2. Open it in **Power BI Desktop** (free, Windows)
3. If prompted about the data source path, choose **Transform data → Data source settings → Change Source** and point to `data/Financial_Sample.xlsx`
4. Use the **Year**, **Country** and **Segment** slicers to explore
5. Click any chart element to cross-filter the other visuals

---

## ✅ Project Conclusion

The dashboard shows a business with **14.2% overall profit margin on 118.7M in sales**, driven mainly by the **Government segment**, with a clear problem in **Enterprise**, which sells 19.6M but loses money, and a clear link between **heavy discounting and weaker margins**. These findings show where to act first: discount discipline, Enterprise pricing and Q4 planning.

---

## 👤 Author

**Atul Chauhan**
🔗 LinkedIn: `[ADD LINK]` · 📧 Email: `[ADD EMAIL]` · 💻 GitHub: `[ADD LINK]`
