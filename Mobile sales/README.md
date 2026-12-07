<div align="center">

#  Mobile Sales Analytics Dashboard

### An interactive Power BI dashboard analysing 3 years of mobile phone sales across brands, models, cities and payment methods

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-orange?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

</div>

---

## Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Questions Answered](#-business-questions-answered)
3. [Dataset](#-dataset)
4. [Dashboard Pages](#-dashboard-pages)
5. [Key Insights](#-key-insights)
6. [Data Preparation & Modelling](#-data-preparation--modelling)
7. [DAX Measures](#-dax-measures)
8. [Tools & Skills Used](#-tools--skills-used)
9. [Repository Structure](#-repository-structure)
10. [How to Use](#-how-to-use)
11. [Future Improvements](#-future-improvements)
12. [Author](#-author)

---

##  Project Overview

This project is an end-to-end **sales analytics dashboard built in Power BI** for a mobile phone retailer. It turns **3,835 raw transactions (Oct 2021 – Oct 2024)** into a clean, interactive report that helps a sales manager quickly see **how much is selling, what is selling, where, to whom, and how sales are trending over time.**

The report is split into three pages: a **main performance dashboard**, a **Same Period Last Year (SPLY)** comparison page, and a **Month-to-Date (MTD)** trend page, all connected by a page navigator and shared slicers.

---

##  Business Questions Answered

- What are the **total sales, units sold, number of transactions and average price**?
- Which **brands and mobile models** generate the most revenue?
- Which **cities** contribute the most sales?
- How do customers **pay** (UPI, cards, cash)?
- How satisfied are customers (**rating distribution**)?
- Which **days of the week** are strongest?
- How are sales performing **compared with the same period last year**?
- What does the **month-to-date** trend look like?

---

##  Dataset

| Property | Details |
|---|---|
| **File** | `Mobile_Sales_Data.xlsx` |
| **Rows** | 3,835 transactions |
| **Period** | 9 Oct 2021 – 8 Oct 2024 |
| **Brands** | Apple, Samsung, OnePlus, Vivo, Xiaomi |
| **Models** | 15 mobile models (3 per brand) |
| **Cities** | 19 Indian cities |
| **Payment methods** | UPI, Debit Card, Credit Card, Cash |

**Columns**

| Column | Description |
|---|---|
| `Transaction ID` | Unique ID of each sale |
| `Day`, `Month`, `Year` | Transaction date parts (combined into a proper `Date`) |
| `Day Name` | Day of the week |
| `Brand` / `Mobile Model` | Phone brand and specific model |
| `Units Sold` | Quantity sold in the transaction |
| `Price Per Unit` | Selling price per unit (₹) |
| `Customer Name` / `Customer Age` | Customer details (age range 18–59) |
| `City` | City of sale |
| `Payment Method` | UPI / Debit Card / Credit Card / Cash |
| `Customer Ratings` | Rating from 1 to 5 |


---

## Dashboard Pages

### 1️⃣ Dashboard (Main Overview)
<img width="1305" height="732" alt="Dashboard" src="https://github.com/user-attachments/assets/2467402d-0ee2-4174-8f2b-ec8eb107c61a" />


- **KPI cards:** Total Sales (769M), Total Quantity (19K), Transactions (4K), Average Price (40.11K)
- **Map:** total sales by city
- **Area chart:** total quantity by month
- **Funnel chart:** customer ratings grouped as Good / Average / Poor
- **Pie chart:** transactions by payment method
- **Bar chart:** total sales by mobile model (top 3 models)
- **Area chart:** total sales by day name (top 3 models)
- **Table:** brand-wise sales, transactions and quantity
- **Filters:** Mobile Model, Payment Method and Brand dropdowns, plus month buttons

### 2️⃣ Same Period Last Year
<img width="1306" height="732" alt="Same Period Last Year" src="https://github.com/user-attachments/assets/43011f0d-2973-4631-a6f6-26fb2488bfb5" />


Compares **Total Sales vs Same Period Last Year** by year, quarter and month using a table and clustered column charts. Note: for the partial year 2024 the comparison column shows the full year 2023.

### 3️⃣ MTD (Month-to-Date)
<img width="1300" height="727" alt="MTD" src="https://github.com/user-attachments/assets/8d4f78bc-f08d-49c6-a6b9-ba93297c0bd4" />


A full-width line chart showing how sales **build up day by day within a month**, filterable by month, year, mobile model and payment method. The screenshot shows May 2022: ₹23M sales, 531 units, 109 transactions.

###  Navigation & Design
- Page navigator for one-click switching between pages (Dashboard, Same Period Last Year, MTD)
- Consistent logo, icon set, rounded cards and colour theme across all pages
- Dropdown slicers kept in a fixed header so filters work the same on every page

---

##  Key Insights

| # | Insight |
|---|---|
| 1 | **Total sales of about ₹76.9 Cr** from **19,150 units** across **3,835 transactions**; the average unit price is roughly **₹40,100**. |
| 2 | **Brand share is very even.** Apple leads with ~21.0%, followed by Samsung (20.8%), OnePlus (20.0%), Vivo (19.5%) and Xiaomi (18.7%). No single brand dominates. |
| 3 | **Delhi (26.5%) and Mumbai (16.5%)** together drive about **43% of all sales**. The remaining 17 cities contribute roughly 3–4% each. |
| 4 | **iPhone SE** is the top-selling model by revenue (~₹5.96 Cr, 7.7% of sales), followed by OnePlus Nord and Galaxy Note 20. |
| 5 | **UPI is the most-used payment method (26.2% of sales)**, but all four methods sit between 24% and 26%, so customers pay in a very mixed way. |
| 6 | **Customer satisfaction is positive:** the average rating is **3.69 / 5** and about **61% of transactions are rated 4 or 5 stars**. |
| 7 | **Weekday pattern is weak.** For the top 3 models shown on the dashboard, Monday and Friday lead (₹26.4M each) and Thursday is lowest (₹23.2M). Across all models Saturday is highest (14.9% of sales) and Wednesday lowest (13.6%). |
| 8 | **Seasonality:** units peak in July (1,700) and are lowest in February (1,451), all years combined. |
| 9 | **Year-on-year:** 2022 (₹26.2 Cr) to 2023 (₹25.3 Cr) is a **dip of about 3.3%**. 2021 and 2024 are partial years (data runs 9 Oct 2021 to 8 Oct 2024). Comparing the same dates (1 Jan to 8 Oct), 2024 is ₹195.1M vs ₹194.7M in 2023, essentially **flat (+0.2%)**. |

---

##  Data Preparation & Modelling

**Data cleaning (Power Query)**
- Combined `Day`, `Month`, `Year` into a single `Date` column
- Day names in the dashboard come from the calendar table, which avoids the mixed `Sat` / `Saturday` labels in the raw `Day Name` column
- Checked for duplicates and missing values (none found in `Transaction ID` or any column)
- Set correct data types for dates, whole numbers and currency

**Data model**
- `Sales_Data`: fact table with all transactions
- `Custom_Calendar`: date table used for time intelligence (SPLY and MTD)
- Relationship: `Custom_Calendar[Date]` → `Sales_Data[Date]` (one-to-many)

---

##  Tools & Skills Used

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modelling, DAX, visuals, report design |
| **Power Query** | Data cleaning and transformation |
| **DAX** | KPI measures and time intelligence (SPLY, MTD) |
| **Microsoft Excel** | Source data |

**Skills demonstrated:** data cleaning · data modelling · date tables · time-intelligence DAX · KPI design · interactive slicers · dashboard storytelling · UI/UX layout

---

## 👤 Author

**Atul Chauhan**
BBA Graduate | Aspiring Data Analyst | New Delhi, India
Skills: SQL · Advanced Excel · Power BI · Python · Statistics

---

<div align="center">

⭐ If you found this project useful, please consider giving it a star!

</div>
