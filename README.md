# 📊 Retail Sales & Profit Performance Dashboard (2021–2024)

 Retail Sales & Profit Performance Dashboard (2021–2024)

##  Project Overview
Delivered an end-to-end, interactive executive dashboard built in **Microsoft Excel** for a retail client to analyze **4 years of multi-state transaction records (2021–2024)** totaling **$1,928,888 in Total Sales** and **$247,961 in Total Profit**. 

As a **Freelance Data Analyst**, my goal was to transform raw, fragmented sales logs into a centralized, self-service reporting system. This solution enables client leadership to dynamically evaluate product-line profitability, seasonal demand cycles, regional revenue share, and top-performing customer accounts without manual spreadsheet work.

---

## 🛠️ Tech Stack & Analytical Approach
* **Microsoft Excel:** Core BI and analytical environment used for data cleaning, modeling, KPI calculation, and executive dashboard design.
* **Data Modeling & Formulas:** Built structured PivotTables combined with dynamic formulas (`SUMIFS`, `COUNTIFS`, `XLOOKUP` / `INDEX-MATCH`) to automate KPI cards and top-N customer rankings.
* **Interactive Controls:** Configured multi-dimensional **Slicers** linked across multiple PivotTables for instant cross-filtering by Category, Year, and Month.
* **Data Visualization:** Designed custom Funnel, Clustered Column, Horizontal Bar, Donut, and **Bing Maps** geospatial charts following a clean, executive color hierarchy.

---

## 📂 Data Source & Preparation
* **Data Source:** Client retail sales and order fulfillment records (2021–2024), provided in raw CSV/Excel format and **anonymized for confidentiality** before public portfolio publication.
* **Data Cleaning & Transformation:**
  1. Audited raw transactional logs to resolve missing entries, duplicate Order IDs, and inconsistent date/currency formats.
  2. Engineered **Year** and **Month** helper fields to support multi-year trend analysis and monthly seasonality slicing.
  3. Standardized product hierarchy across **3 core categories** (*Furniture, Office Supplies, Technology*) and **17 sub-categories**, along with US state-level geographic mapping.

---

## 🎯 Business Problem & Project Objective
* **Business Problem:** The client was tracking sales across static spreadsheets and lacked visibility into why high-revenue product lines were failing to translate into net profit. Management needed a single-screen tool to separate top-line revenue drivers from actual profit contributors.
* **Project Objective:** Deliver an automated, one-page Excel dashboard capable of answering four key stakeholder questions:
  1. *Which product categories and sub-categories generate the highest net profit versus raw sales?*
  2. *How do revenue and active customer counts fluctuate across months and years?*
  3. *Who are the top profit-generating customers requiring retention focus?*
  4. *Which geographic regions contribute the largest share of revenue?*

---

## 🔍 Walkthrough of Key Visuals
* **Interactive Slicers (Left Panel):** Allows stakeholders to filter the entire dashboard dynamically by **Category** (*Furniture, Office Supplies, Technology*), **Year** (*2021–2024*), and **Month** (*Jan–Dec*).
* **Executive KPI Cards:** Displays headline performance at a glance—**Total Sales ($19,28,888)** and **Total Profit ($2,47,961)** (~12.85% overall profit margin).
* **Profit by Year (Clustered Column Chart):** Compares annual profitability across the three primary categories from 2021 through 2024.
* **Sales by Category (Funnel Chart):** Ranks all 17 product sub-categories from highest revenue (*Phones: $279,464*; *Chairs: $277,059*) down to lowest (*Fasteners*).
* **Top 5 Customers by Profit (Horizontal Bar Chart):** Pinpoints the highest-value customer accounts, led by *Tamara Chand ($8,981)* and *Raymond Buch ($6,939)*.
* **Customer Count (Donut Chart):** Tracks year-over-year active customer engagement: **513** (2021), **595** (2022), **638** (2023), and **573** (2024).
* **Sales by State (Filled Map):** Visualizes state-by-state revenue concentration across the US (peaking at **$390,146**).
* **Sales by Month (Column Chart):** Highlights monthly revenue seasonality across the 12-month calendar cycle.

---

## 💡 Key Insights & Business Recommendations Delivered to Client
1. **High Revenue vs. Low Margin Gap (Furniture Category):**
   * *Finding:* Although **Chairs ($277K)** and **Tables ($167K)** ranked among the top 5 sub-categories in sales, **Furniture** produced the lowest annual profit every year—dropping to **$2,447 in 2024** compared to **$27,091** for Technology.
   * *Recommendation:* Advised the client to audit heavy discounting and freight costs on bulky Furniture orders to restore healthy profit margins.
2. **Q4 Revenue Surge vs. Q1 Slowdown:**
   * *Finding:* Monthly revenue peaked in **November ($234K)** and **December ($241K)**—nearly **4x higher** than the February low (**$60K**).
   * *Recommendation:* Recommended scaling inventory procurement ahead of Q4 peak demand and introducing targeted Q1 promotions to stabilize off-season cash flow.
3. **Customer Retention & VIP Focus:**
   * *Finding:* Active customer count peaked in **2023 (638)** before declining by ~10% in **2024 (573)**, while the top 5 accounts alone contributed over **$30,400 in net profit**.
   * *Recommendation:* Proposed a dedicated loyalty program for top-tier buyers alongside a re-engagement campaign for inactive 2023 customers.
     See what the dashboard looks like-https://github.com/Arsh7983/dashboard-/blob/main/Retail%20Sales%20%26%20Profit%20Performance%20Dashboard.png
     
