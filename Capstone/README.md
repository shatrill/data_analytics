# 📊 NYS Hospital Inpatient Discharge — Sickle Cell Anemia (SPARCS 2010)
**Author:** shatrill aki | **Course:** Data Analytics Foundation (CompTIA Data+) | **Status:** 🟡 In Progress

## 📑 Table of Contents
1. [Project Overview & Business Problem](#1-project-overview--business-problem)
2. [Dataset Description & Data Dictionary](#2-dataset-description--data-dictionary)
3. [Key Business Questions](#3-key-business-questions)
4. [Capstone Progress Tracker](#4-capstone-progress-tracker)
5. [Tools & Technologies Used](#5-tools--technologies-used)
6. [Key Findings & Visuals](#6-key-findings--visuals)
7. [Executive Recommendations](#7-executive-recommendations)

## 1. Project Overview & Business Problem
This capstone project analyzes inpatient hospital discharges for **Sickle Cell Anemia** using the **2010 New York State Hospital Inpatient Discharge (SPARCS De-Identified)** dataset (`hospital-inpatient-discharges-sparcs-de-identified-2010-1.csv`) in `Capstone_EDA.ipynb`. After filtering the statewide dataset to `CCS Diagnosis Description == "SICKLE CELL ANEMIA"` (**9,308 discharges**), the analysis examines how emergency department utilization, hospital costs versus charges, and age-group severity shape resource demand. These findings help hospital operations leaders and care-coordination teams plan ED staffing buffers, identify pricing or reimbursement blind spots, and target age-specific care management.

## 2. Dataset Description & Data Dictionary
* **Source:** Kaggle via `kagglehub` (`thedevastator/2010-new-york-state-hospital-inpatient-discharge`) / NYS Health Data (Data.gov)
* **Subset Dimensions:** **9,308 rows × 10 columns** (filtered from 38-column statewide SPARCS file to `CCS Diagnosis Description == "SICKLE CELL ANEMIA"`)
* **Cleaning & Privacy Notes:** Dataset is fully de-identified (no PII exposed). `Length of Stay` is initially stored as `object` in pandas and must be converted to numeric before summary statistics and group comparisons. Check for missing values, zero/extreme values in `Total Costs` and `Total Charges`, and outlier stays.

| Column Name | Data Type | Category | Description & Role in Analysis |
| :--- | :--- | :--- | :--- |
| `Age Group` | Categorical (`object`) | Demographic | Patient age bracket (`0 to 17`, `18 to 29`, `30 to 49`, `50 to 69`, `70 or Older`). Primary segment for Q1, Q2, and Q3. |
| `Gender` | Categorical (`object`) | Demographic | Patient gender (`M`, `F`). Used for demographic profiling and subgroup checks. |
| `Type of Admission` | Categorical (`object`) | Utilization | Admission category (`Emergency`, `Urgent`, `Elective`). Context for how patients enter inpatient care. |
| `Emergency Department Indicator` | Categorical (`object`) | Utilization | Flags whether the discharge involved ED services (`Y` vs. `N`). Primary grouping variable for Q1. |
| `CCS Diagnosis Description` | Categorical (`object`) | Clinical | Standardized diagnosis label; filtered to `SICKLE CELL ANEMIA` to isolate the target cohort. |
| `APR Severity of Illness Description` | Categorical (`object`) | Clinical | Clinical severity tier (`Minor`, `Moderate`, `Major`, `Extreme`). Measures illness acuity across age and ED groups. |
| `Patient Disposition` | Categorical (`object`) | Outcome | Discharge status (e.g., `Home or Self Care`, `Skilled Nursing Facility`, `Expired`). Tracks clinical outcomes. |
| `Length of Stay` | Numerical (cast from `object`) | Utilization | Total inpatient days from admission to discharge. Key resource-demand metric for Q1 and Q3. |
| `Total Charges` | Numerical (`float64`) | Financial | Total billed hospital charges (USD) for the stay. Key pricing metric for Q1, Q2, and Q3. |
| `Total Costs` | Numerical (`float64`) | Financial | Estimated total hospital costs (USD) to deliver care. Paired with `Total Charges` in Q2 to evaluate cost-to-charge gaps. |

## 3. Key Business Questions
1. **Emergency Department vs. Non-ED Resource Demand:** Among **Sickle Cell Anemia** discharges (9,308 rows), how do `Total Charges`, `Total Costs`, and `Length of Stay` compare between stays with an `Emergency Department Indicator` (`Y`) versus non-ED admissions across `Age Group` brackets, to guide ED and inpatient staffing buffers?
2. **Cost vs. Charges Margin & Pricing Alignment:** Within the **Sickle Cell Anemia** cohort, how does the relationship between `Total Costs` and `Total Charges` vary across `Age Group` segments (and optionally hospital facilities), and where do cost-to-charge gaps highlight pricing or reimbursement blind spots?
3. **Age-Group Severity & Resource Allocation:** How do `Length of Stay`, `APR Severity of Illness Description`, and `Total Charges` shift across `Age Group` brackets (`0 to 17`, `18 to 29`, `50 to 69`, and `70 or Older`) for **Sickle Cell Anemia** patients, and where should age-targeted care coordination be focused?

## 4. Capstone Progress Tracker
* [x] **Session 101:** GitHub repository, `README.md`, and Google Colab set up
* [ ] **Sessions 5 to 7:** Dataset chosen, business questions, cleaning and EDA notebook
* [ ] **Sessions 8 to 10:** Descriptive statistics and hypothesis tests
* [ ] **Sessions 13 to 15:** Charts, segmentation, and BI dashboard link
* [ ] **Sessions 17 to 18:** Executive recommendations and final polish

## 5. Tools & Technologies Used
* **Python (Google Colab):** `pandas`, `numpy`, `seaborn`, `matplotlib`, `scipy`, `scikit-learn`
* **Other tools:** SQL, R / Posit Cloud, Looker Studio
* **Version control:** GitHub ([@shatrill](https://github.com/shatrill))

## 6. Key Findings & Visuals (SICKLE CELL ANEMIA COHORT) 
1. Cohort volume: 9,308 discharges | ED-linked share: 83.8%
2. Baseline utilization: Median LOS = 4.0 days | Median Charges = $15,757 | Median Costs = $6,836
3. Pricing alignment: Median Cost-to-Charge Ratio = 0.40
4. Highest median charge age bracket: 70 or Older

Saved PNG charts in capstone_charts/: ['01_cohort_distributions.png', '02_ed_vs_non_ed_charges.png', '03_costs_vs_charges_scatter.png', '04_age_severity_and_los.png']

## 7. Executive Recommendations
*(Add 3 data-backed actions in Sessions 17 to 18.)*
