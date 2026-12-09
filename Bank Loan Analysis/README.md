# 🏦 Bank Loan Analytics Dashboard | Power BI

> An interactive two-page Power BI dashboard that monitors a bank's loan portfolio: application volumes, funded vs. received amounts, interest rates, DTI, and **Good vs. Bad loan performance**.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F5A524?style=flat)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

<p align="center">
  <img src="images/dashboard-summary.png" alt="Bank Loan Analytics Dashboard - Summary page" width="90%">
</p>

---

## 📌 Project Overview

This project analyses **38,576 loan applications** to give lending managers a single view of portfolio size, repayment performance and borrower profile.

| | |
|---|---|
| **Dashboard pages** | 2 – *Summary* and *Overview* |
| **Dataset** | `Financial_loan_data.xlsx` – 38,576 rows × 23 columns |
| **Core question** | How healthy is the loan book, and where do loan applications come from? |
| **Tools** | Power BI Desktop, Power Query, DAX, Excel |

> **Data source:** `[ADD: where the dataset came from – e.g. Kaggle link / course dataset / company-provided]`

---

## 🎯 Business Problem

To monitor and assess the bank's lending activities and performance, a comprehensive **Bank Loan Report** was required. It should provide insights into key loan metrics and how they change over time, helping the bank make data-driven decisions, track the health of its loan portfolio and identify trends that can inform lending strategy. *(Based on the project's Problem Statement document.)*

## ✅ Project Objectives

- Track core lending KPIs: applications, funded amount, amount received, average interest rate and average DTI.
- Separate the portfolio into **Good Loans** and **Bad Loans** and compare their funded vs. repaid amounts.
- Compare loan status (Fully Paid / Current / Charged Off) on interest rate and DTI.
- Show application trends by month, state, term, home ownership and loan purpose.
- Let users filter the whole report by **Grade** and **Purpose**.

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Value | Definition |
|---|---|---|
| 📄 **Total Loan Applications** | **38,576** | Count of loan IDs |
| 💰 **Total Funded Amount** | **435.8M** | Sum of `LOAN_AMOUNT` |
| 💵 **Total Amount Received** | **473.1M** | Sum of `TOTAL_PAYMENT` |
| 📈 **Average Interest Rate** | **12%** | Average of `INT_RATE` (12.05% before card rounding) |
| ⚖️ **Average DTI Ratio** | **13.3%** | Average of `DTI` |
| ✅ **Good Loan %** | **86.18%** (33,243 loans) | Fully Paid + Current ÷ all loans |
| ❌ **Bad Loan %** | **13.82%** (5,333 loans) | Charged Off ÷ all loans |

> `[VERIFY: currency – the dashboard shows 435.8M / 473.1M without a currency symbol. Add USD/INR/etc. here once confirmed.]`

---

## ✨ Dashboard Features

| Page | Visual | What it shows |
|---|---|---|
| **Summary** | 5 KPI cards | Applications, funded, received, avg. interest rate, avg. DTI |
| | 2 donut charts + 6 KPI cards | Good vs. Bad loan share, with applications / funded / received for each |
| | Clustered column ×4 | By loan status: Funded vs. Received, Applications, Avg. Interest Rate, Avg. DTI |
| **Overview** | Line chart | Monthly loan applications (by issue date) |
| | Map | Loan applications by state |
| | Donut chart | Applications by term (36 vs. 60 months) |
| | Bar chart | Applications by home ownership |
| | Treemap | Applications by loan purpose |

**Interactivity**

- 🔘 **Grade slicer** (A–G) across the top of both pages
- 🔘 **Purpose slicer** (14 loan purposes) down the left side of both pages
- 🔄 **Reset Filter** button (clears all slicers)
- 🧭 **Page navigator** to switch between *Summary* and *Overview*
- 🎨 Custom dark theme: background `#0B0D12`, visual background `#11151C`, borders `#232A35`, gold accent `#F5A524`, KPI values `#F0E199`

---

## 🖼️ Dashboard Screenshots

### Summary Page
![Summary Page](images/dashboard-summary.png)

### Overview Page
![Overview Page](images/dashboard-overview.png)

---

## 🛠️ Tools and Technologies Used

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Report design, data model, visuals |
| **Power Query (M)** | Data import, type conversion, Good/Bad classification |
| **DAX** | KPI and Good/Bad loan measures |
| **Microsoft Excel** | Source data (`Financial_loan_data.xlsx`) |

---

## 🧹 Data Cleaning and Transformation

Steps found in the Power Query script of `Bank_Loan_Analysis.pbix`:

| # | Step | Detail |
|---|---|---|
| 1 | Load Excel sheet | Sheet `financial_loan` of `Financial_loan_data.xlsx` |
| 2 | Promote headers | First row used as column names |
| 3 | Change data types | Dates → `date`; `ID`, `MEMBER_ID`, `ANNUAL_INCOME`, `LOAN_AMOUNT`, `TOTAL_ACC`, `TOTAL_PAYMENT` → whole number; `DTI`, `INSTALLMENT`, `INT_RATE` → decimal; remaining fields → text |
| 4 | Add conditional column `Good_vs_Bad_Loan` | `Fully Paid` → **Good**, `Current` → **Good**, everything else (`Charged Off`) → **Bad** |
| 5 | Capitalise each word in `PURPOSE` | `Text.Proper` for consistent labels |

> 📝 **Business assumption:** loans with status *Current* are classified as **Good**. Please state your reasoning here: `[ADD: why Current = Good]`.
>
> `[VERIFY: add any extra cleaning you performed – no null-handling or duplicate-removal steps are present in the Power Query script.]`

Full script: [`docs/Power_Query_Steps.md`](docs/Power_Query_Steps.md)

---

## 🧩 Data Modelling

- **Single flat fact table:** `financial_loan` (23 source columns + 1 calculated column `Good_vs_Bad_Loan`).
- **No table relationships** are defined; all measures and visuals use this one table.
- Power BI's **Auto date/time** feature created hidden date tables for `ISSUE_DATE`, `LAST_CREDIT_PULL_DATE`, `LAST_PAYMENT_DATE` and `NEXT_PAYMENT_DATE`. No custom Calendar table was built.

| Column group | Columns |
|---|---|
| Loan | `ID`, `LOAN_AMOUNT`, `TERM`, `INT_RATE`, `INSTALLMENT`, `LOAN_STATUS`, `TOTAL_PAYMENT`, `PURPOSE`, `GRADE`, `SUB_GRADE`, `Good_vs_Bad_Loan` |
| Borrower | `MEMBER_ID`, `ANNUAL_INCOME`, `DTI`, `EMP_LENGTH`, `EMP_TITLE`, `HOME_OWNERSHIP`, `ADDRESS_STATE`, `VERIFICATION_STATUS`, `TOTAL_ACC` |
| Dates | `ISSUE_DATE`, `LAST_CREDIT_PULL_DATE`, `LAST_PAYMENT_DATE`, `NEXT_PAYMENT_DATE` |

Column definitions: [`data/README.md`](data/README.md)

---

## 🧮 Important DAX Measures

All nine measures below are copied exactly from the PBIX (full list in [`docs/DAX_Measures.md`](docs/DAX_Measures.md)).

```DAX
Total Loan Applications = COUNT(financial_loan[ID])
Total Funded Amount     = SUM(financial_loan[LOAN_AMOUNT])
Total Amount Received   = SUM(financial_loan[TOTAL_PAYMENT])
Average Interest Rate   = AVERAGE(financial_loan[INT_RATE])
Average DTI Ratio       = AVERAGE(financial_loan[DTI])

Good Loan Applications  = CALCULATE([Total Loan Applications], financial_loan[Good_vs_Bad_Loan] = "Good")
Bad Loan Application    = CALCULATE([Total Loan Applications], financial_loan[Good_vs_Bad_Loan] = "Bad")

Good Loan % = DIVIDE([Good Loan Applications], [Total Loan Applications], 0)
Bad Loan %  = DIVIDE([Bad Loan Application],   [Total Loan Applications], 0)
```

| Measure | Purpose |
|---|---|
| `Total Loan Applications` | Portfolio volume |
| `Total Funded Amount` / `Total Amount Received` | Money lent vs. money collected |
| `Average Interest Rate` / `Average DTI Ratio` | Pricing and borrower-leverage indicators |
| `Good Loan Applications` / `Bad Loan Application` | `CALCULATE` with a filter on the Good/Bad column |
| `Good Loan %` / `Bad Loan %` | Share of portfolio; `DIVIDE` avoids divide-by-zero errors |

---

## 💡 Key Business Insights

| # | Insight |
|---|---|
| 1 | **86.18% of loans are Good** (33,243) and **13.82% are Bad** (5,333). |
| 2 | **Fully Paid loans** returned 411.6M on 351.4M funded. **Charged Off loans** returned only 37.3M on 65.5M funded – a **28.2M shortfall**. |
| 3 | **Applications rose steadily through the year**, from 2.3K in January to 4.3K in December. |
| 4 | **Debt Consolidation dominates demand** with ~18K applications, followed by Credit Card (~5K) and Other (~4K). |
| 5 | **73.2% of loans are 36-month**; 26.8% are 60-month. |
| 6 | **Renters and mortgage holders make up ~92% of applicants** (18,439 and 17,198). |
| 7 | **Interest rate and DTI are higher on Current and Charged Off loans** (15% / 14%) than on Fully Paid loans (12%); DTI follows the same pattern (14.7% / 14.0% / 13.2%). |

Detailed explained write-up: [`reports/Bank_Loan_Insights_Report.pdf`](reports/Bank_Loan_Insights_Report.pdf)

---

## 🚀 Business Recommendations

Based on the dashboard findings:

1. **Monitor Charged Off loans.** They returned 37.3M on 65.5M funded, so recovery is the main performance gap.
2. **Review pricing against risk.** Current and Charged Off loans show higher interest rates and DTI than Fully Paid loans.
3. **Prioritise Debt Consolidation** processes, as it is the largest loan purpose.

---

## 📁 Project Folder Structure

```
Bank-Loan-Analytics-Power-BI-Dashboard/
├── README.md
├── dashboard/
│   └── Bank_Loan_Analysis.pbix
├── data/
│   ├── Financial_loan_data.xlsx
│   └── README.md                  # data dictionary & source
├── images/
│   ├── dashboard-summary.png
│   └── dashboard-overview.png
├── docs/
│   ├── DAX_Measures.md
│   ├── Power_Query_Steps.md
│   ├── Problem_Statement.pptx
│   └── Data_Dictionary_Source.pdf
└── reports/
    └── Bank_Loan_Insights_Report.pdf
```

---

## 🎓 Skills Demonstrated

| Area | Skills |
|---|---|
| **Power BI** | Multi-page report design, KPI cards, donut/column/bar/line/treemap/map visuals, slicers, buttons, page navigation, custom theme |
| **DAX** | `CALCULATE`, `DIVIDE`, `COUNT`, `SUM`, `AVERAGE`, filter context |
| **Power Query** | Type conversion, conditional columns, text transformation |
| **Data Modelling** | Flat-table model, auto date/time handling |
| **Business Analysis** | Credit-risk segmentation (Good vs. Bad), repayment analysis, KPI definition |
| **Communication** | Insight storytelling, documentation, GitHub portfolio presentation |

---

## ▶️ How to Use or Explore the Project

1. **Clone or download** this repository.
2. Install **Power BI Desktop** (free, Windows).
3. Open `dashboard/Bank_Loan_Analysis.pbix`.
4. If Power BI shows a data-source error: **Home → Transform data → Data source settings → Change Source**, then point to `data/Financial_loan_data.xlsx`.
5. Explore: use the **Grade** and **Purpose** slicers, click **Reset Filter**, and switch pages with the **Summary / Overview** buttons.

> 🔗 `[OPTIONAL: add Power BI Service "Publish to web" link or demo video]`

---

## 🏁 Project Conclusion

The dashboard shows a portfolio that is mostly healthy (**86.18% Good loans**) and growing rapidly through 2021, but it also isolates the loans that hurt performance: **5,333 Charged Off loans recovered only 37.3M of 65.5M funded**. It highlights where recovery and pricing deserve closer attention.

**Possible next steps:** add MTD / MoM KPIs, a custom Calendar table, grade and state drill-downs and a risk-adjusted view for *Current* loans.

---

## 👤 Author

**Atul Chauhan** – Aspiring Data Analyst | New Delhi, India

🔗 LinkedIn: `[ADD LINK]`  |  💻 GitHub: `[ADD LINK]`  |  ✉️ Email: `[ADD EMAIL]`

## 🙏 Acknowledgements

`[ADD if applicable: course / mentor / tutorial / dataset provider credit]`
