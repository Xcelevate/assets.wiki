**Prerequisites:** Power Automate license + SharePoint access

***

## 📋 **Step 1: Create SharePoint List**

**1. Go to SharePoint → Your Site → **New** → **List** → **Blank list****
```
List Name: "Purchase_Requests"

Columns:
• Title (Single line) → Rename "Item_Description"
• Amount (Number) 
• Status (Choice: "Pending", "Approved", "Rejected") 
• Requester (Person)
```

**💡 Pro Tip:** Set **Status** default = "Pending"

***

## 🔊 **Step 2: Simple Alert Flow (Automated Cloud Flow)**

**Create Flow → **Automated cloud flow** → Name: "Purchase Request Alert"**

```
1. TRIGGER: SharePoint → "When an item is created"
   Site: [Your Site] 
   List: Purchase_Requests

2. ACTION: Outlook → "Send an email (V2)"
   To: ritisharma04@company.com
   Subject: "🔔 New Purchase Request: [Item_Description]"
   Body: 
   ```
   New Purchase Request Submitted:
   📄 Item: [Item_Description]
   💰 Amount: $[Amount]
   👤 Requester: [Requester DisplayName]
   🔗 View: [Link to item]
   ```

3. **Save** → **Test** → Create SharePoint item → Check email!
```

***

## ⏰ **Step 3: Daily Pending Items Reminder (Scheduled Flow)**

**Create Flow → **Scheduled cloud flow** → Name: "Daily Pending Reminder"**

```
1. RECURRENCE: 
   Interval: 1 Day
   Time: 9:00 AM (Daily)

2. GET ITEMS: SharePoint → "Get items"
   Site: [Your Site]
   List: Purchase_Requests
   Filter Query: `Status eq 'Pending'`

3. CONDITION: Length(outputs('Get_items')?['body/value']) > 0
   
   YES BRANCH → Send email:
   ```
   To: [manager@company.com](mailto:manager@company.com)
   Subject: "📋 Daily Pending Purchase Requests"
   Body:
   Following requests need attention:
   ```
   [Use Select + Apply to each to format table]
   ```

4. **Save** → **Test** manually
```

***

## ✅ **Completion Checklist**
```
□ [ ] SharePoint List "Purchase_Requests" created (4 columns)
□ [ ] Automated Flow: Email sent on new item
□ [ ] Scheduled Flow: Daily 9AM pending reminder
□ [ ] Both flows tested successfully
□ [ ] Flows shared with team
```

***

## 🎯 **Power Automate Fundamentals Review**

| **Component** | **What you built** |
|---------------|-------------------|
| **Trigger** | SharePoint "item created" |
| **Action** | Send email notification |
| **Connector** | SharePoint + Outlook |
| **Flow Types** | Automated + Scheduled |

| **Flow Type** | **Use Case** |
|---------------|--------------|
| **Automated** | React to events (item created) |
| **Scheduled** | Daily reports/reminders |
| **Instant** | Manual button trigger |

***

## 💾 **Save & Deploy**
```
✅ Export both flows as .zip → "Base_Approval_Flow_Day4"
✅ Share flows with workspace members
✅ Set SharePoint list permissions (Contribute)
```

## 🎓 **What You Learned**
- ✅ SharePoint List creation + columns
- ✅ Automated Cloud Flow (real-time alerts)
- ✅ Scheduled Cloud Flow (daily automation)
- ✅ Filter Query syntax (`Status eq 'Pending'`)
- ✅ Dynamic content from SharePoint

**🚀 Ready for Day 4: Advanced Approvals!** 
