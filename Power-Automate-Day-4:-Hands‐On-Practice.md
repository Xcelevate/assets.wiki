**Prerequisites:** Day 3 "Purchase_Requests" SharePoint list

### Step 1: Add Amount Check
**Edit** "Purchase Request Alert" flow → **Delete** email → **Add Condition:**
```
Amount > 500?
✅ YES → Email Manager: "High: $[Amount]"
❌ NO  → Email You:    "Auto OK: $[Amount]"
```

### Step 2: Create Status Variable
```
+ Initialize Variable:
-  Name: Status
-  Type: String  
-  Value: "Approved"
```

### Step 3: Update SharePoint
```
After Condition → Update item:
Site: [Your site]
List: Purchase_Requests
ID: [ID]

Status → variables('Status')
Comments → "Auto: $[Amount]"
```

### 🧪 Test It
```
1️⃣ Amount 200 → You get email + Status="Approved"
2️⃣ Amount 800 → Manager gets email + Status="Approved" 
```

### ✅ You Learned
- Condition (Amount > 500)
- Variable (Status tracking) 
- Update SharePoint item

**💾 Save:** "Day4_Simple_Flow"
```
