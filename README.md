# Data-Professional-Survey-Dashboard

A Power BI dashboard project analyzing survey responses from data professionals around the world. This project focuses on salary trends, programming language preferences, demographics, and workplace satisfaction using interactive visualizations.

---

# 📌 Overview

This project analyzes a real-world survey dataset of data professionals. The dashboard provides insights into salaries, demographics, favorite programming languages, and employee satisfaction metrics.

The goal of this analysis is to understand certain trends in the data industry and present the findings through clear and interactive Power BI visualizations.

---

# 🎯 Objectives

- Analyze demographics of data professionals
- Identify popular programming languages
- Compare average salaries across job titles
- Examine salary differences based on gender
- Measure happiness with work-life balance and salary
- Present insights through interactive dashboards

---

# 🛠 Tools & Technologies

- **Power BI Desktop** — Data visualization and dashboard creation
- **Power Query** — Data cleaning and transformation
- **DAX (Data Analysis Expressions)** — Calculations and measures

---

# 📈 Dashboard Visualizations

The dashboard includes the following visualizations:

- 🌍 Country where survey candidates live
- 💻 Favorite programming languages
- 💰 Average salary by job title
- 👨‍💼👩‍💼 Average salary based on gender
- 👥 Count of survey takers
- 🎂 Average age of survey takers
- 😊 Happiness with work-life balance
- 💵 Happiness with salary

---

# 🧹 Data Cleaning & Transformation

Data cleaning and preprocessing were performed using **Power Query**.

### Steps Performed:
- Removed unnecessary columns
- Removed duplicate records
- Changed and standardized string formats
- Cleaned inconsistent values

---

# 🧠 DAX Calculations

DAX was used to:
- Create calculated measures
- Convert salary ranges into average values
- 
## Example DAX Measures

```DAX
Average Salary = AVERAGE(SurveyData[Salary])

Survey Takers = COUNT(SurveyData[RespondentID])

Average Age = AVERAGE(SurveyData[Age])
```

---

# 📊 Key Insights

- Identified the most popular programming languages among data professionals
- Compared salary trends across different job roles
- Analyzed salary differences based on gender
- Measured employee satisfaction regarding salary and work-life balance
- Observed the geographical distribution of survey participants

---
