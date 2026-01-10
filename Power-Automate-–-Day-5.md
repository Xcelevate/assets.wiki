### Error Handling 

**✋ Hands-On **

**Prerequisites:** Day 4 "Day4_Simple_Flow"

***

## Step 1: Add TRY Scope (Wrap Day 4 Logic)
```
**Edit** Day 4 flow → Select **Condition + Update item** → **Move to Scope**
```
**Rename Scope → "TRY"**

```
TRY Scope contains:
✅ Condition (Amount > 500)
✅ Update SharePoint item
```

***

## Step 2: Add CATCH Scope (Error Handler)
```
**After TRY scope** → **New Scope** → Rename "CATCH"

Inside CATCH → Add:
1. **Email yourself:**
```
Subject: "❌ Flow Failed!"
Body: 
```
**Flow Error!**
Run ID: [workflow()?['run']['name']]
Error: [result('TRY')?['error']?['message']]
```
```

**Configure Run After:** CATCH runs when TRY **"has failed"** ✓

---

## Step 3: Test Error Handling
```
1️⃣ **Test Normal:** Amount 300 → Should work normally
2️⃣ **Test Error:**  Delete SharePoint connection → Run flow → Check CATCH email!
3️⃣ **Fix connection** → Run again → Normal flow works
```

---

## ✅ What You Learned (3 Things)
| Step | Skill |
|------|-------|
| **1** | **Scope** (TRY container) |
| **2** | **Run After** (Catch failures) |
| **3** | **Error logging** (Email details) |

---

## 🧪 Expected Results
```
✅ Normal items → Update SharePoint ✓
✅ Connection error → Error email sent ✓
✅ Run ID helps find exact failure ✓
```

## 💾 Save
```
✅ Save Flow → "Day5_Error_Handling_Flow"
✅ Test both success + failure cases
```


