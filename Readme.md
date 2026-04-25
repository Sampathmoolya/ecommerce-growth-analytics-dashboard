# 📊 E-Commerce Performance & Customer Behavior Analysis

## 🔍 Overview

This project analyzes an e-commerce business to understand user behavior, identify conversion bottlenecks, and diagnose why long-term growth is limited.

The focus was not just on reporting metrics, but on identifying **root causes** and providing **actionable business recommendations**.

---

## 🎯 Objectives

- Analyze user journey from visit to purchase
- Identify major conversion drop-off points
- Evaluate traffic quality and channel performance
- Understand device-based behavior differences
- Diagnose retention issues and repeat behavior
- Determine key drivers limiting long-term growth

---

## 📁 Dataset

- ~470K website sessions  
- ~32K orders  
- Multi-table relational data:
  - sessions
  - pageviews
  - orders
  - order_items
  - refunds

---

## 📊 Key Metrics

- **Conversion Rate:** ~6.8%  
- **Repeat Rate:** ~1.86%  
- **Average Order Value:** ~\$60  
- **Revenue per Session:** ~\$4.1  

---

## 🔑 Key Insights

### 1. Funnel Bottleneck
- Major drop (~64%) occurs at **Product → Cart stage**
- Indicates friction in product page experience

---

### 2. Device Impact
- Mobile conversion is **~60–70% lower than desktop**
- Suggests strong usability or experience issues on mobile

---

### 3. Traffic Quality
- Conversion rates are consistent across most channels (~6.8–7.5%)
- Exception: socialbook underperforms (~3%)
- Traffic quality improved over time (shift toward organic & direct)

---

### 4. Retention Problem
- Extremely low repeat rate (~1.86%)
- Sharp drop after first interaction (~5–8% return in month 1)
- Near-zero retention beyond month 3

---

### 5. User Behavior
- Business relies heavily on **one-time users (~98%)**
- Very limited repeat engagement

---

## 🧠 Root Cause

Low retention is driven primarily by **weak post-acquisition experience**, not acquisition quality or refund issues.

- Users convert, but do not return
- Product experience (especially on mobile) creates friction
- Lack of engagement mechanisms reduces repeat behavior

---

## 🧪 Hypothesis Validation

To identify the true cause of low retention, multiple factors were tested:

- **Traffic Quality:** Improved over time → not the issue  
- **Refund Trends:** No consistent increase → not the issue  
- **Product Differences:** Minimal impact on retention  

These validations confirm that the issue is **systemic**, related to user experience and engagement rather than external factors.

---

## 🚀 Business Recommendations

### 1. Improve Product Page Experience
- Enhance product clarity (images, descriptions)
- Add trust signals (reviews, guarantees)

---

### 2. Optimize Mobile Experience
- Simplify navigation and interaction
- Improve checkout flow and usability

---

### 3. Improve Retention
- Email remarketing campaigns
- First-repeat purchase incentives
- Loyalty or discount programs

---

### 4. Optimize Marketing Strategy
- Reduce dependency on paid channels (gsearch)
- Invest in organic and direct growth
- Improve targeting for underperforming channels

---

## 📊 Dashboard

The Power BI dashboard is structured as a business story:

1. Overview → Business health  
2. Funnel Analysis → Where users drop  
3. Root Cause Analysis → Why it happens  
4. Retention Analysis → Long-term issue  
5. Final Insights → What to do  

---

## 🛠️ Tools & Technologies

- **Python (Pandas)** → Data cleaning, modeling, hypothesis testing  
- **Power BI** → Dashboarding and visualization  

---

## 💡 Key Takeaway

The business is effective at acquiring and converting users, but fails to retain them.

👉 Growth is constrained not by acquisition, but by **lack of repeat engagement and long-term user value**.

---
