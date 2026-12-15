# Meridian Corporate Finance Dashboard
### Corporate Banking | Financial Performance | Profitability & Risk Analytics
<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/b53d8b45-e36a-471a-97b9-a0f8e4611d7b" />
<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/896d14d0-bc50-4dd6-9736-89277dc439fb" />
<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/a88c3933-b460-4658-894a-bde3437e53bf" />

![Power Query](https://img.shields.io/badge/POWER_QUERY-ETL-5A3E85?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/DATA_MODELING-Star_Schema-0078D4?style=for-the-badge)


---




---

## ◈ OVERVIEW

The **Meridian Corporate Finance Dashboard** is an interactive financial analytics solution developed using Microsoft Power BI to monitor and analyze corporate banking performance.

The dashboard provides insights into financial performance, profitability, loan portfolio growth, interest income, funding costs, credit risk, facility utilization, and client-level financial activities.

It leverages DAX measures, time intelligence, data modelling, and interactive visualizations to transform financial data into meaningful business insights.

**Project Focus:** Corporate Banking & Financial Performance Analytics

---

## ⌖ BUSINESS OBJECTIVES

The primary objectives of this project are:

- Monitor overall corporate banking financial performance.
- Analyze loan book growth and lending performance.
- Evaluate interest income, interest expenses, and net interest income.
- Track profitability through operating income, expenses, and net profit.
- Monitor overdue loans and Days Past Due (DPD).
- Identify high-risk credit exposure and performing loan portfolios.
- Analyze client-level financial performance.
- Monitor facility limits and utilization.
- Compare current financial performance with previous periods.
- Support data-driven financial and risk management decisions.

---

## ▦ KEY PERFORMANCE INDICATORS (KPIs)

The dashboard tracks important corporate banking and financial performance indicators.

| Category | Key Performance Indicators |
|---|---|
| Financial Performance | Interest Income, Interest Expense, Net Interest Income |
| Profitability | Fee Income, Operating Income, Operating Expense, Net Profit |
| Loan Portfolio | Loan Book, Performing Loan Book |
| Risk Analytics | High-Risk Exposure, Total Risk Exposure |
| Credit Monitoring | Overdue Principal, 30+ DPD, 90+ DPD, Average DPD |
| Lending Performance | Cost of Funds, Net Interest Margin, Yield on Advances |
| Facility Monitoring | Available Limit, Facility Utilization |

---

## ▥ DASHBOARD MODULES

### 1. Profitability Dashboard

Provides insights into corporate banking profitability and financial performance.

- Monitor Interest Income and Interest Expense.
- Calculate Net Interest Income (NII).
- Analyze Fee Income and Operating Income.
- Track Operating Expenses and Net Profit.
- Evaluate profitability trends.
- Compare financial performance across reporting periods.

![Profitability Dashboard](datasets/Dashboard_Images/Profitability.png)

### 2. Facility Details Dashboard

Provides detailed insights into corporate banking facilities and loan exposure.

- Analyze facility-level financial details.
- Monitor Total Facility Limit and Available Limit.
- Evaluate Facility Utilization.
- Track loan exposure and outstanding balances.
- Monitor credit risk and overdue exposure.
- Analyze facility-level financial performance.

![Facility Details Dashboard](datasets/Dashboard_Images/Facility_details.png)


### 3. Client Summary Dashboard

Provides a consolidated view of client-level financial performance and banking relationships.

- Analyze individual client financial performance.
- Monitor client-level loan exposure.
- Track Interest Income and Fee Income.
- Evaluate client-level risk exposure.
- Analyze financial performance and portfolio insights.
- Support client-level business decisions.


![Client Summary Dashboard](datasets/Dashboard_Images/Client_details.png)

---

## ▧ DASHBOARD PREVIEW

The Meridian Corporate Finance Dashboard consists of three interactive dashboard pages designed to provide comprehensive insights into corporate banking operations.

### 1. Profitability Dashboard

Focuses on financial performance, income generation, and profitability analysis.

**Key Insights:**
- Interest Income and Interest Expense.
- Net Interest Income (NII).
- Fee Income and Operating Income.
- Operating Expenses and Net Profit.
- Profitability trends and period-based comparisons.

![Profitability Dashboard](Dashboard_screenshots/dashboard_1.png)

### 2. Facility Details Dashboard

Provides a detailed overview of corporate banking facilities and their utilization.

**Key Insights:**
- Facility-level financial details.
- Total Facility Limit and Available Limit.
- Facility Utilization.
- Loan Exposure and Outstanding Balances.
- Credit Risk and Overdue Monitoring.

![Facility Details Dashboard](Dashboard_screenshots/dashboard_2.png)

### 3. Client Summary Dashboard

Provides a consolidated overview of client-level financial performance and banking relationships.

**Key Insights:**
- Client-wise financial summaries.
- Loan Book and Outstanding Exposure.
- Interest Income and Fee Income.
- Client-level Risk Exposure.
- Financial Performance and Portfolio Insights.

![Client Summary Dashboard](Dashboard_screenshots/dashboard_3.png)

---

## ƒ DAX & MEASURES

The project implements **43 DAX measures**, organized into five categories for better calculation management and reusability.

| Measure Category | Count |
|---|---:|
| Base Measures | 8 |
| Chart Measures | 11 |
| Color Measures | 4 |
| KPI Measures | 12 |
| Table Measures | 8 |
| **Total** | **43** |

### Key DAX Implementations

- Financial calculations: Interest Income, Interest Expense, Fee Income, NII and Net Profit.
- Loan Book calculations using snapshot-based logic.
- Credit risk calculations: High-Risk Exposure, Total Risk Exposure and Overdue Principal.
- Delinquency calculations: 30+ DPD, 90+ DPD and Average DPD.
- Profitability metrics: Cost of Funds, NIM and Yield on Advances.
- Previous-month benchmark calculations.
- Dynamic KPI and chart calculations.
- Conditional formatting using DAX-based color measures.
- Client-level status and selection calculations.

### Advanced DAX Concepts

- CALCULATE()
- SUM()
- DIVIDE()
- SELECTEDVALUE()
- SWITCH()
- IF()
- EOMONTH()
- DATESMTD()
- DATESQTD()
- SELECTEDMEASURE()
- Time Intelligence
- Calculation Groups
- Dynamic Formatting
- Context Transition
- Filter Context

---

## ⌘ DATA MODELLING

The project follows a structured data modelling approach to support accurate financial calculations and reporting.

### Data Model Components

**Fact Table:**
- Fact_Banking_Monthly

**Dimension Tables:**
- Dim_Branch
- Dim_Client
- Dim_date
- Dim_Product

**Others:**
- Z_Measures
- Proftiability_bridge


### Data Modelling Implementation

- Created relationships between fact and dimension tables.
- Implemented date-based financial analysis.
- Used reusable DAX measures.
- Applied snapshot-based logic for Loan Book calculations.
- Used previous-month benchmarks for financial comparisons.
- Separated flow-based metrics and snapshot-based metrics.

---

## ⚙ TECHNOLOGY STACK

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard Development & Visualization |
| Power Query | Data Transformation & Preparation |
| DAX | Financial Calculations & KPI Development |
| Data Modelling | Fact and Dimension Table Relationships |
| Excel | Financial Data Source |
| Calculation Groups | Dynamic Period-Based Analysis |

---

## ⟳ PROJECT WORKFLOW

1. **Data Preparation:** Import and prepare financial data.
2. **Data Transformation:** Clean and structure data using Power Query.
3. **Data Modelling:** Create fact and dimension tables with appropriate relationships.
4. **DAX Development:** Develop reusable financial measures and KPIs.
5. **Time Intelligence:** Implement period-based financial analysis and benchmarks.
6. **Dashboard Development:** Create interactive financial dashboards.
7. **Business Analysis:** Analyze profitability, facility utilization, client performance, and credit risk.

---

## ◉ BUSINESS VALUE

The Meridian Corporate Finance Dashboard helps financial organizations to:

- Improve financial performance monitoring.
- Evaluate corporate banking profitability.
- Monitor loan portfolio quality and growth.
- Identify potential credit risk and overdue exposures.
- Understand interest income and funding costs.
- Improve facility utilization monitoring.
- Gain better client-level financial visibility.
- Support financial planning and management decisions.

---

## ⌁ REPOSITORY STRUCTURE

```text
Meridian-Corporate-Finance-Dashboard/
│
├──dashboard/
│   └── Corporate_Financial_Dashboard.pbix
│
├── datasets/
│   ├── Dashboard_Images
│   ├── Icons
│   └── DAX_Description.docx
|   └── Meridian_Corporate_Bank_2025.xlsx
|   └── Meridian_Corporate_Bank_Simple.pptx
│   └── project_description.docx
|   └── Smart_Insights.txt
|
└── README.md
```

---

## ◈ AUTHOR

**Anubhav Pathak**

Data Analyst | Aspiring Data Engineer

**Technical Interests:** Data Analytics | Business Intelligence | Financial Analytics | Data Engineering

**GitHub:** [actionxbar-14](https://github.com/actionxbar-14)

**LinkedIn:** Add your LinkedIn profile URL here.

---

*Developed as a Business Intelligence project to transform corporate banking financial data into actionable business insights using Microsoft Power BI.*
