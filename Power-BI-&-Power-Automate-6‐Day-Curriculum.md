### **Pre-requisites**

* Microsoft Account (Work/Personal)
* Power BI Desktop installed
* Access to Power BI Service (Pro license)
* Access to Power Automate (Premium license)
* OneDrive & SharePoint access

### **Books / Reference**

Microsoft Learn – Power BI
https://learn.microsoft.com/power-bi

Microsoft Learn – Power Automate
https://learn.microsoft.com/power-automate

SQLBI DAX Guide
https://dax.guide/

## Power BI – Day 1
Power BI Introduction & Data Preparation
Topics

Introduction to Business Intelligence

* What is Power BI?

* Power BI Architecture

* Power BI Desktop vs Service vs Mobile

* Power BI Licensing (Pro license features)

* Power BI Workflow

* Power BI Environments (Workspace with Pro)

* Data Sources in Power BI

* Excel files

* CSV files

* SharePoint Lists

* Dataverse

* SQL Server (Import vs DirectQuery)

* Power Query Editor

* Data Cleaning Techniques

* Data Types & Formatting

* Applied Steps

* Query Folding (Concept)

Industry Best Practices for Data Preparation

### Practical Resource Guides

Download Power BI Desktop
https://powerbi.microsoft.com/desktop

Power BI Overview
https://learn.microsoft.com/power-bi/fundamentals/power-bi-overview

### Hands-On / Practice

* Load "Sales_Raw_Data.xlsx"

* Remove duplicates (CustomerID + OrderID)

* Replace null SalesAmount → 0

* Fix data types: SalesAmount → Currency, OrderDate → Date

* Rename: Sales_Amount, Order_Date, Product_Category

* Create base tables: Fact_Sales, Dim_Customers

* Save: "Sales_Project_Day1.pbix"

## Power BI – Day 2

Data Modeling, DAX & Complete Dashboard
Topics

* Data Modeling Concepts

* Fact vs Dimension tables

* Star Schema implementation

* Relationships & Cardinality

* Date Table (Industry Mandatory)

* Introduction to DAX

* Calculated Columns vs Measures

* Row Context vs Filter Context

* Core DAX Functions

* SUM, COUNT, AVERAGE

* CALCULATE, FILTER

* IF, SWITCH, ALL, ALLEXCEPT, DIVIDE

* Power BI Visualizations (Table, Charts, Cards, Slicers)

* Power BI Service (Pro): Publish, Refresh, RLS

### Hands-On / Practice
Complete Sales Dashboard from Day 1 file:

Add Date table (2024-2026)

Create relationships (CustomerID, OrderDate)

### DAX measures:

Total Sales = SUM(Fact_Sales[Sales_Amount])
YTD Sales = TOTALYTD([Total Sales], Date[Date])

* Build 8 visuals: KPI, Bar (Region), Line (Trend), Matrix, Slicers

* Apply RLS (Region filter)

* Publish to Pro workspace + Gateway refresh

## Power Automate – Day 3

Power Automate Fundamentals
Topics

* Introduction to Automation

* What is Power Automate?

* Power Automate Architecture

* Components: Flows, Triggers, Actions, Connectors

* Connector Types

* Out-of-Box Connectors (500+ pre-built)

* SharePoint Connector (lists, permissions)

* Dataverse Connector

* Standard vs Premium (Premium unlocks 400+)

* Custom Connectors (your own APIs)

* Flow Types: Automated, Instant, Scheduled

* Power Automate Licensing

* Per User: 5,000 flows/day

* Per Flow: Unlimited flows

* API Limits: 100,000 calls/day (Premium)

* Flow Design Best Practices

### Practical Resource Guides

Power Automate Portal
https://make.powerautomate.com/
Power Automate Getting Started
https://learn.microsoft.com/power-automate/getting-started

### Hands-On / Practice

* Create SharePoint List: "Purchase_Requests" (Title, Amount, Status, Requester)

* Simple Alert Flow: SharePoint item created → Email notification

* Scheduled Flow: Daily pending items reminder

* Save: "Base_Approval_Flow_Day3"

## Power Automate – Day 4

Flow Logic, Conditions & Variables
Topics

* Triggers with Filter Query

* Core Actions: Get Items, Create/Update, Email, Teams

* Control Actions: Condition, Apply to Each, Switch, Do Until

* Dynamic Content & Expressions

* Variables: Initialize, Set, Increment, Arrays

* MS Product Integration

* Teams: Post message, Adaptive Cards

* Outlook, Planner, OneDrive

* Business Logic Design Patterns

### Hands-On / Practice

Enhance Day 3 Flow:

Add Condition: Amount > $500

* Variable: ApprovalStatus = "Pending"

* Start/Wait Approval → Manager

* Switch: Approve/Reject → Update SharePoint

* Teams notification (Adaptive Card)

## Power Automate – Day 5

Advanced Flows & Error Handling
Topics

* Multi-level Approval Workflows

* Error Handling: Scope, Run After, Try/Catch

* Logging & Monitoring

* Performance: Pagination, Concurrency Control

* Security: Connections, DLP Policies, Environments

* Premium Limits: 40,000 API calls/day, 500MB attachments

### Hands-On / Practice
Productionize Day 4 Flow:

├── Scope "TRY": Day 4 logic
├── Scope "CATCH": Log errors to SharePoint
├── Run After: Success/Failed/Timed Out
└── Pagination: 5000 items threshold

## Power Automate – Day 6

Capstone Project: Power BI + Power Automate Integration
Topics

* Power BI Integration: Alerts → Flows, Dataset rows

* Microsoft 365 Deep Integration

* Teams Power Automate App

* Power Apps → Flow backend

* Power Virtual Agents handoff

* ALM: Export/Import solutions, Environment promotion

* Production Scenarios & Documentation

### Hands-On / Practice

Final Capstone: Sales Intelligence Solution


**MASTER PROJECT** (Power BI Day 2 + Automate)

1. Power BI Alert: "Sales < 80% Target"
2. → Power Automate Master Flow:
   ├── Parse alert data (Store, Target, Actual)
   ├── Multi-level approval (Day 5 logic)
   ├── Planner task + Teams card
   ├── Error handling (Day 5)
3. Deploy: Pro workspace + Premium environment