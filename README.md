# 🏥 Hospital Patient Analysis

![Project Preview](images/hospitalcover.png)

# Project Overview

This project focuses on analyzing hospital patient data to understand patient demographics, medical conditions, admission patterns, healthcare costs, and length of hospital stays.

The analysis uses Exploratory Data Analysis (EDA) and data visualization techniques to uncover patterns, trends, and relationships between different variables that can provide valuable insights for hospital management.

Using Python in Google Colab and an interactive dashboard, this project transforms raw healthcare data into meaningful insights that support data-driven decision-making.

## 🎯 Analysis Objectives

1. Analyze patient demographics based on age, gender, blood type, and medical conditions.
2. Identify patient admission patterns based on admission type, time periods, and insurance providers.
3. Evaluate healthcare costs and length of stay across medical conditions, age groups, and admission types.
4. Present analytical findings through an interactive dashboard to identify trends and support data-driven decisions.

## 🛠️ Libraries and Dependencies

- pandas
- numpy
- matplotlib
- seaborn

## 📊 Dataset Overview

The dataset used in this project is sourced from [Kaggle – Healthcare Dataset](https://www.kaggle.com/datasets/prasad22/healthcare-dataset).

It contains **55,500 patient records** from various hospitals, covering patient demographics, medical conditions, admission history, billing information, and test results.

The dataset consists of 15 main features:

| # | Column | Non-Null Count | Dtype |
|---|---|---|---|
| 0 | Name | 55500 non-null | object |
| 1 | Age | 55500 non-null | int64 |
| 2 | Gender | 55500 non-null | object |
| 3 | Blood Type | 55500 non-null | object |
| 4 | Medical_Condition | 55500 non-null | object |
| 5 | Date of Admission | 55500 non-null | object |
| 6 | Discharge Date | 55500 non-null | object |
| 7 | Doctor | 55500 non-null | object |
| 8 | Hospital | 55500 non-null | object |
| 9 | Insurance | 55500 non-null | object |
| 10 | Billing Amount | 55500 non-null | float64 |
| 11 | Room Number | 55500 non-null | int64 |
| 12 | Admission_Type | 55500 non-null | object |
| 13 | Medication | 55500 non-null | object |
| 14 | Test_Results | 55500 non-null | object |

**Data Types:**
- float64: 1 column
- int64: 2 columns
- object: 12 columns

## 🧹 Data Preparation

Data preparation was performed to ensure data quality before proceeding with further analysis. The initial step involved checking each column for missing values.

The results showed that all columns had **zero missing values**, meaning no imputation or row removal was necessary due to missing data.

| # | Column | Missing Values |
|---|---|---|
| 0 | Name | 0 |
| 1 | Age | 0 |
| 2 | Gender | 0 |
| 3 | Blood Type | 0 |
| 4 | Medical Condition | 0 |
| 5 | Date Of Admission | 0 |
| 6 | Discharge Date | 0 |
| 7 | Doctor | 0 |
| 8 | Hospital | 0 |
| 9 | Insurance | 0 |
| 10 | Billing Amount | 0 |
| 11 | Room Number | 0 |
| 12 | Admission Type | 0 |
| 13 | Medication | 0 |
| 14 | Test Results | 0 |
| 15 | Duration Of Stay | 0 |

**Total Missing Values: 0**

Next, data transformation was performed to create additional variables that could support the analysis, particularly for measuring the length of hospital stays.

The following steps were carried out:

**1. Date Conversion**

Convert the Date of Admission and Discharge Date columns into datetime format to enable date-based calculations and time analysis.

```python
df['Date of Admission'] = pd.to_datetime(df['Date of Admission'])
df['Discharge Date'] = pd.to_datetime(df['Discharge Date'])
```

**2. Duration of Stay**

Create a new column to calculate the number of days each patient spent in the hospital based on the difference between the discharge and admission dates.

```python
df['Duration Of Stay'] = (
    df['Discharge Date'] - df['Date of Admission']
).dt.days
```

**3. Age Group**

Categorize patients into different age groups to make demographic analysis and patient distribution easier to understand.

# 📈 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to answer key analytical questions and uncover insights into different aspects of hospital operations.

### Analysis 1: Patient Demographics

![Patient Demographics](images/patient_demographics_1.png)

The age distribution shows that the **Elderly** category has the highest number of patients, with 16,250 patients (29.28%), followed by Young Adults with 13,644 patients (24.58%). The Senior category accounts for 12,417 patients (22.37%), while Adults represent 12,301 patients (22.16%). Meanwhile, Children have the lowest representation, with only 888 patients (1.60%).

![Patient Demographics](images/patient_demographics_2.png)

The gender distribution is almost evenly balanced between male and female patients. There are 27,774 male patients (49.96%) and 27,726 female patients (50.04%). The difference is only 48 patients, indicating that neither gender significantly dominates the hospital's patient population.

Overall, the patient population consists predominantly of older age groups, with a nearly equal distribution between male and female patients.

### Analysis 2: Medical Condition Distribution

![Medical Conditions](images/medical_conditions.png)

The analysis of medical conditions shows that arthritis has the highest number of cases, with 9,308 cases, followed by diabetes, hypertension, obesity, asthma, and cancer.

This distribution provides an overview of the medical conditions most frequently encountered in the hospital and can help identify priorities for healthcare resource allocation.

### Analysis 3: Admission Type Analysis

![Admission Type](images/admission_type.png)

Admission type analysis examines how patients are admitted to the hospital across three categories: Emergency, Elective, and Urgent.

The results show that Elective admissions account for the largest proportion of patient admissions. This finding can help hospital management plan medical staffing and manage emergency service capacity more effectively.

### Analysis 4: Billing Amount Analysis

![Billing Analysis](images/billing_analysis.png)

This analysis examines variations in healthcare costs based on medical conditions and admission types.

The results reveal differences in billing amounts across patient categories. These insights can help identify high-cost treatment categories and support evaluations of hospital spending efficiency.

### Analysis 5: Insurance Provider Analysis

![Insurance Analysis](images/insurance_analysis.png)

This analysis explores how patients are distributed across different insurance providers.

The results show that patients are spread across several insurance providers, with no single provider significantly dominating the distribution. This information can help hospitals better understand their insurance coverage composition and evaluate claims administration processes.

### Analysis 6: Length of Stay Analysis

![Length of Stay](images/length_of_stay.png)

Length of Stay (LOS) analysis examines how long patients remain hospitalized.

The results indicate that most patients have relatively short hospital stays, while some require longer treatment periods, with the maximum stay reaching approximately 22 days.

These findings can help hospitals evaluate bed utilization and improve capacity planning.

# 📌 Conclusion

Based on the Exploratory Data Analysis, the dataset of 55,500 patient records provides an overview of patient demographics, medical conditions, admission patterns, healthcare costs, insurance providers, and length of hospital stays.

The analysis shows that adult and elderly patients make up the largest portions of the patient population. Arthritis, diabetes, hypertension, obesity, asthma, and cancer are among the most frequently reported medical conditions. In addition, Emergency admissions contribute significantly to the overall admission volume, making emergency service management an important aspect of hospital operational planning.

From a financial perspective, healthcare costs vary across medical conditions and admission types. Meanwhile, most patients have relatively short hospital stays. The correlation analysis also indicates that the relationships between age, billing amount, and length of stay are relatively weak, suggesting that other factors should also be considered when evaluating treatment costs and patient care requirements.

Overall, this project provides valuable insights that can help support healthcare resource management, improve operational efficiency, evaluate treatment costs, and assist hospital management in making data-driven decisions.

## 💡 Business Recommendations

Based on the analysis, the following recommendations can be considered:

1. **Healthcare Resource Allocation** – Allocate medical resources based on the medical conditions most frequently encountered to support service availability and treatment needs.
2. **Preventive Healthcare Programs** – Develop preventive healthcare programs focusing on adult and elderly patient groups.
3. **Emergency Capacity Planning** – Optimize emergency service capacity based on admission trends and patient demand.
4. **Cost Efficiency Monitoring** – Monitor and evaluate treatment costs, particularly for medical conditions associated with higher billing amounts.
5. **Insurance Management** – Strengthen coordination with insurance providers to improve administrative processes and claims management.
6. **Length of Stay Optimization** – Monitor patient length of stay to improve bed utilization and hospital capacity management.
7. **Data-Driven Decision Making** – Utilize interactive dashboards as a monitoring and evaluation tool to support better hospital management decisions.

# 📊 Dashboard Preview

![Hospital Dashboard Preview](images/dashboard.png)

An interactive dashboard was developed using Power BI to present the analysis results in a clear and accessible way.

The dashboard provides an overview of key hospital performance indicators, including:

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

**Dashboard Features:**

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

# 👩‍💻 Author

**Zulfianti Rahmawati Ashilah**

- Aspiring Data Analyst
- GitHub: [viviashilah](https://github.com/viviashilah)
- LinkedIn: [Zulfianti Ashilah](https://linkedin.com/in/zulfianti-ashilah)

---

⭐ If you find this project useful, feel free to star this repository!