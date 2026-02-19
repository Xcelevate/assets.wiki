🚀 Final Capstone Project
Enterprise Integration Using Custom Connector
🏢 Business Scenario
Global Travel Risk & Operations Management System

A multinational travel management company operates across multiple countries.

The company manages:

Corporate travel bookings

Travel risk monitoring

Regional travel advisory updates

Emergency response alerts

Currently, the organization manually checks weather and external risk data before approving travel requests. This process is slow, inconsistent, and error-prone.

The company wants to automate travel risk validation using Microsoft Power Platform.

The solution must be built using:

Microsoft Power Apps

Microsoft Power Automate

Custom Connector (built by learner)

🎯 Project Objective

Design and implement a Travel Risk Monitoring System that integrates with an external public API using a Custom Connector.

The system must:

Retrieve real-time external data (e.g., weather or travel advisory API)

Analyze conditions

Trigger alerts if risk thresholds are met

Provide a dashboard for travel coordinators

Be packaged and deployable to another environment

🌍 External Integration Requirement

Learners must:

Select a public REST API (Weather, Travel Advisory, Risk Index, Currency, etc.)

Implement authentication (API Key, Basic, or OAuth 2.0)

Build a fully functional Custom Connector

Properly define request and response schemas

🧩 Functional Requirements
1️⃣ Custom Connector

The connector must:

Be created from blank OR imported via OpenAPI

Use secure authentication

Define at least one action with parameters

Handle response schema correctly

Return structured, usable data

2️⃣ Power Automate Flow

A cloud flow must:

Trigger manually or automatically (scheduled)

Call the Custom Connector

Evaluate risk conditions using business logic

Store data in SharePoint or Dataverse

Send notifications (Email and/or Teams)

Implement error handling (non-200 responses, invalid data, API failure)

Flow must include structured logic (conditions, scopes, or parallel branches).

3️⃣ Power Apps Canvas Application

The application must:

Allow user input (e.g., destination city or country)

Call the Custom Connector directly or via flow

Display real-time API data

Show risk level indicators (color-coded or status-based)

Display historical records stored from flow

Handle errors gracefully (friendly user message)

4️⃣ Business Logic Requirements

The system must implement at least two decision rules such as:

Temperature exceeds defined threshold

Severe weather detected

High risk index value

Restricted travel advisory

Based on logic:

Notify travel manager

Flag destination as high risk

Prevent approval status (simulated)

🔐 Security Requirements

The solution must demonstrate:

Secure credential handling

Proper authentication configuration in connector

No hardcoded secrets inside app formulas

Use of environment variables (if using solutions)

📦 Deployment & ALM Requirements

Learners must:

Create a Solution

Add:

Custom Connector

Flow

Canvas App

Export solution

Import into another environment (simulated or documented)

Versioning impact must be explained.

🛡 Governance Requirement

Learners must demonstrate:

Understanding of DLP policy impact

Classification of Custom Connector

Explanation of enterprise data boundary risks

(Implementation or documented explanation required.)

📊 Non-Functional Requirements

The solution must demonstrate:

Error handling

Clean UI design

Logical naming conventions

Modular flow structure

Performance awareness (avoid unnecessary API calls)

📄 Required Deliverables

Each