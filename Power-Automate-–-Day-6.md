### FINAL PROJECT: Simple Sales Alert System 🎖️

**⏰ 3-Hour Capstone**  
**Use everything from Days 1-5!**

***

## **PHASE 1: Power BI Alert (30 mins)**

**Open:** Your Power BI Day 2 report

```
1. Pin [Total Sales] → Dashboard
2. Dashboard → Set Alert: "Less than 650,000"
3. Turn ON → Email + **Copy Webhook URL**
```

***

## **PHASE 2: Simple Master Flow (2 hours)**

**Create:** **Automated Cloud Flow** → "Sales Alert Handler"

```
1️⃣ TRIGGER: "When HTTP request received"
   Paste Power BI Webhook URL → Save (generates schema)

2️⃣ ADD YOUR DAY 4 LOGIC:
   • Variable: Status = "Alert"
   • Condition: Sales < 650000
   • YES → Email Manager
   • NO → Email You: "All Good"

3️⃣ WRAP IN DAY 5 SCOPES:
   TRY → [Your Day 4 logic]
   CATCH → Email: "Flow failed!"

4️⃣ ADD TEAMS MESSAGE:
   Post to channel: "Sales Alert: $[Sales] (Target: 800K)"
```

***

## **PHASE 3: Go Live (30 mins)**

```
✅ Save Flow → "Sales_Alert_Final"
✅ Test: Manually trigger HTTP
✅ Share Flow + Dashboard with team
✅ Turn ON Power BI Alert
```

***

## ✅ **SUCCESS = This Works!**
```
1️⃣ Low sales → Power BI alert fires
2️⃣ Flow emails manager  
3️⃣ Teams gets notification
4️⃣ Error → You get failure email
```

***

## 🎓 **What You Used (Review)**
```
✅ Day 3: SharePoint trigger
✅ Day 4: Condition + Variable
✅ Day 5: TRY/CATCH error handling
✅ Day 6: Power BI webhook
```

***

## 💾 **Final Package**
```
✅ Flow: "Sales_Alert_Final"
✅ Dashboard with alert ON
✅ Test results screenshot
```

**🏆 DONE! You built a real production system! 🎉**
