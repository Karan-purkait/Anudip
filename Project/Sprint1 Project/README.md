# 📊 Omnichannel Retail Sales & Operational Intelligence Dashboard
### **Power BI End-to-End Business Intelligence & Analytics Capstone (Sprint 1)**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL_Transformation-darkgreen?style=for-the-badge)
![Excel Data](https://img.shields.io/badge/Microsoft_Excel-7.6MB_Dataset-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 📌 Executive Summary

This project delivers an enterprise-grade **Omnichannel Retail Sales & Operational Analytics Dashboard** engineered in **Microsoft Power BI**. Designed for C-suite executives, sales directors, and supply chain managers, this solution transforms **60,000 transaction records** across **5,000 customers** into real-time, interactive strategic intelligence.

The report bridges financial reconciliation, customer retention diagnostics, product portfolio profitability, and logistics SLA monitoring, enabling decision-makers to identify margin leakage, optimize discount policies, and capitalize on high-growth regional corridors.

### 🌟 Key Business Highlights at a Glance
| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Recognized Net Sales** | **₹461.26 Cr** | Excludes cancelled and returned merchandise |
| **Gross Booked Sales** | **₹495.94 Cr** | Total revenue generated across all channels |
| **Gross Margin / Total Profit**| **₹132.62 Cr** | **28.8%** Net Operating Margin |
| **Total Transactions** | **60,000** | Full scale omnichannel transaction volume |
| **Total Customer Base** | **5,000** | High-value repeat buyer base (**11.05 orders/customer**) |
| **Order Delivery Rate** | **78.05%** | **46,828** orders successfully fulfilled |
| **Order Cancellation & Return Rate** | **4.91% & 4.00%** | Unrecognized revenue mitigated at **₹41.98 Cr** |
| **Average Delivery Turnaround** | **3.99 Days** | Consistent pan-India logistics fulfillment SLA |

---

## 🏗️ Data Architecture & Star Schema

The analytics pipeline is modeled using an optimized **Star Schema** with bi-directional filter considerations in Power BI to ensure sub-second report interactivity and strict separation of facts and dimensions.

```
       +-------------------------+
       |     Dim_Customers       |
       |-------------------------|
       | CustomerID (PK)         |
       | CustomerName, Age       |
       | Gender, Segment         |
       | City, State, Region     |
       +------------+------------+
                    | 1
                    |
                    | *
       +------------+------------+            +-------------------------+
       |       Fact_Sales        | *        1 |      Dim_Products       |
       |-------------------------+------------+-------------------------|
       | OrderID (PK)            |            | ProductID (PK)          |
       | OrderDate (FK)          |            | ProductName, Brand      |
       | CustomerID (FK)         |            | Category, SubCategory   |
       | ProductID (FK)          |            | UnitCost, UnitPrice     |
       | Quantity, GrossSales    |            | Supplier                |
       | DiscountPct, NetSales   |            +-------------------------+
       | Profit, PaymentMethod   |
       | SalesChannel, Status    |
       | ShipDays                |
       +------------+------------+
                    | *
                    |
                    | 1
       +------------+------------+
       |        Dim_Date         |
       |-------------------------|
       | DateKey (PK)            |
       | Year, FinancialYear     |
       | Quarter, Month, MoM     |
       +-------------------------+
```

### ETL & Data Transformation (Power Query)
- **Revenue Recognition Logic**: Filtered and categorized recognized revenue vs. contingent/lost revenue based on transaction status (`Delivered`, `Shipped`, `Processing`, `Cancelled`, `Returned`).
- **Financial Year Formulation**: Generated Indian Financial Year flags (`FY22-23` through `FY26-27`) aligned with corporate fiscal planning.
- **Discount Band Categorization**: Created binned buckets (`0%`, `1-5%`, `6-10%`, `11-15%`, `16-25%`) to evaluate margin degradation.
- **Data Quality & Cleansing**: Handled null values, validated data types, and enriched geographic mapping across all Indian states and Tier 1/2 cities.

---

## 🖥️ Dashboard Page-by-Page Deep Dive

---

### Page 1: 🏛️ Executive Overview
> **Strategic Focus**: High-level C-Suite scorecard monitoring consolidated business health, multi-channel contribution, and top-tier revenue drivers.

![Executive Overview](Images/Screenshot%202026-11-30%20112131.png)

#### Core Visualizations & Strategic Takeaways:
- **Financial KPI Cards**: Highlights **₹461.26 Cr Net Sales**, **₹132.62 Cr Profit**, **28.8% Margin**, and **+1.3% YTD growth**.
- **Sales & Profit Trajectory**: Monthly trend lines demonstrate resilient sales volumes (~₹100M/month baseline) with strong margin protection.
- **Sales Channel Contribution**: Digital channels drive majority volume: **Website (32.19%)** and **Mobile App (28.03%)**, followed by **Marketplace (24.79%)** and **Retail Store (14.99%)**.
- **Order Status Breakdown**: 78.05% Delivered, 10.04% Processing, 4.91% Cancelled, 4.00% Returned.
- **Top 5 Revenue Drivers**: Led by high-ticket items like *BlueOrbit Mixer Grinder*, *NovaTech Dumbbell Set*, and *Vivid Smartphone*.

---

### Page 2: 📈 Sales Performance & Discount Governance
> **Strategic Focus**: In-depth revenue trajectory analysis, YoY/MoM comparative performance, payment gateway adoption, and margin erosion due to heavy discounting.

![Sales Performance](Images/Screenshot%202026-11-30%20112342.png)

#### Core Visualizations & Strategic Takeaways:
- **Discount Margin Elasticity**:
  - `0% Discount`: Yields **~32% Profit Margin**.
  - `1-5% Discount`: Healthy margin retention at **~30%**.
  - `16-25% Discount`: Steep margin collapse down to **~12%**.
  - *Recommendation*: Restrict discounts >10% to clearance items or high-margin private labels.
- **Payment Gateway Analysis**: **UPI** dominates digital payment preferences (**>₹1.8bn Net Sales**), followed by Credit Cards, Debit Cards, and Net Banking. Cash and Wallets show the lowest adoption.
- **Financial Year Growth**: Stable expansion from FY22-23 into FY25-26 with steady quarter-on-quarter volumes across all four quarters.

---

### Page 3: 👥 Customer Analytics & Cohort Segmentation
> **Strategic Focus**: Customer acquisition velocity, demographic distribution, customer lifetime value (CLV), and geographic penetration.

![Customer Analytics](Images/Screenshot%202026-11-30%20112356.png)

#### Core Visualizations & Strategic Takeaways:
- **Customer Loyalty & Stickiness**: **100% Repeat Customer Rate** with an average of **11.05 orders per customer** and **₹9,22,527 Average Revenue per Customer**.
- **Segment Contribution**:
  - **Consumer**: Generates **67.07%** of enterprise revenue.
  - **Corporate**: Accounts for **18.76%** of sales.
  - **Small Business**: Represents **14.17%** of sales.
- **Geographic Treemap**: Highest customer concentration in **West Bengal**, followed by **Maharashtra**, **Tamil Nadu**, **Delhi**, **Assam**, and **Bihar**.
- **Age Demographic Parity**: Revenue contribution across age brackets (18-24, 25-34, 35-44, 45-54, 55-64, 65+) remains exceptionally balanced (~₹0.9M - ₹1.0M/customer), proving broad cross-generational product appeal.

---

### Page 4: 📦 Product & Category Diagnostics
> **Strategic Focus**: Portfolio analysis, SKU profitability, category volume mix, and identifying underperforming products.

![Product & Category](Images/Screenshot%202026-11-30%20112417.png)

#### Core Visualizations & Strategic Takeaways:
- **Category Leaderboard**: **Sports** stands as the #1 category by total sales volume, followed by **Electronics**, **Home & Kitchen**, **Office Supplies**, **Furniture**, and **Fashion**.
- **Profitability Benchmark**: Sports and Electronics maintain top profit margins (~30-32%), while Furniture and Fashion experience tighter margins due to higher discounting and logistics overhead.
- **Sub-Category Champions**: Dumbbells, Headphones, Yoga Mats, Smartwatches, and Desk Organizers drive maximum transactional frequency.
- **Top 10 Product Profitability Matrix**: Products like *BlueOrbit Mixer Grinder 090* deliver an outstanding **41.7% margin** (₹88.89 Lakhs profit), while *NovaTech Dumbbell Set* delivers **41.4% margin** (₹85.08 Lakhs profit).

---

### Page 5: 🚚 Regional Operations & Supply Chain Fulfillment
> **Strategic Focus**: Geographic fulfillment logistics, SLA monitoring, regional cancellation/return vulnerability, and working capital leakage.

![Regional and Operations](Images/Screenshot%202026-11-30%20112434.png)

#### Core Visualizations & Strategic Takeaways:
- **Regional Disparity**: **East Region** dominates total net sales (**>₹2.0bn**), generating over **₹600M in Net Profit**, outperforming South, West, North, and Central regions combined.
- **Fulfillment SLA**: Average delivery turnaround time is controlled at **3.99 Days**, with delivery cycles uniformly spread across 1 to 7 days.
- **Operational Risk Management**:
  - **Delivered Orders**: 46,828 units.
  - **Cancellation Rate**: 4.9% (Highest in Central and North regions).
  - **Return Rate**: 3.0% (Stable across all geographies).
  - **Booked Gross Not Recognised**: **₹41.98 Cr** locked in cancelled, returned, or pipeline shipments.
- **Top Performing Cities**: *Siliguri, Chennai, New Delhi, Guwahati, Bhubaneswar, and Lucknow*.

---

### Page 6: 🔍 Transaction Ledger & Granular Audit
> **Strategic Focus**: Line-item financial audit, individual order verification, and multi-dimensional slicer drill-through.

![Transaction Detail](Images/Screenshot%202026-11-30%20112446.png)

#### Core Visualizations & Strategic Takeaways:
- **Full Operational Audit Trail**: Detailed record-level tracking containing `OrderID`, `OrderDate`, `CustomerName`, `ProductName`, `Category`, `Quantity`, `GrossSales`, `DiscountAmount`, `NetSales`, `Profit`, `PaymentMethod`, and `OrderStatus`.
- **Interactive Multi-Slicer Header**: Dynamic cross-filtering by Date Range, Product Category, Order Status, Sales Channel, and Order ID for instant operational dispute resolution and audit compliance.

---

## 📐 Key DAX Measures Implemented

```dax
// 1. Total Recognised Net Sales (Excluding Cancellations and Returns)
Total Net Sales = 
CALCULATE(
    SUM(Fact_Sales[NetSales]),
    Fact_Sales[OrderStatus] IN {"Delivered", "Shipped", "Processing"}
)

// 2. Total Recognised Profit
Total Profit = 
CALCULATE(
    SUM(Fact_Sales[Profit]),
    Fact_Sales[OrderStatus] IN {"Delivered", "Shipped", "Processing"}
)

// 3. Profit Margin Percentage
Profit Margin % = 
DIVIDE([Total Profit], [Total Net Sales], 0)

// 4. Year-over-Year (YoY) Sales Growth
YoY Sales Growth % = 
VAR PreviousYearSales = CALCULATE([Total Net Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))
RETURN
DIVIDE([Total Net Sales] - PreviousYearSales, PreviousYearSales, 0)

// 5. Overall Discount Rate %
Discount Rate % = 
DIVIDE(
    SUM(Fact_Sales[DiscountAmount]), 
    SUM(Fact_Sales[GrossSales]), 
    0
)

// 6. Repeat Customer Rate %
Repeat Customer Rate % = 
VAR RepeatCustomers = 
    COUNTROWS(
        FILTER(
            VALUES(Fact_Sales[CustomerID]),
            CALCULATE(COUNTROWS(Fact_Sales)) > 1
        )
    )
VAR TotalCustomers = DISTINCTCOUNT(Fact_Sales[CustomerID])
RETURN
DIVIDE(RepeatCustomers, TotalCustomers, 0)

// 7. Average Fulfillment Turnaround (Days)
Avg Delivery Days = 
AVERAGEX(
    FILTER(Fact_Sales, Fact_Sales[OrderStatus] = "Delivered"),
    Fact_Sales[ShipDays]
)
```

---

## 💡 Strategic Business Recommendations

1. **Tighten Discounting Thresholds**:
   - Data indicates that profit margin drops from **32% to 12%** when discounts exceed 15%. Enforce an automated approval workflow in the ERP for promotions exceeding 10%.
2. **Capitalize on Eastern Regional Dominance**:
   - With East India accounting for over 45% of net revenues, establish a dedicated regional fulfillment hub in **Kolkata / Siliguri** to reduce delivery times from 4 days to under 48 hours.
3. **App & Website Native Loyalty Expansion**:
   - Digital channels (Website + App) generate **>60%** of total turnover. Launching an omnichannel loyalty program for the **Consumer Segment (67% share)** will maximize customer lifetime value.
4. **Targeted Return Rate Mitigation in Central Region**:
   - Central and North zones show higher cancellation rates (~5.2%). Implement automated address validation, real-time OTP verification, and proactive delivery updates to bring cancellations below 3%.

---

## 🛠️ Tech Stack & Skills Demonstrated

- **Business Intelligence Tool**: Microsoft Power BI Desktop (Latest 2026 release)
- **Data Modeling**: Star Schema, Dimensional Modeling, Relationship Cardinality & Cross-filtering
- **Formulas & Calculations**: Advanced DAX (Time Intelligence, Iterators, Conditional Aggregations)
- **Data Transformation**: Power Query (M Language), Data Type Normalization, Custom Conditional Columns
- **UI/UX Design**: Modern Dark Theme, Responsive Slicers, Synchronized Page Navigation, Tooltips & KPI Tiles
- **Data Source**: Microsoft Excel (`Retail_Sales_Dataset.xlsx` - 60,000 rows)

---

## 📂 Repository Structure

```text
Sprint1 Project/
│
├── Data/
│   └── Retail_Sales_Dataset.xlsx             # Complete source data (Sales, Customers, Products)
│
├── Images/
│   ├── Screenshot 2026-11-30 112131.png      # 01 - Executive Overview
│   ├── Screenshot 2026-11-30 112342.png      # 02 - Sales Performance
│   ├── Screenshot 2026-11-30 112356.png      # 03 - Customer Analytics
│   ├── Screenshot 2026-11-30 112417.png      # 04 - Product & Category
│   ├── Screenshot 2026-11-30 112434.png      # 05 - Regional & Operational
│   └── Screenshot 2026-11-30 112446.png      # 06 - Transaction Detail
│
├── Retail_Sales_Analytics_dashboard.pbix     # Interactive Power BI Report File
└── README.md                                 # Project Documentation & Business Insights
```

---

## 🚀 How to Explore the Power BI Report

1. Clone or download this repository to your local machine.
2. Ensure you have **Microsoft Power BI Desktop** installed.
3. Open `Retail_Sales_Analytics_dashboard.pbix`.
4. Use the custom navigation bar at the top (`Overview`, `Sales`, `Customers`, `Products`, `Regional & Ops`, `Transactions`) to explore the interactive dashboards.
5. Apply slicers (Date range, Region, Category, Sales Channel) to dynamically filter metrics.
