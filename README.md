# Databel Customer Churn Analysis

A comprehensive Power BI analysis solving the "Leaky Bucket" problem for Databel, a fictitious telecom provider. This project identifies why customers are churning and provides actionable retention strategies.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-4285F4?style=for-the-badge&logo=google-analytics&logoColor=white)

---

## 🎓 Course Certification

This project was completed as part of the **DataCamp Power BI Course**.

🏆 **[View Certificate of Accomplishment](https://www.datacamp.com/completed/statement-of-accomplishment/course/ad22463c8199f847cf91fd3befebaf190582c853)**

---

## 📊 Executive Summary

| Metric | Value |
|--------|-------|
| **Total Customers** | 6,687 |
| **Overall Churn Rate** | 26.86% |
| **Churned Customers** | ~1,796 |
| **Active Customers** | ~4,891 |
| **Data Columns** | 29 |

---

## 🔍 Key Churn Drivers

### Why Customers Leave

| Rank | Reason | Type |
|------|--------|------|
| 1 | Competitor made better offer | Competition |
| 2 | Competitor had better devices | Competition |
| 3 | Attitude of support person | Service Quality |
| 4 | Price too high | Pricing |

### Contract Type Impact

| Contract Type | Churn Rate | Risk Level |
|---------------|------------|------------|
| Month-to-Month | **46.29%** | 🔴 Critical |
| One Year | 11.29% | 🟡 Moderate |
| Two Year | 2.78% | 🟢 Stable |

### Geographic Anomaly

| State | Churn Rate | Status |
|-------|------------|--------|
| 🚨 **California** | **63.24%** | Critical Outlier |
| Massachusetts | 25.19% | Below Average |
| Other States | ~27% | Near Average |

---

## 👥 Demographics & Behavior

### Age Groups
Churn follows a **U-shape curve**:
- 🔴 **Seniors** - Highest churn
- 🔴 **Under 30** - High churn
- 🟢 **Middle-aged** - Most stable

### Group Plans Effect

| Group Size | Churn Rate | Insight |
|------------|------------|---------|
| Solo (1 person) | ~30-35% | High risk |
| 2-3 people | ~15-20% | Moderate |
| 6 people | ~5% | Very sticky |

*More people = stickier customers*

### Payment Method
- 🔴 **Paper Check** → Higher churn
- 🟢 **Credit Card / Direct Debit** → Lower churn

---

## 💡 Strategic Recommendations

1. **Convert to Contracts** - Incentivize Month-to-Month → 1-2 Year contracts (reduce churn from 46% to <12%)

2. **Investigate California** - 63% churn suggests localized failure (network/competitor issue)

3. **Promote Group Plans** - Adding just 1-2 family members significantly reduces churn

4. **Revamp Support Training** - Address "Attitude of support person" finding

5. **Review Pricing** - Target customers with frequent "extra charges" for upselling to unlimited plans

---

## 📁 Repository Contents

```
databel-churn-analysis/
├── README.md                          # This file
├── Databel_Churn_Analysis.pbix        # Power BI Report
└── Databel_Churn_Analysis.pdf         # Exported PDF Report
```

---

## 🚀 Getting Started

1. **Prerequisites**: Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
2. **Open Report**: Double-click `Databel_Churn_Analysis.pbix`
3. **Explore**: Navigate through the dashboard pages

---

## 📈 Future Analysis

- **Predictive Modeling**: Build ML model to flag at-risk customers
- **Data Cleansing**: Monitor for missing/unspecified values
- **A/B Testing**: Test retention strategies on high-risk segments

---

## 📄 License

This project is for educational and analytical purposes.

---

## 👤 Author

Created with Power BI | December 2024

🔗 **[DataCamp Certificate](https://www.datacamp.com/completed/statement-of-accomplishment/course/ad22463c8199f847cf91fd3befebaf190582c853)**
