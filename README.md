# 📊 NYS hospital inpatient discharge
**Author:** shatrill aki | **Course:** Data Analytics Foundation (CompTIA Data+) | **Status:** 🟡 In Progress

## 📑 Table of Contents
1. [Project Overview & Business Problem](#1-project-overview--business-problem)
2. [Dataset Description & Governance](#2-dataset-description--governance)
3. [Key Business Questions](#3-key-business-questions)
4. [Capstone Progress Tracker](#4-capstone-progress-tracker)
5. [Tools & Technologies Used](#5-tools--technologies-used)
6. [Key Findings & Visuals](#6-key-findings--visuals)
7. [Executive Recommendations](#7-executive-recommendations)

## 1. Project Overview & Business Problem
*(3 to 4 sentences: the business scenario, the decision-maker, and the decision this analysis informs.)*

## 2. Dataset Description & Governance
* **Source:** [Dataset name and link]
* **Dimensions:** [X rows x Y columns]
* **Cleaning & Privacy Notes:** *(missing-value handling, date formats, and confirmation that no PII is exposed)*

## 3. Key Business Questions
1. **Group comparison:** How does [metric] compare across [segment A vs. segment B]?
2. **Relationship:** What is the relationship between [variable X] and [variable Y]?
3. **Trend / driver:** How does [outcome] change over [time / category]?

## 4. Capstone Progress Tracker
- [x] **Session 101:** GitHub repository, README.md, and Google Colab set up
- [ ] **Sessions 5 to 7:** Dataset chosen, business questions, cleaning and EDA notebook
- [ ] **Sessions 8 to 10:** Descriptive statistics and hypothesis tests
- [ ] **Sessions 13 to 15:** Charts, segmentation, and BI dashboard link
- [ ] **Sessions 17 to 18:** Executive recommendations and final polish

## 5. Tools & Technologies Used
* **Python (Google Colab):** pandas, numpy, seaborn, matplotlib, scipy, scikit-learn
* **Other tools:** SQL, R / Posit Cloud, Looker Studio
* **Version control:** GitHub ([@shatrill](https://github.com/shatrill))

## 6. Key Findings & Visuals
*(Add bullet insights and embedded .png charts in Sessions 8 to 15.)*

## 7. Executive Recommendations
*(Add 3 data-backed actions in Sessions 17 to 18.)*


# data_analytics
5 Decision-Driven Business Questions for Encounter Chains & Clinical Care
Linking encounter_id to previous_encounter_id across patient_id lets you trace multi-visit episodes—separating index admissions, 30-day readmissions, and multi-hop repeat chains—alongside vitals, prescriptions, length of stay, and billing:
Discharge Vitals & 30-Day Readmission Risk: Among index encounters that link to a subsequent encounter_id within 30 days (previous_encounter_id chain) versus single non-readmitted encounters, how do final recorded vitals and length of stay differ by clinical condition, and which vital-sign thresholds should trigger a mandatory discharge-readiness hold or transition-care call?
Prescription Changes Across Readmission Chains: When comparing prescriptions on an initial encounter against those on a linked 30-day readmission encounter for the same patient_id, how do medication adjustments, dosage/regimen shifts, or adherence gaps relate to repeat readmissions, and where should clinical pharmacist medication reconciliation be prioritized before discharge?
Multi-Hop Repeat Encounters vs. One-Off Readmissions: How do clinical profiles (vitals, diagnoses, and initial length of stay) and cumulative billing differ between patients with a single 30-day readmission versus patients with 2 or more chained readmissions, and what criteria should enroll patients into intensive longitudinal care management?
Time-to-Readmission & Care-Gap Windows: Across linked encounter pairs, how does the gap in days between prior discharge and subsequent admission vary by primary condition, vitals trajectory, and prescribed follow-up therapy, and which cohorts need outreach within 72 hours rather than 7 days after discharge?
Episode Cost & Care-Model Prioritization: When summing billing amounts across complete previous_encounter_id chains versus standalone encounters, which clinical conditions and readmission pathways account for the largest share of avoidable multi-visit spend, and where does investing in post-discharge care coordination yield the highest financial and clinical return?

