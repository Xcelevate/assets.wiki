Download the dataset: [Financial Sample Excel workbook](https://go.microsoft.com/fwlink/?LinkID=521962)

📊 Step 1: Data Cleaning
Remove Duplicates

Select Product + Country columns

Remove Rows → Remove Duplicates

Fix Nulls/Errors

* Profit        → Replace Errors → 0
* Discount      → Replace Nulls  → 0

Set Data Types

* Sales         → Currency
* Profit        → Currency  
* Quantity      → Whole Number
* Date          → Date

🔄 Step 2: Rename Columns

* Sales         → Sales_Amount
* Profit        → Gross_Profit
* Country       → Customer_Country
* Segment       → Customer_Segment
* Region        → Sales_Region
* Product       → Product_Name

⭐ Step 3: Create Star Schema
Fact Table

* Duplicate sheet → Rename "Fact_Sales"
* Dimension Tables

• Reference → "Dim_Products" (Product_Name only)
• Reference → "Dim_Customers" (Country, Region, Segment)
• New Table → "DateTable"

DateTable DAX:

DateTable = CALENDAR(DATE(2013,1,1), DATE(2015,12,31))

💾 Step 4: Save File

File → Save As → "Financial_Sales_Day1.pbix"
✅ Completion Checklist

 * Dataset loaded and cleaned

*  Columns renamed properly

*  Star schema created (Fact + 3 Dimensions)

*  File saved as .pbix

🎯 Pro Tip: Always verify your DateTable covers your data range (2013-2015) before building reports!