# Property and casualty (P&C) Claim insurance Analytics Project
<p align="center">
  <img src="assets/claimshield-logo.png" alt="ClaimShield Logo" width="180" />
</p>

<h1 align="center">ClaimShield — P&C Claims Intelligence</h1>

<p align="center">
  <strong>End-to-End Property & Casualty Insurance Analytics Dashboard in Power BI</strong>
</p>

---

## 📌 Project Overview
**ClaimShield** is a multi-page executive Power BI solution built for Property & Casualty (P&C) insurers to monitor underwriting margins, claims pipeline velocity, catastrophe exposure, and Special Investigations Unit (SIU) fraud referrals across **Auto**, **Homeowners**, **Commercial Property**, and **General Liability** lines.

---

## 📊 Dashboard Pages & Visual Previews

### 1. Underwriting Performance
* **Core KPIs:** Earned Premium (`$8.88M`), Total Incurred (`$6.55M`), Loss Ratio (`73.70%`), Underwriting Margin (`$2.34M`), and LAE Ratio (`0.05`) with Prior Year (`vs PY`) comparisons.
* **Key Visuals:** Monthly incurred & loss ratio trend, premium-to-margin waterfall, frequency vs. severity scatter plot by line, state-by-line loss ratio heatmap, and sales channel breakdown (Agent, Direct, Broker).

<p align="center">
  <img src="https://github.com/rahulrayDA/P-C-Claim-Insurance-Analytics-Project/blob/main/Underwritting.png?raw=true" alt="Underwriting Performance Dashboard" width="100%" />
</p>

---

### 2. Claims Pipeline & Operations
* **Core KPIs:** Claims Reported (`1K`), Open Claims (`105`), Avg Cycle Days (`49.70`), Open Over 90 Days (`32`), and Litigation Rate (`0.05`).
* **Key Visuals:** Claims reported vs. closed trend, claim lifecycle funnel (Reported → Closed → Closed Paid → Subrogated), open aging & cycle-time band distributions, adjuster workload scatter analysis, and litigation rate by line.

<p align="center">
  <img src="https://github.com/rahulrayDA/P-C-Claim-Insurance-Analytics-Project/blob/main/Claims%20Pipelines.png?raw=true" alt="Claims Pipeline Dashboard" width="100%" />
</p>

---

### 3. Catastrophe & Fraud Intelligence (`Cat & Fraud`)
* **Core KPIs:** Cat Incurred (`$1.54M`), Cat Claims (`220`), Large Losses (`30`), SIU Referral Rate (`0.04`), and Subrogation Recovery (`$49.26K`).
* **Key Visuals:** Daily loss spike timeline, incurred loss treemap by cause, named catastrophe tracker (*Hail Storm Orion*, *Winter Storm Atlas*) with severity per claim (`$5.87K`), quarterly payment lag matrix (`0-30` to `181+` days), large-loss watchlist, and SIU referral rate by cause.

<p align="center">
  <img src="https://github.com/rahulrayDA/P-C-Claim-Insurance-Analytics-Project/blob/main/Cards%20and%20Fraud.png?raw=true" alt="Catastrophe and Fraud Dashboard" width="100%" />
</p>

---

## 🛠️ Tools & Technical Highlights
* **BI & Visualization:** Power BI Desktop (Custom Dark UI Theme, Page Navigator, Conditional Formatting, Dynamic KPI Reference Labels)
* **Data Modeling:** Star schema (`fact_claim`, `dim_date`, `dim_policy`, `dim_cause`, `dim_cat_event`)
* **DAX:** Time-intelligence `vs PY` variance labels, dynamic cycle/payment lag banding, loss & LAE ratios, and severity calculations

---

## 📂 Repository Structure
```text
├── Underwritting.png
├── Claims Pipelines.png
├── Cards and Fraud.png
├── ClaimShield_PnC_Analytics.pbix
└── README.md
