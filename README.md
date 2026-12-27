# 🏥 Health Data Analysis Dashboard

An interactive multi-page Power BI dashboard designed to analyze hospital operations, patient demographics, treatment effectiveness, and financial metrics across multiple healthcare facilities.

---

## 📌 Problem Statement
Healthcare facilities generate massive amounts of data daily—ranging from patient admissions and diagnoses to treatment costs and recovery ratings. Without a centralized visual system, hospital administrators struggle to:
- Track overall treatment expenses and daily operational costs.
- Identify trends in patient admissions across different demographics (Age, Gender, Blood Type).
- Evaluate doctor workloads and hospital-wise recovery performance.

---

## 🎯 Purpose
The primary goal of this project is to transform raw healthcare and clinical records into actionable insights. It enables stakeholders to monitor key performance indicators (KPIs), optimize hospital resource allocation, compare treatment methodologies, and improve overall patient recovery outcomes.

---

## 💡 How This Project Helps in Healthcare Analysis
This dashboard serves as a decision-support tool for hospital administrators, financial analysts, and clinical managers in the following ways:

1. **Financial & Cost Optimization:**
   - Tracks **Total Billing (\$9.44M)** alongside **Total Daily Operational Costs (\$998.36K)** to help management monitor revenue vs. daily expenses.
   - Identifies high-cost treatments and diagnoses so hospitals can optimize budgeting and insurance claim processing.

2. **Resource & Staff Allocation:**
   - Analyzes **Doctor Workload** (e.g., identifying physicians handling the highest patient volumes like *David Moore*) to prevent burnout and balance shift schedules.
   - Tracks **Room Number & Hospital Utilization** across facilities to manage bed capacity efficiently.

3. **Clinical Quality & Recovery Benchmarking:**
   - Compares **Average Recovery Ratings (5.44 overall)** across different hospitals and treatment types (*Surgery, Counseling, Medication, Physical Therapy*).
   - Helps clinical teams identify which facilities or treatment plans yield faster patient recovery and where quality improvements are needed.

4. **Seasonal & Demographic Demand Forecasting:**
   - Monthly admission trends highlight peak seasons (such as spikes in *Flu* or *Covid-19*), enabling hospitals to stock medications and prepare staff in advance.
   - Demographic breakdowns (Age, Gender, Blood Type) assist blood banks and specialized departments in maintaining adequate inventory.

---

## 🛠️ Tech Stack
- **Data Visualization & BI:** Microsoft Power BI (DAX, Power Query, Interactive Slicers, Multi-page Navigation)
- **Data Processing & Cleaning:** Microsoft Excel / CSV Data Modeling (Handling missing values, merging relational tables via `PatientID`)
- **Dataset:** Two relational datasets (`Patient Clinical Records` & `Hospital Treatment Logs`) comprising **1,000 patient records** from **2021 to 2023**.

---

## 📊 Key Outcomes & Insights

### Page 1: Patient & Financial Overview
- **Total Patients:** 1,000 | **Average Patient Age:** 50.50 years | **Total Billing:** \$9.44M
- **Demographics:** Balanced gender distribution among admitted patients (`Male: 33.7%`, `Other: 33.4%`, `Female: 32.9%`).
- **Diagnosis & Treatment:** **Diabetes** accounts for the highest share of treatments (`20.8%`), followed closely by **Asthma** (`20.3%`) and **Covid-19** (`20.2%`).
- **Doctor Workload:** Identified top-performing physicians by patient volume, led by **David Moore** (8 patients).

### Page 2: Hospital & Recovery Performance
- **Network Scale:** Analyzed **6 hospitals** (including *Green Valley Medical Center*, *Silver Oak Medical Plaza*, *Cedar Sinai Clinic*, *Maple Grove Health Facility*, and *Riverside Hospital*) and **369 doctors**.
- **Operational Cost:** Total daily operational cost recorded at **\$998.36K** with an **Average Recovery Rating of 5.44**.
- **Blood Type & Recovery:** Patients with **O- blood type** showed the highest average recovery rating (`5.82`), whereas **AB-** had the lowest (`5.23`).
- **Treatment Distribution:** Evaluated patient counts across **Surgery, Counseling, Medication, and Physical Therapy** segmented by gender and hospital.

---
## 📸 Dashboard Previews

### 1. Patient & Financial Overview
![Patient and Financial Overview](https://github.com/kavita-analytics/Healthcare-Dashboard-Project/blob/main/Patient%20Analysis.png)

### 2. Hospital & Recovery Performance
![Hospital and Recovery Performance](https://github.com/kavita-analytics/Healthcare-Dashboard-Project/blob/main/Doctor%20Analysis.png)

## 🏁 Conclusion
This dashboard bridges the gap between raw clinical data and strategic healthcare management. By integrating patient billing with hospital recovery metrics, decision-makers can easily spot high-cost areas, balance doctor workloads, and benchmark hospital performance to enhance patient care quality.

---
