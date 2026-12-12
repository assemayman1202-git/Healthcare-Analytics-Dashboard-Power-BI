# 🏥 Healthcare Analytics for Patient Outcomes & Hospital Performance

[![Python](https://img.shields.io/badge/Python-pandas-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](#)
[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](#)
[![DAX](https://img.shields.io/badge/DAX-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#)
[![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Galaxy%20Schema-2E86C1?style=for-the-badge&logo=databricks&logoColor=white)](#)

---

## 📌 Project Overview

An end-to-end analytics project built by a DEPI graduation team. It started with one simple question:

> **Why do patients wait longer on crowded days? Where exactly are we losing appointments and critical cases? And can the data help a hospital make better decisions about its resources and operational capacity?**

We worked on a generated hospital dataset covering **500 hospitals (~94K rows across 12 tables)** and took it through three tools:

| Stage | Tool | What it did |
| ----- | ---- | ----------- |
| 1 | **Python (pandas)** | Cleaned and reviewed all 12 source tables |
| 2 | **SQL Server (T-SQL)** | Organized the tables, added relationships and data-quality rules, built 6 analytical views |
| 3 | **Power BI (DAX)** | Galaxy-schema model and a multi-page dashboard that answers the question |

Headline numbers on the dashboard (Jan–Jun 2024, all filters cleared):

| Metric | Value | Metric | Value |
| ------ | ----- | ------ | ----- |
| Patients | 12K | Encounters | 20K |
| Avg Length of Stay | 19.6 days | Billed Amount | $156M |
| Deceased Outcome Rate | 7.3% | Readmission Rate | 18.9% |
| Avg Hospital-Day ER Wait | 31.1 min | Weighted Bed Occupancy | 29.1% |
| ICU Admissions | 2K | ICU Mortality | 47.7% |
| Appointments | 10K | No-Show Rate | 10.9% |

---

## 🗂️ Repository Structure

```
Healthcare-Analytics-Dashboard-Power-BI/
│
├── 1st_page.png ... 5th_page.png            # Dashboard page screenshots
├── Depi model.png                           # Power BI model view
├── Database Digram.png                      # SQL Server database diagram
├── Healthcare_Galaxy_Schema.png             # Galaxy schema diagram (image)
├── Healthcare_Galaxy_Schema_Final_v2.html   # Same schema, interactive (open in a browser)
├── Project_Architecture.png                 # End-to-end pipeline
│
├── Python Code/
│   └── clean_all_tables.py                  # Cleaning pipeline (12 tables)
├── SQL Code/
│   └── Healthcare_Final.sql                 # Normalization, keys, rules, validation, views, analysis
│
├── Dataset_V5_EDA.xlsx                      # Raw dataset (12 sheets)
├── Cleaned_Healthcare_Data.xlsx             # Cleaned output of the Python step
├── Cleaned_CSV_Files/                       # Same cleaned tables, one CSV each
│
├── Healthcare_Dashboard_Final_Edittion.pbix # Power BI report
├── Healthcare Analytics_Presentation.pptx   # Final presentation
├── Documentation/                           # Planning, requirements, design, implementation, reports
│
└── README.md
```

---

## 🔧 What We Did in Each Tool

### 🐍 Python — Data Cleaning (`clean_all_tables.py`)

One script reads the raw workbook, checks that all 12 required sheets exist, applies a dedicated cleaning function to each table, and exports the result. Two small reference tables (Departments, Hospital_Departments) are passed through unchanged.

| Table | What we cleaned |
| ----- | --------------- |
| **Patients** | Standardized gender to Male / Female / Unknown. Treated ages outside 0–120 as invalid and replaced them with the median age. Fixed city/country casing. |
| **Encounters** | Parsed mixed date formats. Swapped admission and discharge dates when they were reversed. Filled missing diagnosis, insurance and outcome with "Unknown". Standardized the readmission flag. |
| **Hospitals** | Converted Excel serial dates and text dates in the same column. Fixed the "Puplic" typo. Inferred a missing hospital type from the hospital name. Standardized the referral-center flag. Recalculated available beds, capped ratings at 5 and filled missing ratings with the average. |
| **Appointments** | Normalized scheduled dates. |
| **Lab_Tests** | Parsed three different date formats. Standardized the retest flag. Filled missing turnaround hours with the test-type average. Removed the contradictory "None" prefix from test reasons. Separated numeric tests (CBC, Glucose, Kidney Function) from descriptive ones (CT, MRI, X-Ray, ECG, PCR) and filled missing values and units accordingly. |
| **Treatments** | Built a clean treatment date. Converted follow-up to 1/0. Cleaned side effects ("Not recorded" when missing). Derived a dose status (Dose N / Not applicable for procedures / Unknown) and the administration hour. |
| **ICU_Admissions** | Parsed admission and discharge dates, checked discharge-before-admission, computed ICU length of stay and created an `is_deceased` flag for mortality analysis. |
| **Deaths** | Standardized autopsy and death-certificate flags, normalized dates, removed "None" from contributing factors. |
| **Staff** | Standardized hire date, active flag, department names and certification status. Missing leave days became 0. |
| **Daily_Hospital_Stats** | Trimmed text, standardized alert levels, parsed dates. **Repeated hospital/day rows are counted but deliberately not deleted** — they are handled in the reporting layer. |

The script also prints descriptive statistics for Treatments and ICU admissions (effectiveness, follow-up rate, APACHE score, ICU death rate), then exports **`Cleaned_Healthcare_Data.xlsx`** and a folder of CSVs, one per table.

### 🗄️ SQL Server — Structure, Quality & Views (`Healthcare_Final.sql`)

1. **Normalization of multi-value columns** — comorbidities (in Encounters) and contributing factors (in Deaths) were stored as comma-separated text. We split them into two dimension tables and two bridge tables, ignoring blanks and "None" placeholders. The script can be re-run safely.
2. **Foreign keys** — Fact_Deaths is linked to Encounters, Patients and Hospitals (only after checking there are no orphan keys), and each bridge table is linked to both of its sides.
3. **16 data-quality rules (CHECK constraints)** — occupancy between 0 and 100, no negative counts, waits or staff numbers, occupied + available beds = total beds, valid alert levels, valid hospital types and referral values, discharge never before admission (encounters and ICU), "Still Admitted" encounters have no discharge date, ventilation/dialysis days never exceed the ICU stay, lab turnaround and retest rules. A rule is only added if the existing rows already satisfy it, so no source data is changed.
4. **Validation queries** — row counts for all 16 tables (to compare with the cleaned workbook), a list of every foreign key and its trust status, orphan checks on Fact_Deaths, death dates that fall outside the encounter window, "Deceased" encounters or ICU records without a death record, and a report of repeated hospital/date rows.
5. **Six analytical views** that the dashboard reads from:

| View | Grain / purpose |
| ---- | --------------- |
| `vw_Encounter_Summary` | One row per encounter, enriched with hospital and department names, length of stay, severity, insurance, bill, readmission and outcome |
| `vw_Lab_Summary` | One row per lab test, with test group (numeric / descriptive), cleaned numeric value, turnaround and retest flag |
| `vw_Hospital_Encounter_Performance` | Encounters, total billed and average bill per hospital |
| `vw_Mortality_By_Hospital` | Encounter-level mortality % per hospital next to the count of death records |
| `vw_Comorbidity_Analysis` | Encounters, average length of stay and death records per comorbidity |
| `vw_Contributing_Factor_Analysis` | Death records per contributing factor |

6. **17 analysis queries** — hospital analysis (type distribution, top cities, rating by type, hospitals billing above their country average), patient and encounter analysis (length of stay by department, billing by insurance, above-average bills, visit numbering per patient, bill vs. hospital average with window functions, hospital ranking, encounter vs. ICU billing, department billing), lab/treatment/ICU analysis (retest %, turnaround by test, treatment effectiveness, ICU admissions per hospital) and appointment status distribution.

### 📊 Power BI — Model, Measures & Dashboard

- Built a **Galaxy Schema** (7 facts, 7 dimensions, 3 bridges) on top of the SQL layer and added a **date dimension** and a **`_Measures` table** that the SQL layer does not have.
- Resolved the two role-playing date pairs (admit/discharge and ICU admit/ICU discharge) with one active and one inactive relationship each, and used bridge tables for many-to-many links.
- Wrote the KPI measures in DAX (encounters, billed amount, average LOS, deceased outcome rate, readmission rate, weighted bed occupancy, mean hospital-day wait, critical-alert days, ICU mortality, no-show rate, P90 lab turnaround, and more).
- Designed a **7-page report** — Home, five analytical pages (below) and Key Insights — with a navigation sidebar and slicers on every page.
- Handled repeated hospital/day rows at the reporting layer instead of deleting them in SQL.

---

## 🏗️ Data Model

### Power BI model view

![Power BI model view](Depi%20model.png)

**What it shows:** the model as built in Power BI — seven fact tables in the middle row, conformed dimensions on top, bridge tables and their dimensions at the bottom, and the `_Measures` table in the corner.

**Analysis:**
- Every fact table connects to the same patient, hospital and department dimensions, so one slicer filters every page consistently.
- Many-to-many relationships (comorbidities, contributing factors, hospital–department) are solved with bridge tables, not by duplicating fact rows.
- The daily hospital stats fact is related only to hospitals and dates, because occupancy and waiting time belong to a hospital-day, not to a patient.

### Galaxy schema diagram

![Healthcare Galaxy Schema]
![Healthcare Galaxy Schema](IMG_4756.png)

**What it shows:** the same model drawn as a galaxy (fact constellation): orange = facts, green = dimensions, purple = bridges, grey = measures. `1` marks the one side, `*` the many side, triangles show filter direction and a dashed line marks an inactive relationship.

> Prefer to explore it? Download `Healthcare_Galaxy_Schema_Final_v2.html` and open it in any browser — click a table to highlight its relationships.

**Analysis:**
- **18 tables, 35 relationships:** 33 active and 2 inactive (the second date role on `Fact_Encounters` and on `Fact_ICU_Admissions`).
- Only two relationships filter in both directions — the fact-to-bridge links for comorbidities and contributing factors — so selecting a comorbidity or a factor filters the fact table without risking ambiguous filter paths elsewhere.
- Dates, patients, hospitals and departments are the shared (conformed) dimensions; that is what turns seven separate stars into one galaxy.

### SQL Server database diagram

![SQL Server database diagram](Database%20Digram.png)

**What it shows:** the 16 relational tables in SQL Server, with the primary and foreign keys between them.

**Analysis:**
- This is the normalized layer: comorbidities and contributing factors live in their own tables with bridge tables, and every fact points to its hospital, patient and encounter.
- The SQL layer has no date dimension and no measures — those two pieces are added on the Power BI side.

### Tables at a glance

**Fact tables**

| Table | Grain / key | Measures |
| ----- | ----------- | -------- |
| `Fact_Encounters` | `encounter_id` | `total_bill_usd` |
| `Fact_ICU_Admissions` | `icu_record_key` | `apache_score`, `icu_bill_usd` |
| `Fact_Deaths` | `death_record_key` | `days_from_admission` |
| `Fact_Lab_Tests` | `lab_test_key` | `turnaround_hours` |
| `Fact_Treatments` | `treatment_key` | `effectiveness_estimate` |
| `Fact_Appointments` | `appointment_id` | `lead_days` |
| `Fact_Daily_Hospital_Stats` | `daily_stat_key` | `bed_occupancy_rate`, `er_visits`, `avg_wait_time_minutes`, `alert_level` |

**Dimensions:** `Dim_Date`, `Dim_Patients`, `Dim_Hospitals`, `Dim_Departments`, `Dim_Staff`, `Dim_Comorbidity`, `Dim_Contributing_Factor`

**Bridges:** `Bridge_Enc_Comorbidity` (encounter ↔ comorbidity), `Bridge_Death_Factor` (death ↔ contributing factor), `Bridge_Hosp_Dept` (hospital ↔ department)

---

## 📊 Power BI Dashboard

All pages cover **Jan–Jun 2024** and are filtered with a date-range slicer plus page-specific slicers.

### Page 1 — Overview

![Overview](1st_page.png)

**What it shows:** the big picture — volume, billing, outcomes and how severity shapes them.

**KPIs:** Patients 12K · Encounters 20K · Avg LOS 19.6 days · Billed Amount $156M · Deceased Outcome Rate 7.3% · Readmission Rate 18.9%
**Slicers:** Severity · Hospital · Date Range

**Analysis:**
- Encounters are mostly low severity: Routine 43.89%, Moderate 33.76%, Severe 17.73%, Critical 4.63%.
- Outcomes change sharply with severity: Recovered falls from 90.42% (Routine) to 23.64% (Critical), while Deceased rises from almost nothing to 60.74% (Critical) and 25.06% (Severe).
- Monthly volume peaks in March (~3.9K encounters) and drops to ~2.3K by June.

### Page 2 — Clinical & Billing

![Clinical and Billing](2nd_page.png)

**What it shows:** what drives cost, length of stay, mortality by comorbidity and readmissions.

**KPIs:** Encounters 20K · No Discharge Date 820 · Readmission Rate 18.9% · Deceased Encounters 1K · Avg Bill / Encounter $7.86K
**Slicers:** Insurance Type · Hospital · Date Range

**Analysis:**
- A decomposition tree breaks the $156M billed amount down by hospital type → department → severity → insurance → diagnosis.
- Length of stay climbs with severity: Critical 28.3 days, Severe 25.9, Moderate 19.9, Routine 16.0.
- Deceased-outcome rates by comorbidity sit in a narrow band (6.1% for Kidney Disease to 8.1% for Cancer and Diabetes), so comorbidity separates risk far less than severity does.
- The ten highest readmission diagnoses all sit around 19–21% (Pediatric Asthma 21.3% on top), close to the overall 18.9% — readmissions are broad-based, not driven by one condition.

### Page 3 — Hospital Operations

![Hospital Operations](3rd_page.png)

**What it shows:** how busy hospitals are and what that does to ER waiting time.

**KPIs:** Reporting Hospitals 100 · Weighted Occupancy 29.1% · Avg Hospital-Day Wait 31.1 min · Critical Alert Days 54
**Slicers:** Alert Level · Hospital Type · Date Range

**Analysis:**
- ER wait is ~28 minutes from Monday to Thursday and jumps to ~35 minutes from Friday to Sunday, while staff on duty stays flat or slightly lower on the weekend.
- Across hospitals, waiting time rises almost linearly with weighted bed occupancy — from about 25 minutes at ~10% to over 40 minutes at 55–60%.
- Average occupancy is only 29.1%, so pressure is concentrated in specific hospitals and days (54 critical-alert hospital-days) rather than spread evenly.

### Page 4 — ICU & Mortality

![ICU and Mortality](4th_page.png)

**What it shows:** how severe ICU cases are, who does not survive, and which factors show up.

**KPIs:** ICU Admissions 2K · Avg ICU LOS 6.9 days · ICU Mortality 47.7% · ICU Billed $40M · Avg ICU Bill / Admission $22.70K
**Slicers:** Age Group · ICU Status · Hospital · Date Range

**Analysis:**
- By severity, Critical encounters have a 65.5% ICU admission rate and a 60.7% death outcome; Severe 32.1% and 25.1%. Moderate and Routine show almost no ICU admissions and 0.2% / 0.0% death outcomes.
- The APACHE score separates outcomes clearly: 32.3 on average for deceased patients versus about 21 for everyone else.
- ICU mortality varies little by age (40.7% to 50.8%), and deceased patients also stay longest (7.5 days vs. 6.4 for recovered).
- Diabetes is the most frequent contributing factor (512), about twice the others.

### Page 5 — Appointments & Labs

![Appointments and Labs](5th_page.png)

**What it shows:** where appointments are lost and how efficiently the lab runs.

**KPIs:** Abnormal Lab Rate 26.5% · Avg Lab Turnaround 6.7 hrs · Retest Rate 13.2% · Appointments 10K · No-Show Rate 10.9%
**Slicers:** Department · Test Type · Date Range

**Analysis:**
- No-show rate by booking lead time: 0–2 days 3.4% · 3–7 days 5.1% · 8–14 days 4.9% · **15+ days 13.8%**.
- Imaging and ECG tests are slow at the 90th percentile (about 22 hours) compared with blood and PCR tests (about 5.5 hours).
- Glucose (2.1K) and CBC (2.0K) are the most requested tests.
- ICU shows a 92.2% no-show rate against 7–19% for every other department — an extreme outlier worth validating against its appointment volume.

---

## 💡 Deep Insights

The three findings below answer the questions we started with. As in our team write-up, these are **relationships in the data, not proof of cause and effect.**

### Insight 1 — ER waiting is about 23.6% longer from Friday to Sunday

**Why do patients wait more on crowded days?**

- **A step change, not a gradual build-up.** Average ER wait is 28.0–28.7 minutes on Monday through Thursday, then jumps to 35.0 minutes on Friday and stays at 34.9 and 35.1 on Saturday and Sunday. That is roughly 7 extra minutes on every ER visit from Friday to Sunday.
- **Staffing does not follow demand.** Staff on duty is about 10 people from Monday to Friday and slightly lower (about 9) on Saturday and Sunday — the weekend has the longest waits and the thinnest coverage.
- **Occupancy explains the pattern.** At hospital level, waiting time climbs almost in a straight line with weighted bed occupancy, from about 25 minutes at ~10% occupancy to over 40 minutes at 55–60%.
- **Pressure is concentrated, not general.** Average occupancy is only 29.1% and the average hospital-day wait is 31.1 minutes, yet there are 54 critical-alert hospital-days. A few hospitals on a few days carry most of the strain, which is exactly where extra staff helps most.

### Insight 2 — Appointments booked 15+ days ahead are where we lose the most

**Where exactly do we lose appointments?**

- **A threshold effect.** No-show rates are almost flat between 3 and 14 days (5.1% and 4.9%), then jump to 13.8% for bookings made 15 or more days ahead — roughly four times the 3.4% of bookings made 0–2 days ahead.
- **The long-lead bucket drives the overall rate.** The overall no-show rate is 10.9% while the three shorter windows sit between 3.4% and 5.1%, so the 15+ day bucket must hold most of the bookings and most of the lost appointments.
- **A large and fixable gap.** If the 15+ day bucket behaved like the 3–14 day buckets (about 5%), the overall no-show rate would fall from 10.9% to roughly 5% — an illustrative estimate, not a forecast.
- **Department view.** Among regular departments, Orthopedics (19.0%) and Cardiology (13.9%) lose the most appointments; ICU's 92.2% is an outlier that needs validation before drawing conclusions.

### Insight 3 — Severe and critical cases make up about 99% of deaths

**Where exactly do we lose critical cases?**

- **A small group, almost all of the deaths.** Severe and Critical encounters are only 22.4% of all encounters (17.73% + 4.63%), but they account for about 99% of deaths. This matches the dashboard: Critical 60.74% and Severe 25.06% deceased, versus 0.2% for Moderate and 0.0% for Routine — which adds up to the overall 7.3% deceased outcome rate.
- **They also consume the most capacity.** Average stay is 28.3 days (Critical) and 25.9 days (Severe) versus 16.0 days for Routine, and 65.5% of Critical encounters involve an ICU admission (32.1% of Severe ones).
- **Severity separates outcomes, other factors barely do.** The ICU APACHE score averages 32.3 for patients who die versus about 21 for everyone else. By contrast, ICU mortality ranges only from 40.7% to 50.8% across age groups, and deceased-outcome rates only from 6.1% to 8.1% across comorbidities — narrow bands next to a 0% to 61% spread by severity.
- **What this means.** Routine and Moderate cases contribute about 1% of deaths, so mortality is a severe/critical-care problem. Capacity planning — staff, ICU beds, early recognition — should be anchored there.

### The answer to the big question

| Question | Answer from the data |
| -------- | -------------------- |
| Why do patients wait more on crowded days? | ER waits are ~23.6% longer from Friday to Sunday, wait tracks bed occupancy, and weekend staffing is not higher |
| Where do we lose appointments? | Mostly in bookings made 15+ days ahead (13.8% no-show vs. 3.4% for 0–2 days) |
| Where do we lose critical cases? | Severe and Critical patients are ~22% of encounters but ~99% of deaths |
| Can data help manage resources and capacity? | **Yes** — this analysis lets management distribute resources and improve operational capacity based on numbers, not guesses |

### Limitations

- Findings are correlations; they show where to look and act, not proven causes.
- The dataset is generated, and daily hospital statistics cover 180 days (Jan–Jun 2024) for 100 of the 500 hospitals.
- Repeated hospital/day rows were kept in SQL and handled in the reporting layer.
- The no-show rate counts completed and no-show appointments only.

---

## 🎯 Recommendations

| Area | Recommendation | Expected impact |
| ---- | -------------- | --------------- |
| ER staffing | Increase staff on high-occupancy days, especially Friday to Sunday, in the hospitals with the most critical-alert days | Cut the ~7-minute weekend ER waiting penalty |
| Appointment booking | Narrow the booking window and send patient reminders, with extra attention to bookings made 15+ days ahead | Recover lost appointments; the overall no-show rate (10.9%) is driven by the long-lead bucket |
| Monitoring | Track ER wait by weekday, no-show rate by lead time and deceased rate by severity on the dashboard after the changes | Check whether the actions work, using the same KPIs |

---

## 🛠️ Tech Stack

| Tool | Role |
| ---- | ---- |
| **Python** (pandas, numpy, openpyxl) | Cleaning, standardization, validation and export of 12 tables |
| **SQL Server / T-SQL / SSMS** | Normalization, keys, 16 check rules, validation, 6 views, 17 analysis queries |
| **Power BI Desktop** | Galaxy-schema model and 7-page interactive report |
| **DAX** | KPI measures in a dedicated `_Measures` table |
| **Excel / CSV** | Raw dataset, cleaned dataset and exports |
| **Git & GitHub** | Version control and collaboration |

---

## 🚀 Project Architecture & How to Use

![Project architecture](Project_Architecture.png)

1. **Clone** or download this repository.
2. **Clean the data (Python).** Install `pandas`, `numpy` and `openpyxl`, put `Dataset_V5_EDA.xlsx` in the same folder as `clean_all_tables.py` (the script looks for its files next to itself) and run `python clean_all_tables.py`. It writes `Cleaned_Healthcare_Data.xlsx` and a `Cleaned_CSV_Files` folder.
3. **Build the database (SQL Server).** Create a database named `Healthcare`, load the cleaned tables into the `Dim_*` / `Fact_*` structure shown in `Database Digram.png` (the execution guide is in `Documentation/05_Implementation_Source_Code_and_Execution.docx`), then run `SQL Code/Healthcare_Final.sql` in SSMS. It adds the bridge tables, keys, check rules, validation queries and the six views.
4. **Open the dashboard (Power BI).** Open `Healthcare_Dashboard_Final_Edittion.pbix` in Power BI Desktop. If the data source points to a different server, change it under *Data source settings* and refresh.
5. **Explore.** Use the sidebar to move between pages, and the Severity, Hospital, Department and Date Range slicers to filter every visual.
6. **See the model.** Open `Healthcare_Galaxy_Schema_Final_v2.html` in a browser and click any table to highlight its relationships.

---

## 👥 Team

| # | Name | Role | Python cleaning ownership |
| - | ---- | ---- | ------------------------- |
| 1 | Eslam Mamdouh | Team Leader | Patients, Encounters, Deaths |
| 2 | Assem Ayman | Member | ICU Admissions, Treatments |
| 3 | Zainab Shady | Member | Hospitals, Daily Hospital Stats, Lab Tests |
| 4 | Mariam Khaled | Member | Departments, Staff, Hospital Departments, Appointments |
| 5 | Abdullah Masoud | Member | Departments, Staff, Hospital Departments, Appointments |

Special thanks to **Eng. Zyad Ayman** for his help, teaching and guidance.

This repository is a fork of the team's original project: [eslam-awaga/Healthcare-Analytics-Dashboard-Power-BI](https://github.com/eslam-awaga/Healthcare-Analytics-Dashboard-Power-BI).
