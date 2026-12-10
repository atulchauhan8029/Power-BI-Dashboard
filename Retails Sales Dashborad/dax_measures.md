# DAX Measures Documentation

Extracted directly from `Retail_Sales_Performance_Dashboard.pbix`.

## Measures (table: `financials`)

| Measure | DAX | Used on dashboard? |
|---|---|---|
| Total Sales | `SUM(financials[ Sales])` | ✅ KPI card, 5 charts |
| Total Profit | `SUM(financials[Profit])` | ✅ KPI card, donut, treemap |
| Profit Margin | `DIVIDE([Total Profit], [Total Sales])` | ✅ KPI card |
| Total COGS | `SUM(financials[COGS])` | ✅ KPI card |
| Total Discount | `SUM(financials[Discounts])` | ✅ KPI card |
| Total Gross sales | `SUM(financials[Gross Sales])` | Not found on page |
| Total Unit Sold | `SUM(financials[Units Sold])` | Not found on page (card sums the column directly) |
| Average Selling Price | `DIVIDE([Total Sales], [Total Unit Sold])` | Not found on page |
| Discount Rate % | `DIVIDE([Total Discount], [Total Gross sales])` | Not found on page |

## Calculated table and columns

```DAX
DateTable = CALENDAR(MIN('Financials'[Date]), MAX('Financials'[Date]))
Year      = YEAR(DateTable[Date])
Month     = MONTH(DateTable[Date])
Month Name = FORMAT('DateTable'[Date], "MMMM")
```

## Notes and suggested improvements

- The source column is named ` Sales` **with a leading space**. Consider trimming column names in Power Query and updating `Total Sales` to `SUM(financials[Sales])`.
- Make the KPI card use the `[Total Unit Sold]` measure instead of an implicit sum.
- Place the unused measures (Average Selling Price, Discount Rate %) on the dashboard, since discount rate supports the main insight.
- Add `Month Name` sort-by-column (`Month`) so months sort chronologically.
- Group measures into display folders and add descriptions.
- `[VERIFY]` Confirm the relationship `DateTable[Date]` → `financials[Date]` exists (not detected when inspecting the file).

## Ideas to extend (not in the current file)

```DAX
-- Example only: Sales prior year (requires a working date relationship)
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))
```
