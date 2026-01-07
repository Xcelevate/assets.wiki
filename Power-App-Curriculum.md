# Power Platform Overview – Day 1
## Topics
**1. Introduction to Microsoft Power Platform**
*  [Power Platform Overview](https://learn.microsoft.com/en-us/power-platform/?utm_source=copilot.com)

**2. Components of Power Platform**
* [Power BI](https://learn.microsoft.com/en-us/power-bi/?utm_source=copilot.com) 
* [Power Apps](https://learn.microsoft.com/en-us/power-apps/?utm_source=copilot.com)
* [Power Automate](https://learn.microsoft.com/en-us/power-automate/?utm_source=copilot.com)
* [Power Pages](https://learn.microsoft.com/en-us/power-pages/?utm_source=copilot.com)
* [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/?utm_source=copilot.com)
* [Dataverse](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-intro?utm_source=copilot.com)

**3. Environments in Power Platform**
* [Default vs. sandbox vs. production environments](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview?utm_source=copilot.com)
* [Solutions in Power Platform](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm)

**4. App Types in Power Apps**
* [Canvas Apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/)
* [Model‑driven Apps](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/) 

**Practical Resource Guides:**
* Sign in to [Power Apps](https://make.powerapps.com)
* [Explore sample apps and templates](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/getting-started?utm_source=copilot.com)
* [Solutions overview](https://learn.microsoft.com/en-us/power-platform/alm/solutions-overview)

**Start with First Canvas Power App (Hands‑on):**
1. [Create a Canvas App from blank in your default environment](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/getting-started)
2. Add one screen with a Label that says **“Welcome to Power Apps!”**
3. Insert a Button that, when clicked, navigates to a second screen [Navigate Function](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/functions/function-navigate)

-------------------------------------------------------------------------------------------------------------------------------------------------------

# Canvas Apps Basics – Day 2
## Topics 
**1. Canvas App Designer Overview**
* Explore the workspace: tree view, properties pane, formula bar
* Reference: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/

**2. Screens in Power Apps**
* Add, rename, delete screens
* Navigation between screens (Navigate function)
* Reference: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-screen

**3. Controls in Power Apps**
* Labels, Text Inputs, Buttons, Galleries, Forms
* Reference: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-configure-controls

**4. Properties of Controls**
* Text, Color, Visible, OnSelect, Items
* Reference: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-properties

**5. Data Sources and Connectors**
* Connect to Excel, SharePoint, Dataverse
* Reference: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections

**6. Introduction to Formulas (Power Fx)**
* Basics: referencing controls, simple calculations, conditional logic
* Reference: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/formula-reference

**Practical Resource Guides:**
* Canvas App Basics – https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/
* Connect to Data Sources – https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections
* Add and Configure Controls – https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-configure-controls

**Hands‑on Exercises:**
1. Create a Canvas App with two screens (Home + Details). Add navigation buttons.
2. Insert a Gallery control bound to sample data (e.g., a table of products).
3. Add a Form control to edit records from the Gallery.
4. Use formulas to change label text dynamically (e.g., “You selected [Item]”).
5. Connect to an Excel file in OneDrive and display rows in a Gallery.
-------------------------------------------------------------------------------------------------------------------------------------------------------

# Day 3 – Advanced Canvas Apps
## Topics
**1. Variables in Power Apps (Global vs. Context)**
* Reference: Understand variables (learn.microsoft.com in Bing)

**2. Collections: storing and manipulating local data**
* Reference: Create and use collections (learn.microsoft.com in Bing)

**3. Advanced formulas with Power Fx (If, Switch, LookUp, Filter, Sort)**
* Reference: Formula reference

**4. Conditional formatting and dynamic properties**
* Reference: Control properties

**5. Reusable components (headers, footers, navigation bars)**
* Reference: Create components (learn.microsoft.com in Bing)

**Hands‑on Exercises**
1. Build a shopping cart app using collections.
2. Create a reusable header/footer component.
3. Apply conditional formatting to highlight overdue tasks.
4. Optimize an app by preloading data into collections.
-------------------------------------------------------------------------------------------------------------------------------------------------------
# Day 3 – Dataverse Fundamentals
## Topics
* Introduction to Dataverse (learn.microsoft.com in Bing)**
*Tables and Columns in Dataverse (learn.microsoft.com in Bing)**
*Relationships in Dataverse (learn.microsoft.com in Bing)**
*Business Rules in Dataverse (learn.microsoft.com in Bing)**
*Solutions in Dataverse (learn.microsoft.com in Bing)**

**Hands‑on Exercises**
1. Create a custom table (e.g., “Customer”).
2. Add columns (Name, Email, Phone).
3. Define a business rule (require Email if Phone is blank).
4. Package the table into a solution.

# Day 4 – Model‑Driven Apps & ALM
Topics
* [Model‑Driven Apps Overview](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/model-driven-app-overview)
* [Forms in Model‑Driven Apps](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/create-design-forms) 
* [Views in Model‑Driven Apps](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/create-edit-views)
* [Charts and Dashboards](https://learn.microsoft.com/en-us/power-apps/user/track-your-progress-with-dashboard-and-charts)
* [Business Process Flows](https://learn.microsoft.com/en-us/power-apps/user/work-with-business-processes)
* [Security Roles in Dataverse](https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds)
* [Application Lifecycle Management (ALM)](https://learn.microsoft.com/en-us/power-platform/alm/)
* [Exporting and Importing Solutions](https://learn.microsoft.com/en-us/power-platform/alm/overview-alm)

**Hands‑on Exercises**
1. Build a Model‑Driven App connected to the Customer table.
2. Customize a form to show customer details.
3. Create a view to filter active customers.
4. Add a dashboard with a chart showing customer status.
5. Create a business process flow for Customer Onboarding.
6. Package your app into a solution and export it.
7. Import the solution into a sandbox environment.

