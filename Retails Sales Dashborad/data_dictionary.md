# Data Dictionary: `financials` (700 rows)

| Column | Type | Description |
|---|---|---|
| Segment | Text | Customer segment (Government, Small Business, Enterprise, Midmarket, Channel Partners) |
| Country | Text | Canada, France, Germany, Mexico, United States of America |
| Product | Text | Amarilla, Carretera, Montana, Paseo, VTT, Velo |
| Discount Band | Text | None, Low, Medium, High |
| Units Sold | Number | Units sold in the record |
| Manufacturing Price | Whole number | Manufacturing price as supplied in the source (not used in any dashboard measure) |
| Sale Price | Whole number | Sale price per unit as supplied in the source |
| Gross Sales | Number | Sales before discounts |
| Discounts | Whole number | Discount amount |
|  Sales *(leading space)* | Number | Net sales = Gross Sales − Discounts |
| COGS | Whole number | Cost of goods sold |
| Profit | Number | Sales − COGS |
| Date | Date | First day of the month of the sale (Sep 2013 – Dec 2014) |
| Month Number / Month Name / Year | Number / Text / Number | Date parts supplied in the source |
