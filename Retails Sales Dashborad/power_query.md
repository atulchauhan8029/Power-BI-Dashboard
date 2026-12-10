# Power Query Documentation

Query: `financials`

```m
let
    Source = Excel.Workbook(File.Contents("<PATH>\Financial Sample.xlsx"), null, true),
    financials_Table = Source{[Item="financials",Kind="Table"]}[Data],
    #"Changed Type" = Table.TransformColumnTypes(financials_Table,{
        {"Units Sold", type number}, {"Manufacturing Price", Int64.Type}, {"Sale Price", Int64.Type},
        {"Segment", type text}, {"Country", type text}, {"Product", type text}, {"Discount Band", type text},
        {"Gross Sales", type number}, {"Discounts", Int64.Type}, {" Sales", type number},
        {"COGS", Int64.Type}, {"Profit", type number}, {"Date", type date},
        {"Month Number", Int64.Type}, {"Month Name", type text}, {"Year", Int64.Type}})
in
    #"Changed Type"
```

`<PATH>` replaces the original local file path (it contains a personal Windows username; remove it before publishing).

## Steps

| Step | Purpose |
|---|---|
| Source | Open the Excel workbook |
| financials_Table | Select the `financials` table |
| Changed Type | Set the data type of all 16 columns |

## Suggested improvements

- Use a **Power Query parameter** for the file path so others can open the file without errors.
- Trim column names (`Table.TransformColumnNames(..., Text.Trim)`) to remove the leading space in ` Sales`.
- Turn off **Auto date/time** (File → Options → Current file → Data Load). The file contains two auto-generated date tables.
