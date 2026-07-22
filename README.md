# 🏥 Hospital Patient Analysis

## 📌 Project Overview

This project analyzes hospital patient records to explore patient demographics, medical conditions, admission patterns, billing costs, and treatment outcomes. The objective is to identify healthcare trends and generate insights that can support hospital management in improving operational efficiency and patient care.

Using Exploratory Data Analysis (EDA) in Google Colab and an interactive dashboard in Google Looker Studio, this project transforms raw healthcare data into meaningful insights for data-driven decision-making.

---

## 📂 Dataset

- **Dataset:** Healthcare Dataset
- **Source:** Kaggle
- **Records:** 55,500 patient recordss
- **Features:**
  - Patient ID
  - Age
  - Gender
  - Blood Type
  - Medical Condition
  - Admission Type
  - Admission Date
  - Discharge Date
  - Doctor
  - Hospital
  - Medication
  - Test Results
  - Billing Amount
  - Insurance Provider
  - Room Number

---

## 🛠️ Tools & Technologies

- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Looker Studio
- Git & GitHub

---

## 📊 Dashboard Preview

![Dashboard Preview](images/dashboard.png)

The dashboard provides interactive insights into:

- Total Patients
- Average Billing Amount
- Average Length of Stay
- Patient Demographics
- Medical Condition Distribution
- Admission Type Analysis
- Billing Analysis
- Insurance Provider Analysis
- Hospital Performance
- Monthly Admission Trend

---

## ❓ Business Questions

This project answers the following questions:

1. What is the overall overview of hospital patients and healthcare utilization?
2. Which medical conditions are most commonly diagnosed?
3. How are patients distributed across different age groups and genders?
4. Which admission types are most frequently recorded?
5. How does billing amount vary across medical conditions?
6. Which insurance providers are most commonly used?
7. How long do patients stay in the hospital?
8. How do admission trends change over time?
9. Which hospitals receive the highest number of patients?
10. Are there relationships among age, billing amount, and length of stay?

---

## 🔍 Key Findings

- The dataset contains **55,500 patient records** covering multiple hospitals and medical conditions.
- Adult and senior patients account for the largest proportion of hospital admissions.
- Medical conditions such as **arthritis, diabetes, hypertension, obesity, asthma, and cancer** are among the most frequently reported.
- Emergency admissions represent a significant portion of total hospitalizations.
- Billing amounts vary considerably across different medical conditions and admission types.
- Most patients experience relatively short hospital stays, while a smaller group requires longer treatment.
- Insurance utilization is distributed across multiple providers without a single dominant insurer.
- Correlation analysis indicates weak relationships between age, billing amount, and length of stay, suggesting that multiple factors influence healthcare costs.

---

## 💡 Business Recommendations

Based on the analysis, the following recommendations are proposed:

- Allocate healthcare resources according to the most frequently diagnosed medical conditions.
- Develop preventive healthcare programs targeting adults and senior patients.
- Monitor emergency admission trends to optimize hospital capacity planning.
- Analyze high-cost medical conditions to improve cost efficiency and financial planning.
- Collaborate with insurance providers to enhance claim processing and patient services.
- Continuously monitor patient length of stay to improve operational efficiency and bed utilization.
- Utilize data-driven dashboards to support hospital management and strategic decision-making.

---

## 📁 Repository Structure

```text
Hospital-Patient-Analysis/
│
├── dashboard/
│   ├── Hospital_Dashboard.pbit
│   ├── Hospital_Dashboard.pbix
│
├── data/
│   ├── raw/
│   │   └── healthcare_dataset.csv
│   └── processed/
│       └── healthcare_clean.csv
│
├── notebook/
│   └── Hospital_Analysis.ipynb
│
├── images/
│   ├── dashboard.png
│   ├── patient_demographics_1.png
│   ├── patient_demographics_2.png
│   ├── medical_conditions.png
│   ├── admission_type.png
│   ├── billing_analysis.png
│   ├── insurance_analysis.png
│   ├── length_of_stay.png
│   └── correlation_heatmap.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/viviashilah/Hospital-Patient-Analysis.git
```

2. Open the notebook using **Google Colab**.

3. Upload the dataset (if it is not included in the repository).

4. Run all notebook cells to reproduce the analysis.

5. Open the Google Looker Studio dashboard using the provided link in:

```text
dashboard/
└── looker_studio_link.txt
```

---

## 📈 Dashboard Features

The interactive dashboard includes:

- KPI Cards
- Patient Demographics
- Medical Condition Analysis
- Admission Type Analysis
- Billing Analysis
- Insurance Provider Analysis
- Hospital Performance
- Length of Stay Analysis
- Monthly Admission Trend
- Interactive Filters by Gender, Age Group, Medical Condition, and Admission Type

---

## 👤 Author

**Zulfianti Rahmawati Ashilah**

- Aspiring Data Analyst
- GitHub: https://github.com/viviashilah
- LinkedIn: https://linkedin.com/in/zulfianti-ashilah

---

⭐ If you find this project useful, feel free to star this repository!