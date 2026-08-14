# 🏡 US Real Estate Market & Sales Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Analytics-Real_Estate_BI-green?style=for-the-badge)

An interactive, multi-page **Power BI Executive Dashboard** designed to analyze property sales, market dynamics, demand-supply trends, and real estate agent performance across key California/US metropolitan regions.

---

## 📌 Project Overview

This project delivers actionable business intelligence for real estate investors, brokerages, and buyers. It transforms raw property listings and sales transaction data into an intuitive reporting solution that tracks market health, price efficiency per square foot, and transaction velocity.

---

## 📸 Dashboard Preview

### 📍 Page 1: Market Overview & Executive KPI Summary
> *High-level overview tracking market capitalization, average property values, location hotspots, and construction era trends.*
<img width="1328" height="733" alt="Screenshot 2026-08-14 135048" src="https://github.com/user-attachments/assets/65e6a1e5-ed98-49ba-89d4-bf4655269690" />



### 📍 Page 2: Agent Performance & Property Deep Dive
> *Granular breakdown analyzing brokerage market share, bedroom/bathroom price sensitivities, Days on Market (DOM), and full listing records.*

<img width="1343" height="748" alt="Screenshot 2026-08-14 135109" src="https://github.com/user-attachments/assets/9f89dc16-417d-48f1-86bc-c93d6f13f300" />


---

## 🎯 Key Business Metrics & KPIs

* **Total Portfolio / Market Value:** ~$2.43 Billion aggregate real estate inventory analyzed.
* **Closed Sales Volume:** ~$866.4 Million across successfully sold transactions.
* **Average Property Price:** ~$811,000 baseline across diverse residential categories.
* **Average Price Per SqFt:** ~$355.80 / ~$459 depending on segment and living area.
* **Market Absorption Velocity:** Average ~61 Days on Market (DOM) across active listings.
* **Total Tracked Inventory:** 3,000 distinct property records spanning 5 key metropolitan hubs.

---

## 🛠️ Data Architecture & DAX Formulations

### 1. Total Portfolio / Market Value
Total Market Value = SUM('us_house_Sales_data'[Price])

### 2. Total Closed Sales Volume
Total Sales Volume = 
CALCULATE(
    SUM('us_house_Sales_data'[Price]), 
    'us_house_Sales_data'[Status] = "Sold"
)

### 3. Average Property Price
Avg Price = AVERAGE('us_house_Sales_data'[Price])

### 4. Average Days to Sell (Closed Deals DOM)
Avg Days to Sell = 
VAR AvgDays = 
    CALCULATE(
        AVERAGE('us_house_Sales_data'[Days on Market]), 
        'us_house_Sales_data'[Status] = "Sold"
    )
RETURN
FORMAT(AvgDays, "0") & " Days"

### 💡 Key Business Insights
Balanced Market Distribution: Properties are evenly divided across Single-Family homes, Condos, and Apartments, with no single segment creating an inventory monopoly.

Sales Velocity Consistency: Days on Market (DOM) averages around ~60–63 days across all analyzed cities, showing stable market absorption rates.

Top Performing Brokerages: Alex Johnson (Compass) and Jane Smith (Keller Williams) lead overall portfolio listings, handling over 600 listings each.

### 👤 Author

### Adarsh Dubey 
 GitHub:@adarsh8133

Tools Used: Power BI Desktop, Power Query, DAX, Excel/CSV
