# Power BI & Power Automate **6-Day Curriculum**

## 📋 **Pre-requisites**
- [ ] Microsoft Account (Work/Personal)
- [ ] **Power BI Desktop** installed
- [ ] **Power BI Service** (Pro license)
- [ ] **Power Automate** (Premium license)
- [ ] **OneDrive & SharePoint** access

## 📚 **Books / References**
| Resource |
|----------|
| [Microsoft Learn – Power BI](https://learn.microsoft.com/power-bi)
| [Microsoft Learn – Power Automate](https://learn.microsoft.com/power-automate)
| [SQLBI DAX Guide](https://dax.guide/)

---

## **Power BI – Day 1**
### **Power BI Introduction & Data Preparation**

**📖 Topics**
- Introduction to Business Intelligence
- **What is Power BI?**
- Power BI Architecture
- **Power BI Desktop vs Service vs Mobile**
- **Power BI Licensing** (Pro license features)
- Power BI Workflow
- **Power BI Environments** (Workspace with Pro)
- **Data Sources in Power BI**
  - Excel files ✅
  - CSV files ✅
  - **SharePoint Lists** ✅
  - **Dataverse** ✅
  - SQL Server (Import vs DirectQuery)

**🔧 Power Query Editor**
- Data Cleaning Techniques
- Data Types & Formatting
- Applied Steps
- **Query Folding** (Concept)
- **Industry Best Practices** for Data Preparation

### **📥 Practical Resource Guides**
| Resource |
|----------|
| [Download Power BI Desktop](https://powerbi.microsoft.com/desktop) 
| [Power BI Overview](https://learn.microsoft.com/power-bi/fundamentals/power-bi-overview)

### **✋ Hands-On / Practice**
Load "[Financial Sample Excel workbook](https://go.microsoft.com/fwlink/?LinkID=521962)"

#### **1. Data Cleaning**
Remove Duplicates: Product + Country columns → Remove Rows → Remove Duplicates

Fix Nulls/Errors:

Profit → Replace Errors → 0

Discount → Replace Nulls → 0

Data Types:

Sales → Currency

Profit → Currency

Quantity → Whole Number

Date → Date

#### **2. Rename Columns**
Sales → Sales_Amount
Profit → Gross_Profit
Country → Customer_Country
Segment → Customer_Segment
Region → Sales_Region
Product → Product_Name

#### **3. Create Star Schema**
Fact Table: Duplicate → "Fact_Sales"

Dimension Tables:

Reference → "Dim_Products" (Product_Name only)

Reference → "Dim_Customers" (Country, Region, Segment)

New Table → "DateTable":
```dax
DateTable = 
CALENDAR(DATE(2013,1,1), DATE(2015,12,31))
#### **4. Save**
File → Save As → "Financial_Sales_Day1.pbix"
## **Power BI – Day 2**
### **Data Modeling, DAX & Complete Dashboard**

**📖 Topics**
- **Data Modeling Concepts**
- **Fact vs Dimension tables**
- **Star Schema** implementation
- Relationships & Cardinality
- **Date Table** (Industry Mandatory)
- **Introduction to DAX**
- Calculated Columns vs Measures
- Row Context vs Filter Context
- **Core DAX Functions**
✅ Add Date table (2024-2026)
✅ Create relationships (CustomerID, OrderDate)

DAX Measures:
Total Sales = SUM(Fact_Sales[Sales_Amount])
YTD Sales = TOTALYTD([Total Sales], Date[Date])

✅ Build 8 visuals:

KPI Card - Bar (Region) - Line (Trend)

Matrix - Slicers (Year/Month)

✅ Apply RLS (Region filter)
✅ Publish to Pro workspace + Gateway refresh

---

## **Power Automate – Day 3**
### **Power Automate Fundamentals**

**📖 Topics**
Components: Flows → Triggers → Actions → Connector


**🔌 Connector Types**
| Type | Details |
|------|---------|
| **Out-of-Box** | 500+ pre-built connectors |
| **SharePoint** | Lists, permissions, files |
| **Dataverse** | Microsoft data tables |
| **Standard vs Premium** | Premium unlocks 400+ |
| **Custom Connectors** | Build your own APIs |

**⚡ Flow Types**
- Automated Cloud Flow
- Instant Cloud Flow
- Scheduled Cloud Flow

**💰 Licensing & Limits**
Per User Plan: 5,000 flows/day
Per Flow Plan: Unlimited flows
API Limits: 100,000 calls/day (Premium)

### **📥 Practical Resource Guides**
| Resource | Link |
|----------|------|
| [Power Automate Portal](https://make.powerautomate.com/) | 🚀 Live |
| [Getting Started](https://learn.microsoft.com/power-automate/getting-started) | 📖 Docs |

### **✋ Hands-On / Practice**
✅ Create SharePoint List: "Purchase_Requests"
(Title, Amount, Status, Requester)

🔊 Simple Alert Flow
SharePoint item created → Email notification

⏰ Scheduled Flow
Daily pending items reminder

💾 Save: "Base_Approval_Flow_Day3"


---

## **Power Automate – Day 4**
### **Flow Logic, Conditions & Variables**

**📖 Topics**
Core Actions: Get Items, Create/Update, Email, Teams
Control Actions: Condition, Apply to Each, Switch, Do Until
Variables: Initialize, Set, Increment, Arrays


**🌐 MS Product Integration**
| Product | Integration |
|---------|-------------|
| **Teams** | Post message, Adaptive Cards |
| **Outlook** | Send email, attachments |
| **Planner** | Create tasks, assignments |
| **OneDrive** | File operations |

### **✋ Hands-On / Practice**
**🔄 Enhance Day 3 Flow:**
✅ Add Condition: Amount > $500
✅ Variable: ApprovalStatus = "Pending"
✅ Start/Wait Approval → Manager
✅ Switch: Approve/Reject → Update SharePoint
✅ Teams notification (Adaptive Card)

---

## **Power Automate – Day 5**
### **Advanced Flows & Error Handling**

**📖 Topics**
Error Handling: Scope, Run After, Try/Catch Pattern
Performance: Pagination, Concurrency Control
Security: Connections, DLP Policies, Environments

**⚙️ Premium Limits**
40,000 API calls/day
500MB attachment limit
30-day run history


### **✋ Hands-On / Practice**
**🏭 Productionize Day 4 Flow:**
```mermaid
graph TD
    A[Scope TRY<br/>Day 4 Logic] --> B[Scope CATCH<br/>Log Errors]
    C[Run After:<br/>Success/Failed/Timed Out]
    D[Pagination:<br/>5000 items threshold]
Power Automate – Day 6
Capstone Project: Power BI + Power Automate Integration
📖 Topics
**Power BI Integration**
-  Alerts → Flows
-  Dataset rows → Parameters

**Microsoft 365 Deep Integration**
-  Teams Power Automate App
-  Power Apps → Flow backend
-  Power Virtual Agents handoff

**ALM:** Export/Import solutions, Environment promotion
✋ Hands-On / Practice
🎖️ FINAL CAPSTONE: Sales Intelligence Solution
**MASTER PROJECT** (Power BI Day 2 + Automate)

PHASE 1: Power BI Alert
"Sales < 80% Target" → HTTP POST

PHASE 2: Power Automate Master Flow
├── Parse alert data (Store, Target, Actual)
├── Multi-level approval (Day 5 logic)
├── Planner task + Teams Adaptive Card
└── Error handling (Day 5)

PHASE 3: Production Deployment
✅ Pro workspace + Premium environment
✅ Complete documentation package
