# ICU-Performance-Patient-Outcomes
Healthcare data analytics project evaluating ICU performance and patient outcomes using Power BI
# ICU Performance & Patient Outcomes Analysis

## Project Overview
This healthcare analytics project evaluates intensive care unit performance and patient outcomes using Power BI. The objective is to identify clinical trends and generate actionable insights that could support evidence-based decision-making in healthcare organizations.
ICU Power BI Project.pbix

## Project Objectives
- Evaluate ICU patient outcomes.
- Analyze mortality rates and length of stay.
- Identify trends in patient admissions.
- Explore factors associated with clinical outcomes.
- Demonstrate the application of healthcare analytics in clinical settings.

## Tools and Skills
- Microsoft Power BI
- Power Query
- DAX
- Data cleaning and transformation
- Data modeling
- Data visualization
- Healthcare data interpretation

## Data Source
**Dataset:** MIMIC-IV Clinical Database Demo v2.2
**Source:** https://physionet.org/content/mimic-iv-demo/2.2/
The dataset contains de-identified clinical data used to analyze ICU performance and patient outcomes
## Dashboard Preview

# ICU Performance Overview
<img width="676" height="374" alt="ICU Performance" src="https://github.com/user-attachments/assets/ace3e800-8cbb-45e9-87eb-49d8007f2c4e" />

# Patient Outcomes 
<img width="671" height="374" alt="ICU Patient Outcomes and Utilization" src="https://github.com/user-attachments/assets/2fb09409-0186-42f6-9314-d932b2887a45" />

### Clinical Insights and Key Findings
<img width="699" height="384" alt="Clinical Insights and Key Findings" src="https://github.com/user-attachments/assets/4b6605a6-9503-469f-a5c5-f13458f32c9d" />

## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total ICU Stays | 140 |
| Total ICU Patients | 100 |
| Total Hospital Admissions | 275 |
| Average ICU Length of Stay | 3.68 days |
| Hospital Mortality Rate | 5.45% |
| ICU Stays Under 3 Days | 60.7% |

## Key Findings

- Of the 140 ICU stays analyzed, 85 (60.7%) lasted fewer than three days, indicating that shorter ICU stays accounted for the majority of observed ICU utilization.

- Hospital mortality rates varied across ICU units, with the Coronary Care Unit (CCU) demonstrating the highest observed mortality rate.

- Emergency and observation admissions generally had longer ICU stays than elective admissions.

- The ICU patient population consisted of 57% male and 43% female patients.

- Emergency department admissions represented the largest hospital admission category in the dataset.

## Clinical Implications and Recommendations

### ICU Resource Planning
Examine ICU admission patterns and length-of-stay trends to support bed capacity planning, staffing decisions, and resource allocation.

### Mortality Monitoring
Investigate variations in hospital mortality across ICU units while accounting for patient severity, admission characteristics, and differences in sample sizes.

### Patient Flow Optimization
Evaluate factors associated with prolonged ICU stays to identify opportunities for improving patient flow and discharge planning.

## Methodology

Descriptive analytics was conducted using Microsoft Power BI and DAX measures to evaluate ICU stays, hospital admissions, patient demographics, length of stay, and hospital mortality.

Interactive dashboards and filters were developed to explore clinical outcomes and utilization patterns across ICU units, gender, and admission types.

## Limitations

- The MIMIC-IV Clinical Database Demo contains a limited sample of patients.
- Dates are shifted to protect patient privacy.
- Mortality comparisons were not adjusted for patient severity, comorbidities, or other clinical risk factors.
- Findings are descriptive and do not establish causal relationships.
- Results should not be generalized to the broader ICU patient population without further validation.

## About the Analyst
As a respiratory therapist with ICU experience and a graduate student pursuing a master's degree in Healthcare Analytics, I am interested in leveraging clinical knowledge and analytical skills to improve patient outcomes and support healthcare decision-making.
## Download Interactive Power BI Report

[Download the Power BI Report (.pbix)](https://github.com/KennySB26/ICU-Performance-Patient-Outcomes/blob/main/ICU%20Power%20BI%20Project.pbix)

Open the downloaded file using Microsoft Power BI Desktop
to explore the interactive dashboards, slicers, and visualizations.
