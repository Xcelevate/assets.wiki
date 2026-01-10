**Prerequisites:** Day 3 "Purchase_Requests" SharePoint list + Day 3 flows

***

## 🔧 **Enhance Day 3 Flow → Full Approval Workflow**

**Edit:** "Purchase Request Alert" flow → **Delete** simple email → **Add these steps:**

### **1. Variable Setup (Initialize Variable)**
```
Name: ApprovalStatus
Type: String  
Value: "Pending"
```

### **2. Amount Condition Check**
```
CONDITION: Amount > 500

IF YES (High Value) → Manager Approval
IF NO (Low Value) → Auto Approve
```

***

## ✅ **3. Manager Approval Process**

**YES Branch → Add:**
```
1. START/WAIT APPROVAL (Approvals connector)
   Approval Type: "Approve/Reject - First to respond"
   Title: "Purchase Request: [Item_Description]"
   Assigned to: manager@company.com
   Details: 
   ```
   **Item:** [Item_Description]
   **Amount:** $[Amount]
   **Requester:** [Requester DisplayName]
   **Link:** [Link to item]
   ```

2. SWITCH on Outcome: `body('Start_and_wait_for_an_approval')?['response']`
```

### **Switch Cases:**
```
✅ APPROVE → Update SharePoint:
```
Status: "Approved"
ApprovalStatus: "Approved"
Approver: [body('Start_and_wait_for_an_approval')?['userDisplayName']]
Comments: [body('Start_and_wait_for_an_approval')?['comments']]
```

❌ REJECT → Update SharePoint:
```
Status: "Rejected" 
ApprovalStatus: "Rejected"
Approver: [body('Start_and_wait_for_an_approval')?['userDisplayName']]
Comments: [body('Start_and_wait_for_an_approval')?['comments']]
```

### **NO Branch (Low Value < $500):**
```
Update SharePoint → Status: "Auto Approved"
ApprovalStatus: "Auto Approved"
```

---

## 💬 **4. Teams Notification (Adaptive Card)**

**After Switch → Add:**
```
POST MESSAGE IN TEAM (Teams connector)
Team: [Your Team]
Channel: General
Message: Adaptive Card

JSON Payload:
```
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.0",
  "body": [
    {
      "type": "TextBlock",
      "text": "✅ Purchase Request **Status Updated**",
      "size": "Large",
      "weight": "Bolder"
    },
    {
      "type": "FactSet",
      "facts": [
        {"title": "Item:", "value": "[Item_Description]"},
        {"title": "Amount:", "value": "$[Amount]"},
        {"title": "Status:", "value": "[Status]"},
        {"title": "Approved By:", "value": "[Approver]"}
      ]
    }
  ]
}
```
```

---

## 🎛️ **5. Control Flow Summary**

| **Control Used** | **Purpose** |
|------------------|-------------|
| **Condition** | Amount > $500 check |
| **Switch** | Handle Approve/Reject outcomes |
| **Variable** | Track ApprovalStatus |
| **Apply to Each** | (Future: Multiple approvers) |

| **Connectors Used** | **Actions** |
|-------------------|-------------|
| **SharePoint** | Get/Update Item |
| **Approvals** | Start/Wait Approval |
| **Teams** | Post Adaptive Card |
| **Variables** | Initialize/Set |

---

## ✅ **Completion Checklist**
```
□ [ ] Variable: ApprovalStatus initialized
□ [ ] Condition: Amount > $500 logic working
□ [ ] Approval action → Manager email sent
□ [ ] Switch: Approve/Reject → SharePoint updated
□ [ ] Teams Adaptive Card notification
□ [ ] Test: Create $200 (Auto) + $800 (Approval) items
```

## 💾 **Save & Export**
```
✅ Save Flow → "Enhanced_Purchase_Approval_Flow"
✅ Export Package → "Base_Approval_Flow_Day4.zip"
✅ Test End-to-End: Submit → Approve → Teams notification
```

---

## 🎯 **Day 4 Learning Objectives**
```
✅ Variables: Initialize + dynamic values
✅ Conditions: Numeric comparisons (> 500)
✅ Switch: Multiple outcome handling
✅ Approvals: Start/Wait pattern
✅ Adaptive Cards: Rich Teams notifications
✅ End-to-End: Trigger → Approval → Update → Notify
```

**🚀 Ready for Day 5: Multi-Level Approvals + Planner Integration!**
