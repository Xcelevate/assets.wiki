# Day 1 – Power Platform Overview & Power Apps Basics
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

# Day 2 – Advanced Power Apps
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

# Day 3 – Advanced Canvas Apps + Dataverse Fundamentals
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
