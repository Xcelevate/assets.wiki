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
[Power BI Day 1 Practice](https://github.com/Xcelevate/assets/wiki/Power%E2%80%90BI%E2%80%90Day1%E2%80%90Practice)

## **Power BI – Day 2**
### **Data Modeling, DAX & Complete Dashboard** *(Financial Sample Dataset)*

**📖 Topics**
- **Data Modeling Concepts**
- **Fact vs Dimension tables**
- **Star Schema** implementation [web:23]
- **Relationships & Cardinality**
- **Date Table** (Industry Mandatory)
- **Introduction to DAX**
- **Calculated Columns vs Measures**
- **Row Context vs Filter Context**
- **Core DAX Functions**

SUM, COUNT, AVERAGE
CALCULATE, FILTER
IF, SWITCH, ALL, ALLEXCEPT, DIVIDE

DAX Measures:
Total Sales = SUM(Fact_Sales[Sales_Amount])
YTD Sales = TOTALYTD([Total Sales], Date[Date])


**📊 Power BI Service (Pro)**
- Publish reports
- Scheduled Refresh (Gateway)
- **Row Level Security (RLS)**

### **✋ Hands-On / Practice** *(Financial Sample - 7004 Rows)*

[Power‐BI‐Day2‐Practice] (https://github.com/Xcelevate/assets/wiki/Power%E2%80%90BI%E2%80%90Day2%E2%80%90Practice)
## **Power Automate – Day 3**
### **Power Automate Fundamentals**

**📖 Topics**
Components:
> Flows 
> Triggers 
> Actions 
> Connector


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
| Resource |
|----------|
| [Power Automate Portal](https://make.powerautomate.com/)
| [Getting Started](https://learn.microsoft.com/power-automate/getting-started)
### **✋ Hands-On / Practice**
[Power Automate Day 3: Hands‐On Practice](https://github.com/Xcelevate/assets/wiki/Power-Automate-Day-3:-Hands%E2%80%90On-Practice-%F0%9F%9A%80)

## **Power Automate – Day 4**
### **Flow Logic, Conditions & Variables**

**📖 Topics**
* Core Actions: Get Items, Create/Update, Email, Teams
* Control Actions: Condition, Apply to Each, Switch, Do Until
* Variables: Initialize, Set, Increment, Arrays


**🌐 MS Product Integration**
| Product | Integration |
|---------|-------------|
| **Teams** | Post message, Adaptive Cards |
| **Outlook** | Send email, attachments |
| **Planner** | Create tasks, assignments |
| **OneDrive** | File operations |

### **✋ Hands-On / Practice**
[Power Automate Day 4: Hands‐On Practice](https://github.com/Xcelevate/assets/wiki/Power-Automate-Day-4:-Hands%E2%80%90On-Practice)

## **Power Automate – Day 5**
### **Advanced Flows & Error Handling**

**📖 Topics**
* Error Handling: Scope, Run After, Try/Catch Pattern
* Performance: Pagination, Concurrency Control
* Security: Connections, DLP Policies, Environments

**⚙️ Premium Limits**
* 40,000 API calls/day
* 500MB attachment limit
* 30-day run history


### **✋ Hands-On / Practice**
[Power Automate – Day 5](https://github.com/Xcelevate/assets/wiki/Power-Automate-%E2%80%93-Day-5)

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

[🎖️ FINAL CAPSTONE:](https://github.com/Xcelevate/assets/wiki/Power-Automate-%E2%80%93-Day-6) 


