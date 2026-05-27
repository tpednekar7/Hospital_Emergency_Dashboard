# 🏥 Hospital Emergency Room Dashboard

## Overview

The **Hospital Emergency Room (ER) Dashboard** is a comprehensive, multi-view analytics solution designed to provide real-time and historical insights into emergency room operations. It enables hospital administrators, department heads, and clinical staff to monitor patient flow, track performance metrics, and make data-driven decisions to improve patient care and operational efficiency.

The dashboard is built around three distinct views — **Monthly**, **Consolidated**, and **Patient Details** — each tailored to a specific analytical need, from high-level trend monitoring to granular patient-level investigation.

---

## 📊 Dashboard Views

### 1. Monthly View
Monitors key metrics and trends on a **month-by-month** basis to identify patterns and areas for improvement.

| Chart | Description |
|---|---|
| Patient Admission Status | Tracks admitted vs. non-admitted patient counts |
| Patient Age Distribution | Groups patients into 10-year age intervals |
| Department Referrals | Analyzes referral trends across specialties |
| Timeliness | Measures the % of patients seen within 30 minutes |
| Gender Analysis | Visualizes patient distribution by gender |
| Racial Demographics | Breaks down patient data by race/ethnicity |
| Time Analysis | Assesses patient volume by day of week and hour |

---

### 2. Consolidated View
Provides a **holistic summary** of hospital performance over a user-selected date range — ideal for executive reporting, audits, or broader trend analysis.

Includes the same chart categories as the Monthly View, but aggregated across a customizable date range for deeper, cross-month insights.

---

### 3. Patient Details
Delivers **granular, patient-level data** in a structured grid format to support case review, compliance checks, and operational troubleshooting.

**Grid columns displayed:**
- Patient ID
- Patient Full Name
- Gender
- Age
- Admission Date
- Patient Race
- Wait Time
- Department Referral
- Admission Status

---

## 📈 KPI Metrics

Four core KPIs are tracked with **area sparklines** for daily trend visualization:

| KPI | Description |
|---|---|
| **Number of Patients** | Total daily ER visits with trend sparkline to spot peak days |
| **Average Wait Time** | Mean time from arrival to first medical contact, with daily fluctuation tracking |
| **Patient Satisfaction Score** | Average daily satisfaction rating to evaluate service quality |
| **Number of Patients Referred** | Daily count of patients referred to specialist departments |

---

## 🗂️ Data Dictionary

| Field | Description |
|---|---|
| **Patient ID** | Unique alphanumeric identifier for each patient; primary key for tracking and privacy compliance |
| **Patient Admission Date** | Date (and time) of ER admission; used for trend and pattern analysis |
| **Patient First Initial** | First letter of the patient's first name; supports anonymization under HIPAA/GDPR |
| **Patient Last Name** | Patient's surname; used for record identification and cohort analysis |
| **Patient Gender** | Gender identity (Male / Female / Other/Nonbinary); supports demographic and disparity studies |
| **Patient Age** | Age at admission; enables age-group segmentation and trend analysis |
| **Patient Race** | Self-reported racial/ethnic identity; critical for healthcare equity and outcomes analysis |
| **Department Referral** | Specialist department the patient was referred to (e.g., Cardiology, Pediatrics, Orthopedics) |
| **Patient Admin Flag** | Boolean — `True` if the patient was admitted to the hospital; `False` if discharged or referred elsewhere |
| **Patient Satisfaction Score** | Numeric rating of the patient's ER experience (e.g., 1–10 scale); used for service quality analysis |
| **Patient Wait Time** | Time elapsed from patient arrival to first medical attention; key for operational efficiency tracking |
| **Patients CM (Case Manager)** | Name or ID of the case manager coordinating the patient's care; used for workload and outcome analysis |

---

## 🔑 Key Use Cases

- **Operations Management:** Identify peak admission hours and days to optimize staffing and resource allocation.
- **Quality Assurance:** Track patient satisfaction trends and correlate dips with operational events.
- **Equity & Compliance:** Analyze demographic data (race, gender, age) to detect and address healthcare disparities.
- **Department Planning:** Monitor referral volumes per specialty to anticipate demand and manage capacity.
- **Patient Safety:** Use wait time data to flag operational bottlenecks before they impact care outcomes.
- **Case Review:** Drill into individual patient records for audit, follow-up, or incident investigation.


---

## 📌 Notes

- Age groupings use **10-year intervals** (e.g., 0–9, 10–19, 20–29...) for standardized cohort analysis.
- The **30-minute timeliness threshold** is a recognized clinical benchmark for ER responsiveness.
- Sparklines on KPI cards display **daily values** for the selected period to surface intra-period patterns that aggregate numbers may hide.
