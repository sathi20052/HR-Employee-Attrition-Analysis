# HR-Employee-Attrition-Analysis
HR attrition analysis of 1,470 employees using Python (Pandas) and Power BI, with a dashboard, key findings and retention recommendations.

HR Employee Attrition Analysis

Python (Pandas) + Power BI | IBM HR Analytics dataset (1,470 employees)

An end-to-end analysis of why employees leave a company: data cleaning and exploration in Python, followed by an interactive Power BI dashboard with KPIs, department, age, job satisfaction and tenure views.

HR Employee Attrition Dashboard

Business Problem

HR wants to understand who is leaving, and when, so that retention efforts can be focused where they matter most.

Key Findings
Metric	Result
Total employees	1,470
Employees who left	237
Overall attrition rate	16.12%
Average monthly income	6,502.93
R&D is the largest group. 65.4% of employees work in Research & Development, so retention work there protects the biggest part of the workforce.
Low job satisfaction drives exits. Attrition falls from 22.8% at the lowest satisfaction rating (1) to 11.3% at the highest (4).
Early-tenure exits are high. 43% of all leavers (102 of 237) left within their first 2 years, and 68% within 5 years.
Overtime is a strong signal. 30.5% of employees working overtime left, against 10.4% of those who did not. Overtime workers are 28% of staff but 54% of leavers.
Leavers earn less. Average monthly income is about 4,787 for those who left and 6,833 for those who stayed.
Recommendations
Run job satisfaction surveys and stay interviews for the lowest-rated groups.
Strengthen onboarding and early-career retention programs for the first 2 years.
Review overtime workloads, especially in roles with the highest attrition.
Review pay for lower-paid employees, who leave more often.
Process
Data cleaning (Python): checked shape, data types, missing values, duplicates and duplicate employee IDs, trimmed text, and validated experience columns for consistency.
Exploratory analysis (Python): attrition distribution, job satisfaction, income by department, and overtime vs attrition, using Pandas, Matplotlib and Seaborn.
Dashboard (Power BI): KPI cards, workforce overview by department, age distribution, attrition by job satisfaction, and attrition trend by years at company, with filters for Department, Gender and Job Role.
Tools Used

Python, Pandas, Matplotlib, Seaborn, Power BI, Google Colab

Repository Contents
File	Description
Employee_Attrition_Analysis.ipynb	Data cleaning and exploratory analysis
HR_Employee_Attrition_Dashboard.pbix	Power BI dashboard (open with Power BI Desktop)
HR_Employee_Attrition_Dashboard.png	Dashboard screenshot
HR_Attrition_Project.PPT.pptx	Project presentation
WA_Fn-UseC_-HR-Employee-Attrition.csv	Original dataset
HR_Employee_Attrition_Cleaned.csv	Cleaned dataset
Dataset

IBM HR Analytics Employee Attrition & Performance dataset (1,470 rows, 35 columns), a public fictional dataset created by IBM data scientists.

Author

Sathish D | Aspiring Data Analyst | Chennai, India LinkedIn
