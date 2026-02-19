🚀 Capstone Project
Enterprise Integration Using Custom Connector
🏢 Scenario

A corporate travel management team processes travel requests for employees traveling across cities and countries. Before approving any trip, coordinators must verify external conditions such as weather alerts or travel risk information for the destination.

At present, coordinators manually check multiple external websites to gather this information. This approach takes time, creates delays, and can lead to inconsistent decisions. There is no centralized system to track risk checks or maintain historical records.

The organization plans to build an internal solution using the Microsoft Power Platform that connects to an external public API. The system should retrieve real-time data, evaluate predefined risk rules, notify coordinators when conditions are unsafe, and display results in a dashboard for reference.

The solution should demonstrate how enterprise systems connect to external services, automate logic, and present structured information to users. It should also be packaged so it can be moved to another environment.

🎯 Objective

Design and implement a Travel Risk Monitoring solution that integrates an external API through a Custom Connector and uses Power Platform components to automate evaluation and display results.

The system should:

Retrieve real-time data from an external service

Evaluate conditions using defined rules

Store the results for tracking

Notify stakeholders when risk thresholds are met

Provide a dashboard for coordinators

Be packaged and deployable

🔌 External API Integration

Select any public REST API that provides data related to travel conditions (for example, weather or advisory data).

You must:

Create a Custom Connector

Configure authentication

Define request parameters

Define response schema

Return structured data usable in apps and flows

The connector should be reusable and securely configured.

⚙️ Automation Requirement

Create a cloud flow that:

Calls the Custom Connector

Retrieves external data

Evaluates risk conditions

Stores results in a data source

Sends notifications when risk is detected

The flow must include:

Conditional logic

Clear structure

Basic error handling for API failures or invalid responses

📱 Application Requirement

Create a Canvas App for travel coordinators.

The app must:

Accept destination input

Retrieve real-time data

Display risk level indicators

Show stored historical records

Display user-friendly error messages

The interface should be clear and organized for daily use.

🧠 Business Logic

Implement at least two decision rules based on external data.

Examples:

Temperature exceeds a defined threshold

Severe weather detected

High advisory level

Based on these rules, the system should:

Flag destinations

Trigger notifications

Indicate unsafe travel status (simulation)

🗄 Data Storage

Store evaluated results in a persistent data source such as:

Dataverse
or

SharePoint

Stored data should allow:

Tracking of previous checks

Display inside the application

Reference for coordinators

🔐 Security

The solution must demonstrate:

Proper authentication setup in the connector

Secure handling of credentials

No hardcoded secrets in formulas

Awareness of secure integration practices

📦 Deployment

The solution must be created inside a Solution and include:

Custom Connector

Cloud Flow

Canvas App

You must:

Export the solution

Import into another environment (or document steps)

Explain how updates or version changes affect the solution

🛡 Governance Awareness

Provide a short explanation of:

How DLP policies can affect connectors

How external connectors are classified

Considerations when connecting to external services

📊 Expected Outcome

The completed solution should demonstrate:

External API integration

Functional Custom Connector

Automated risk evaluation

Clear user interface

Error handling

Logical naming and structure

Deployable solution

🧠 Purpose of the Capstone

This capstone evaluates the ability to design and build an end-to-end Power Platform solution that integrates with external services, applies business logic, and can be packaged for deployment in an enterprise-style environment.