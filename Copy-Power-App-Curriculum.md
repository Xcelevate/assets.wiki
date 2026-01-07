# Power Platform Overview & Power Apps Basics - Day 1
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

**5. Canvas App Designer basics (workspace, tree view, formula bar)**
* [Canvas App Designer](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/?utm_source=copilot.com)

**6. Screens, Controls, Properties, Data Sources & Connectors**
* [Screens](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-screen)
* [Controls](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-configure-controls?utm_source=copilot.com)
* [Properties](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/reference-properties)
* [Data Sources & Connectors](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-data-sources)

**7. Form Functions (EditForm, NewForm, SubmitForm, ResetForm, ViewForm)**
* [Form Functions](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-form-detail)

**Practical Resource Guides:**
* Sign in to [Power Apps](https://make.powerapps.com)
* [Explore sample apps and templates](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/getting-started?utm_source=copilot.com)
* [Solutions overview](https://learn.microsoft.com/en-us/power-platform/alm/solutions-overview)

**Start with First Canvas Power App (Hands‑on):**
1. [Create a Canvas App from blank in your default environment](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/getting-started)
2. Add one screen with a Label that says **“Welcome to Power Apps!”**
3. Insert a Button that, when clicked, navigates to a second screen [Navigate Function](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/functions/function-navigate)

-------------------------------------------------------------------------------------------------------------------------------------------------------

# Advanced Power Apps - Day 2
## Topics
**1. Canvas App Designer Overview**
* Workspace: tree view, properties pane, formula bar
* [Canvas App Basics](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/?utm_source=copilot.com)

**2. Screens in Power Apps**
* Add, rename, delete screens
* Navigation between screens (Navigate function)
* [Add/Navigate](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-screen-context-variables)

**3. Controls in Power Apps**
* Labels, Text Inputs, Buttons, Galleries, Forms
* [Add and Configure Controls](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-configure-controls)

**3. Properties of Controls**
* Text, Color, Visible, OnSelect, Items
* [Control Properties](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/properties-core)

**4. Data Sources and Connectors**
* Connect to Excel, SharePoint, Dataverse
* [Connect to Data Sources](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-data-sources)

**5. Introduction to Formulas (Power Fx)**
* Basics: referencing controls, simple calculations, conditional logic
* [Formula Reference](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/commanding-use-powerfx)

**Hands‑on Exercises**
1. Create a Canvas App with two screens (Home + Details). Add navigation buttons.
2. Insert a Gallery control bound to sample data.
3. Add a Form control to edit records from the Gallery.
4. Use formulas to change label text dynamically.
5. Connect to an Excel file in OneDrive and display rows in a Gallery.

-------------------------------------------------------------------------------------------------------------------------------------------------------

# Advanced Canvas Apps & Dataverse Fundamentals - Day 3
## Topics
### Advanced Canvas Apps
* [Variables in Power Apps (Global vs. Context)](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-variables)
* [Collections: storing and manipulating local data](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-update-collection)
* [Advanced Power Fx Formulas](https://learn.microsoft.com/en-us/power-platform/power-fx/formula-reference-canvas-apps?utm_source=copilot.com)
* Conditional Formatting and Dynamic Properties
* [Reusable Components](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-component)
* [Patch Function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-patch)
* [Remove & RemoveIf Functions](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-remove-removeif)
* [UpdateContext Function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-updatecontext)
* [Error Handling Functions](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-iferror)
* [Integration with Power Automate](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/using-logic-flows)

**Hands‑on Exercises**
1. build a shopping cart app using collections.
2. Create reusable header/footer components.
3. Apply conditional formatting to highlight overdue tasks.
4. Use Patch to update customer records.
5. Use RemoveIf to delete inactive customers.
6. Create navigation between multiple screens with Navigate.
7. Add error handling with IfError.
8. Trigger a Power Automate flow from a button click.

-------------------------------------------------------------------------------------------------------------------------------------------------------

# Dataverse Fundamentals 
## Topics
* [Introduction to Dataverse](https://learn.microsoft.com/en-us/power-apps/user/relevance-search-benefits)
* [Tables and Columns(standard vs. custom)](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-edit-entities-portal?tabs=excel)
* [Relationships (1:N, N:1, N:N)](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-edit-entity-relationships)
* [Business Rules (validation, automation)](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/create-business-rules-recommendations-apply-logic-form)
* [Solutions in Dataverse](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/solutions-overview)

**Hands‑on Exercises**
1. Create a custom table (Customer).
2. Add columns (Name, Email, Phone).
3. Define a business rule (require Email if Phone is blank).
4. Package the table into a solution.

# Model‑Driven Apps & ALM - Day 4
## Topics
* [Model‑Driven Apps overview](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/model-driven-app-overview)
* [Forms (customize layouts)](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/create-design-forms)
* [Views (filter and display records)](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/create-edit-views)
* [Charts and Dashboards (visualize data)](https://learn.microsoft.com/en-us/power-apps/user/track-your-progress-with-dashboard-and-charts)
* [Business Process Flows (guide users step‑by‑step)](https://learn.microsoft.com/en-us/power-apps/user/work-with-business-processes)
* [Security roles and Field‑level security](https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds?context=%2Fpower-apps%2Fmaker%2Fcontext)
* [Application Lifecycle Management (ALM)](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/component-library-alm)
* [Exporting/importing solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/import-export-data)

**Hands‑on Exercises**
1. Build a Model‑Driven App connected to Customer table.
2. Customize forms and views.
3. Add dashboards with charts.
4. Create a business process flow for onboarding.
5. Configure security roles and field‑level security.
6. Package/export/import solution into sandbox.

# Final Project & Catch‑Up - Day 5
## Final Project Assignment
1. Build a complete Sales CRM or Helpdesk System with:
2. Dataverse Tables (Customers, Orders, Tickets)
3. Relationships (learn.microsoft.com in Bing) and lookup fields
4. Business Rules (learn.microsoft.com in Bing) and calculated fields
5. Forms (learn.microsoft.com in Bing), views, dashboards
6. Security Roles (learn.microsoft.com in Bing) and field‑level security
7. Business Process Flows (learn.microsoft.com in Bing) for onboarding/ticket resolution
8. ALM Deployment (learn.microsoft.com in Bing) – package into a solution, export, and deploy