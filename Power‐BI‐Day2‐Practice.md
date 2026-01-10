**Open File:** `Financial_Sales_Day1.pbix`

***

## ⭐ **1. Complete Star Schema (Model View)**

**Create Relationships (Drag & Drop):**
```
Fact_Sales[Date]        → DateTable[Date]           (Many:1 *)
Fact_Sales[Product]     → Dim_Products[Product]     (Many:1 *)
Fact_Sales[Country]     → Dim_Customers[Country]    (Many:1 *)
```
*Double-click lines → Verify: Cross-filter → **Single**, Active → **Yes**

**✅ Verify:** Model should look like a **STAR** with Fact_Sales in center!

***

## 📈 **2. DAX Measures (New Measure Button)**

```dax
Total Sales = SUM(Fact_Sales[Sales_Amount])
Total Profit = SUM(Fact_Sales[Gross_Profit])
```

```dax
YTD Sales = TOTALYTD([Total Sales], DateTable[Date])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

```dax
Sales per Region = 
CALCULATE(
    [Total Sales], 
    ALLEXCEPT(Dim_Customers, Dim_Customers[Sales_Region])
)
```

**💡 Pro Tip:** Format % measures → **Modeling** → **%** (2 decimals)

***

## 🎨 **3. Build 8-Visual Dashboard (Report View)**

### **📊 KPI Cards (Top Row)**
```
1. Card: [Total Sales] → Format $818,127
2. Card: [Total Profit] → Format $281,202  
3. Card: [Profit Margin %] → Format 34.4%
```

### **📈 Charts (Main Area)**
```
4. 🔲 Bar Chart: 
   Axis: Sales_Region    Values: [Total Sales]
   
5. 📉 Line Chart:
   Axis: DateTable[Month]  Values: [Total Sales]
   
6. 🗺️ Map: 
   Location: Customer_Country  Values: [Total Sales]
   
7. 📊 Matrix:
   Rows: Customer_Segment
   Columns: Sales_Region  
   Values: [Total Profit]
```

### **🔽 Slicers (Right Sidebar)**
```
8. Year    (DateTable[Year])
9. Segment (Customer_Segment)
10. Region (Sales_Region)
```

***

## 🔒 **4. Row Level Security (RLS)**

**1. Modeling → Manage Roles → New**
```
Role Name: "RegionManager"

DAX Filter (Advanced):
Dim_Customers[Sales_Region] = USERPRINCIPALNAME()
```

**2. Test RLS:**
```
View → View As → "RegionManager" → Enter: "Central"
→ Verify: Only Central region data visible!
```

***

## 🚀 **5. Production Deployment**

```
✅ Publish → "Financial Analytics" (Pro Workspace)
✅ Set Gateway → Daily Refresh (6AM IST)
✅ Share → Workspace Members 
✅ Test RLS: Login as different regions
```

***

## ✅ **Completion Checklist**
```
□ [ ] Star Schema: 3 active Many:1 relationships
□ [ ] 5 DAX measures created & formatted
□ [ ] 8 visuals + 3 slicers dashboard
□ [ ] RLS "RegionManager" role working
□ [ ] Published to Pro workspace
□ [ ] Refresh schedule + sharing complete
```

## 🎯 **Learning Objectives Mastered**
- ✅ Star Schema relationships
- ✅ Essential DAX measures (SUM, YTD, % calc)
- ✅ Professional dashboard layout
- ✅ Row Level Security implementation
- ✅ Production deployment workflow

**💪 Save as: `Financial_Sales_Day2.pbix` → Ready for Day 3!**

