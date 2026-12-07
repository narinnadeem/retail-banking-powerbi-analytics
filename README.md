# Pakistan Retail Banking Performance & Risk Analytics (Power BI)

An end-to-end Business Intelligence project built in **Microsoft Power BI Desktop** using Power Query (M), star-schema / fact-constellation data modeling, and custom DAX measures to analyze deposit liquidity, channel monetization, and operational fraud/decline risk across Pakistan's retail banking network.

---

## 📊 Dashboard Preview

![Unfiltered Executive Overview](screenshots/03_unfiltered_dashboard.png)

---

## 🎯 Business Problem
Retail banking management lacks a unified view of how daily customer transactions impact deposit liquidity, fee yield, and fraud or decline rates across channels and regions. Relying on raw transaction logs distorts semi-additive month-end balances and hides high-risk channels behind aggregate totals, delaying targeted operational action.

---

## 🗂️ Data Model (Fact Constellation / Galaxy Schema)
To eliminate flat-table redundancy and support multi-grain analysis, the warehouse is modeled as a **Fact Constellation** with active single-direction `1:*` relationships and hidden surrogate foreign keys:

* **Fact Tables:**
  * `FactBankTransaction` *(Transactional Grain)* — Individual bank transactions with engineered facts (`NetFlowPKR`, `OpeningBalancePKR`, `PostedAmountPKR`, `DeclinedAmountPKR`, `OriginalAmountUSD`, `FraudReviewCount`, `ReversalCount`).
  * `AccountMonthlySnapshot` *(Periodic Snapshot Grain)* — Monthly account-level aggregations (`TxnCount`, `MonthCreditsPKR`, `MonthDebitsPKR`, `MonthFeesPKR`, `ClosingBalancePKR`).
* **Conformed & Normalized Dimensions:**
  * `DimDate` *(Official Date Table)* — Calendar hierarchy with `MonthName` sorted chronologically by `MonthNumber`.
  * `DimCustomer` — Customer demographics, segments, and risk tiers (`High`, `Medium`, `Low`).
  * `DimAccount` — Account types (`Business Current`, `Savings`, `Current`, `Fixed Deposit`) and statuses.
  * `Dim_Branch` — Normalized geographic hierarchy (`BranchCode`, `BranchName`, `BranchCity`, `BranchProvince`, `BranchRegion`).
  * `DimTransactionProfile` *(Junk Dimension)* — Consolidated channels (`Branch`, `Web`, `Mobile App`, `ATM`, `Automated`, `POS`), transaction statuses, and flags.

![Data Model View](screenshots/01_data_model_view.png)

---

## 🧮 Key DAX Measures
* **Cash Flow & Volume:** `Transaction Count`, `Total Credits` (620M PKR), `Total Debits` (360M PKR), `Total Fees`, `Net Flow`, `Avg Transaction`, `Active Customers`
* **Time Intelligence & Semi-Additive Balance:**
  * `Closing Balance` (`88M PKR`) — Evaluated using `LASTDATE(DimDate[CalendarDate])` on `AccountMonthlySnapshot` to prevent summing balances across months.
  * `Credits MoM %` (`+10.48%`) — Month-over-month credit growth using `DATEADD`.
* **Efficiency & Risk Ratios:** `Fee Yield %`, `Decline Rate %` (`16%`), `Fraud Review Rate %` (`20%`)

---

## 🔍 Analytical Story & Key Findings

1. **Physical Branch Dominance vs. Fraud Exposure (`Channel = Branch`)**
   * Generates **244M PKR** in credits and **85M PKR** in closing balance (`+7.46%` MoM), led by Savings accounts (`30.07%`) and the South region (`63M` Net Flow), but carries an elevated **22% Fraud Rate** (`23%` in Medium Risk).
2. **POS Channel Fee Yield vs. Outflows & Risk (`Channel = POS`)**
   * Delivers the bank's highest **Fee Yield % (~0.75%)** on **26M PKR** in debits (`0` credits, net cash outflow across all regions) while exhibiting a **44% Fraud Rate** and **27% Decline Rate**.
3. **Metro Liquidity Engine (`City = Karachi`)**
   * Anchors the South region with **79M PKR** in credits, **34M PKR** in debits, **45M PKR** in Net Flow, and **+9.60% MoM** credit growth driven by Savings accounts.
4. **High-Risk Segment Stress at Year-End (`Risk Band = High` + `Month = December`)**
   * Demonstrates accurate semi-additive **Closing Balance (29M PKR)** at year-end close alongside a **-10.81% MoM** credit dip, net cash outflows in North (`-1.6M`), and a **25% Fraud Rate** on High-Risk Branch transactions.

---

## 📁 Repository Structure
```text
├── retail_dashboard.pbix                           # Power BI Desktop report & data model
├── Retail_Banking_BI_Narin_Nadeem_29167-v2.docx    # Project report & analytical story
├── screenshots/                                    # Model view & dashboard story snapshots
│   ├── 01_data_model_view.png
│   ├── 02_table_view_data_pane.png
│   ├── 03_unfiltered_dashboard.png
│   ├── 04_story_branch.png
│   ├── 05_story_pos.png
│   ├── 06_story_karachi.png
│   └── 07_story_high_risk_december.png
└── README.md
```

---

## 🚀 How to Run
1. Clone this repository or download `retail_dashboard.pbix`.
2. Open `retail_dashboard.pbix` in **Microsoft Power BI Desktop**.
3. Use the interactive left-hand slicers (**Transaction Channel**, **City**, **Risk Band**, and **Month**) or click **Clear all slicers** in the top-right header to explore the data.
