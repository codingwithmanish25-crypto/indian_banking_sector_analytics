# 🏦 Indian Banking Sector Analytics (Excel Dashboard)

An exploratory data analysis (EDA) and interactive dashboard project built in **Microsoft Excel** using the **Indian Banking Sector Analytics** dataset (`indian_banking_sector_analytics_1m.csv`).

---

## 📁 Project Structure

```text
indian-banking-sector-excel-analytics/
├── README.md
├── assets/
│   ├── dashboard.png        # Final visual dashboard screenshot (Sheet1)
│   ├── analysis_tables.png  # Summary pivot/formula tables (City_mapping)
│   └── raw_data_sample.png  # Raw dataset preview
└── excel/
    └── indian_banking_sector_analytics_1m.xlsx
```

> **Note:** The full raw CSV file (\~222 MB, 1M rows) is excluded from this repository due to GitHub file size limits. This repository showcases the aggregated analysis tables, formulas, and visual dashboard.

---

## 📊 Dashboard Preview

![Banking Sector Dashboard](assets/dashboard.png)

---

## 🔍 Key Business Questions & Findings

Below are the core analytical questions solved in this workbook (`City_mapping` & `Sheet1` tabs):

### 1. Public vs. Private Sector Accounts & Weighted Average Balance

| Bank Name | Sector | Total Accounts | Avg. Monthly Balance (INR) |
| :--- | :--- | :---: | :---: |
| State Bank of India (SBI) | Public | 300,080 | ₹36,479.30 |
| Punjab National Bank (PNB) | Public | 79,797 | ₹36,465.73 |
| HDFC Bank | Private | 219,938 | ₹36,522.86 |
| ICICI Bank | Private | 160,253 | ₹36,333.59 |
| Axis Bank | Private | 100,104 | ₹36,400.20 |

* **Total Accounts:** Private Sector (`480,295`) holds more active retail accounts than Public Sector (`379,877`) among the top 5 banks.
* **Weighted Avg Balance:** Public Sector (`₹36,476.45`) vs. Private Sector (`₹36,434.15`) — a difference of **`-₹42.31`**.

---

### 2. Digital Adoption Rate by Age Group

| Age Group | Total Customers | Digital-First Users | Adoption Rate |
| :---: | :---: | :---: | :---: |
| 18–25 | 153,580 | 136,914 | **89.15%** |
| 26–35 | 192,386 | 171,070 | **88.92%** |
| 36–45 | 192,367 | 171,073 | **88.93%** |
| 46–60 | 288,554 | 256,387 | **88.85%** |
| 60+ | 173,113 | 154,014 | **88.97%** |

* Digital-first adoption is remarkably consistent (\~88.8%–89.2%) across all age cohorts.

---

### 3. Channel Preferences: Gen Z (`18–25`) vs. Senior Citizens (`60+`)

| Age Group | Branch Visits | Mobile Banking | Branch % | Mobile % |
| :---: | :---: | :---: | :---: | :---: |
| **18–25** | 10,530 | 64,583 | 14.02% | **85.98%** |
| **60+** | 12,231 | 72,896 | 14.37% | **85.63%** |

* Both cohorts strongly favor mobile banking apps (\~86%) over physical branch visits (\~14%).

---

### 4. Customer Satisfaction (CSAT) & Net Promoter Score (NPS) by Bank

| Bank Name | Avg. CSAT | Avg. NPS |
| :--- | :---: | :---: |
| **Paytm Payments Bank** | **3.718** | 4.997 |
| Axis Bank | 3.715 | 4.978 |
| Bank of Baroda | 3.714 | 4.998 |
| Federal Bank | 3.714 | **5.013** |
| ICICI Bank | 3.712 | 5.006 |
| State Bank of India (SBI) | 3.709 | 4.999 |
| IndusInd Bank | 3.709 | 4.989 |
| Kotak Mahindra Bank | 3.708 | 5.000 |
| HDFC Bank | 3.707 | 5.002 |
| Punjab National Bank (PNB) | 3.706 | 4.996 |

---

### 5. Account Type Distribution (Aggregate Average Monthly Balance)

* **Savings Account:** ₹36,565.29 *(Highest)*
* **Current Account:** ₹36,446.88
* **Salary Account:** ₹36,372.09

---

### 6. Geographic Deposit Concentration (Metro Cities)

| Metro / City | Avg. Deposit Balance (INR) |
| :--- | :---: |
| **Delhi** | **₹36,774.41** |
| Dwarka | ₹36,636.36 |
| Mumbai | ₹36,554.47 |
| Chennai | ₹36,542.92 |
| Bengaluru | ₹36,477.49 |
| Ahmedabad | ₹36,459.31 |
| Kolkata | ₹36,292.05 |
| Pune | ₹36,040.24 |
| Hyderabad | ₹36,027.21 |

---

### 7. Primary Customer Grievances Impact

| Primary Pain Point | Avg. NPS | Avg. CSAT |
| :--- | :---: | :---: |
| Branch Queues & Bureaucracy | 5.000 | 3.710 |
| Poor Customer Support / Long Wait | 4.999 | 3.708 |
| Hidden Charges & Penalties | 4.997 | 3.711 |
| Server Outage / App Glitches | 4.994 | 3.709 |

---

## 🛠️ Tools & Excel Skills Used

* **Excel Formulas:** `SUMIFS`, `AVERAGEIFS`, `COUNTIFS`, Weighted Averages, Percentage Share calculations.
* **Data Visualization:** Clustered Bar/Column Charts, Horizontal Bar Charts, 3D Pie Charts, Doughnut Charts, Custom Canvas Styling.
* **Workbook Organization:** Separate tabs for raw data (`indian_banking_sector_analytics`), summary analysis (`City_mapping`), and executive visuals (`Sheet1`).

---

## 🚀 Future Scope (Remaining Questions)

* Churn risk hotspots (`is_churn_risk == True`) by bank and digital channel.
* Account tenure loyalty (`account_age_years > 5`) vs. newly onboarded accounts.
* Gender-based financial inclusion & credit/overdraft cross-sell rates.
* Temporal account opening trends (Jan 2024 – late 2026).

---

*Built as a Data Analytics portfolio practice project.*