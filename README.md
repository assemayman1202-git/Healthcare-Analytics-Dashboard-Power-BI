# 🏥 Healthcare Analytics — Galaxy Schema Dashboard (Power BI)

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](#)
[![DAX](https://img.shields.io/badge/DAX-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#)
[![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Galaxy%20Schema-2E86C1?style=for-the-badge&logo=databricks&logoColor=white)](#)
[![Excel](https://img.shields.io/badge/Excel-EDA%20%26%20Cleaning-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#)

---

## 📌 Project Overview

A DEPI graduation team project: an end-to-end Power BI analytics solution for hospital data, built on a **Galaxy Schema (Fact Constellation)** — **7 fact tables** (encounters, ICU admissions, deaths, lab tests, treatments, appointments, daily hospital stats) sharing **conformed dimensions** (date, patients, hospitals, departments, staff) instead of building a separate model for each clinical area.

The report is decomposed into **5 dashboard pages**, each with its own KPIs and visuals, backed by a dedicated `_Measures` table (Total Encounters, Readmission Rate, Mortality Rate, Avg LOS).

| Model Summary            | Value |
| ------------------------ | ----- |
| Total tables             | 18    |
| Fact tables              | 7     |
| Dimension tables         | 7     |
| Bridge tables            | 3     |
| Measures table           | 1     |
| Relationships            | 35 (33 active, 2 inactive) |
| Bi-directional filters   | 2 (bridge tables only) |

---

## 🗂️ Repository Structure

```
Healthcare-Analytics-Dashboard-Power-BI/
│
├── 1st_page.png                          # Dashboard page 1
├── 2nd_page.png                          # Dashboard page 2
├── 3rd_page.png                          # Dashboard page 3
├── 4th_page.png                          # Dashboard page 4
├── 5th_page.png                          # Dashboard page 5
│
├── Depi model.png                        # Data model (Power BI model view)
├── Database Digram.png                   # Database diagram
├── Healthcare_Galaxy_Schema_Final_v2.html # Interactive galaxy schema (open in browser)
│
├── Dataset_V5_EDA.xlsx                   # Raw dataset + exploratory data analysis
├── Cleaned_Healthcare_Data.xlsx          # Cleaned dataset used in the model
│
└── README.md
```

---

## 🏗️ Architecture & Data Model — Galaxy Schema (Fact Constellation)

![Depi model](Depi%20model.png)

Unlike a single star schema, this model is a true **Galaxy Schema**: multiple fact tables at different grains, all sharing conformed dimensions, so the same `Dim_Patients`, `Dim_Hospitals`, `Dim_Departments`, and `Dim_Date` can answer questions across admissions, ICU, mortality, labs, treatments, and appointments without duplicating logic.

![Database Diagram](Database%20Digram.png)

### 🔍 Interactive Schema

An interactive version of the model is included: **click any table to highlight its relationships**, zoom with Fit / 75% / 100%, and see PK/FK tags, filter direction, and inactive (dashed) relationships.

👉 **[Open the interactive Galaxy Schema](https://htmlpreview.github.io/?https://github.com/assemayman1202-git/Healthcare-Analytics-Dashboard-Power-BI/blob/main/Healthcare_Galaxy_Schema_Final_v2.html)**

> GitHub does not run JavaScript inside a README, so the link above opens the file through an HTML previewer. You can also download `Healthcare_Galaxy_Schema_Final_v2.html` and open it locally in any browser.

**Legend:** 🟧 Fact · 🟩 Dimension · 🟪 Bridge · ⬜ Measures · `1` = one side · `*` = many side · dashed line = inactive relationship

### Fact Tables

| Table | Grain / Key | Foreign Keys | Measures |
| ----- | ----------- | ------------ | -------- |
| `Fact_Encounters` | `encounter_id` | patient, hospital, department, diagnosis, profile, admit_date, discharge_date | `total_bill_usd` |
| `Fact_ICU_Admissions` | `icu_record_key` | patient, hospital, department, diagnosis, profile, icu_admit_date, icu_discharge_date | `apache_score`, `icu_bill_usd` |
| `Fact_Deaths` | `death_record_key` | patient, hospital, department, diagnosis, profile, death_date | `days_from_admission` |
| `Fact_Lab_Tests` | `lab_test_key` | patient, hospital, department, diagnosis, profile, test_date, test_type, staff | `turnaround_hours` |
| `Fact_Treatments` | `treatment_key` | patient, hospital, department, diagnosis, profile, treatment_date, treatment_type | `effectiveness_estimate` |
| `Fact_Appointments` | `appointment_id` | patient, hospital, department, diagnosis, profile, scheduled_date | `lead_days` |
| `Fact_Daily_Hospital_Stats` | `daily_stat_key` | hospital, date | `bed_occupancy_rate`, `er_visits`, `avg_wait_time_minutes`, `alert_level` |

### Dimension Tables

| Table | Key Fields |
| ----- | ---------- |
| `Dim_Date` | date_key, full_date, year, quarter, month_name, weekday, is_weekend |
| `Dim_Patients` | patient_key, source_patient_id, gender, age_group, country, city |
| `Dim_Hospitals` | hospital_key, hospital_id, hospital_name, hospital_type, country, city, icu_beds, is_referral_center |
| `Dim_Departments` | department_key, department_id, department_name |
| `Dim_Staff` | staff_key, staff_id, role, department, hospital_name, certification_status |
| `Dim_Comorbidity` | comorbidity_key, comorbidity_name |
| `Dim_Contributing_Factor` | factor_key, factor_name |

### Bridge Tables (many-to-many)

| Table | Connects | Purpose |
| ----- | -------- | ------- |
| `Bridge_Enc_Comorbidity` | `Fact_Encounters` ↔ `Dim_Comorbidity` | One encounter can have several comorbidities |
| `Bridge_Death_Factor` | `Fact_Deaths` ↔ `Dim_Contributing_Factor` | One death can have several contributing factors |
| `Bridge_Hosp_Dept` | `Dim_Hospitals` ↔ `Dim_Departments` | Which departments exist in which hospital |

### Measures Table

`_Measures` holds the core KPIs: **Total Encounters**, **Readmission Rate**, **Mortality Rate**, **Avg LOS**.

### Modeling Decisions

1. **Conformed dimensions** — every fact connects to the same `Dim_Patients`, `Dim_Hospitals`, `Dim_Departments`, so filters and slicers behave consistently across all pages.
2. **Role-playing dates** — `Fact_Encounters` (admit / discharge) and `Fact_ICU_Admissions` (ICU admit / ICU discharge) each have two date columns. One relationship to `Dim_Date` is **active**, the other **inactive** (dashed in the diagram), and the inactive one is activated per-measure with `USERELATIONSHIP`.
3. **Bridge tables for many-to-many** — comorbidities and contributing factors are modeled through bridge tables rather than flattening or duplicating fact rows. The two fact-to-bridge relationships use **bi-directional** filtering so selecting a comorbidity or factor filters the fact table.
4. **Dedicated measures table** — all DAX lives in `_Measures`, keeping the model clean and the field list readable.
5. **Hospital-level daily snapshot** — `Fact_Daily_Hospital_Stats` is intentionally related only to `Dim_Hospitals` and `Dim_Date` (occupancy, ER visits, wait time are hospital-day measures, not patient-level).

---

## 🧹 Data Preparation

The project uses a generated, deliberately messy multi-sheet hospital dataset (hospitals, patients, staff, encounters, ICU, deaths, labs, treatments, appointments) to practice a realistic cleaning workflow.

- **`Dataset_V5_EDA.xlsx`** — the dataset with exploratory data analysis
- **`Cleaned_Healthcare_Data.xlsx`** — the cleaned output that feeds the Power BI model

---

## 📊 Power BI Dashboard

### Page 1

![Page 1](1st_page.png)

**KPIs:** _[add the KPI cards shown on this page]_

**Visuals:** _[add each chart and what it shows]_

**Slicers:** _[add slicers]_

---

### Page 2

![Page 2](2nd_page.png)

**KPIs:** _[add]_

**Visuals:** _[add]_

**Slicers:** _[add]_

---

### Page 3

![Page 3](3rd_page.png)

**KPIs:** _[add]_

**Visuals:** _[add]_

**Slicers:** _[add]_

---

### Page 4

![Page 4](4th_page.png)

**KPIs:** _[add]_

**Visuals:** _[add]_

**Slicers:** _[add]_

---

### Page 5

![Page 5](5th_page.png)

**KPIs:** _[add]_

**Visuals:** _[add]_

**Slicers:** _[add]_

---

## 📈 Key Insights & Analysis

_[Add 6–9 numbered insights, each backed by a number from the dashboard — same style as the Sales project.]_

---

## 🎯 Recommendations

| Area | Recommendation | Expected Impact |
| ---- | -------------- | --------------- |
| _[area]_ | _[recommendation]_ | _[impact]_ |

---

## 🛠️ Tech Stack

| Tool | Role |
| ---- | ---- |
| **Power BI Desktop** | Data modeling and 5-page interactive dashboard |
| **DAX** | KPI measures — Total Encounters, Readmission Rate, Mortality Rate, Avg LOS |
| **Excel** | Dataset EDA and cleaning workbooks |
| **Galaxy Schema (Fact Constellation)** | 7 fact tables, 7 dimensions, 3 bridge tables, 1 measures table |

---

## 🚀 How to Reproduce

1. Clone or download this repository
2. Open Power BI Desktop → `Get Data` → load `Cleaned_Healthcare_Data.xlsx`
3. Model the tables as shown in `Depi model.png` / the interactive schema: one active relationship per fact-to-dimension pair
4. Mark secondary date relationships (discharge date, ICU discharge date) as **inactive** and use `USERELATIONSHIP` in DAX
5. Add the bridge tables for comorbidities, contributing factors, and hospital–department links
6. Build the KPI measures in the `_Measures` table
7. Build the 5 report pages and sync the shared slicers

---

## 👥 Team & Credits

DEPI graduation project built by a team. This repository is a fork of the team's original repo: [eslam-awaga/Healthcare-Analytics-Dashboard-Power-BI](https://github.com/eslam-awaga/Healthcare-Analytics-Dashboard-Power-BI).

---

## 📄 License

This project is licensed under the MIT License.
