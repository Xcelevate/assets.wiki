Load "[Financial Sample Excel workbook](https://go.microsoft.com/fwlink/?LinkID=521962)"

1. Data Cleaning
Remove Duplicates: Product + Country columns → Remove Rows → Remove Duplicates

Fix Nulls/Errors:

Profit → Replace Errors → 0

Discount → Replace Nulls → 0

Data Types:

Sales → Currency

Profit → Currency

Quantity → Whole Number

Date → Date

2. Rename Columns
Sales → Sales_Amount Profit → Gross_Profit Country → Customer_Country Segment → Customer_Segment Region → Sales_Region Product → Product_Name

3. Create Star Schema
Fact Table: Duplicate → "Fact_Sales"

Dimension Tables:

Reference → "Dim_Products" (Product_Name only)

Reference → "Dim_Customers" (Country, Region, Segment)

New Table → "DateTable": dax DateTable = CALENDAR(DATE(2013,1,1), DATE(2015,12,31))

4. Save
File → Save As → "Financial_Sales_Day1.pbix"