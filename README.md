<div align="center">
 
# 📊 Accenture HR Analytics Dashboard
 
**Workforce, attrition, compensation and performance insights in one Power BI report**

 
[🎯 Overview](#-overview) • [📑 Pages](#-report-pages) • [🧩 Data Model](#-data-model) • [🧮 KPIs](#-key-measures) • [🚀 Setup](#-getting-started)
 
</div>
 
---
 
## 🎯 Overview
 
This project turns HR data into an interactive dashboard that helps answer:
 
- 👥 How is the workforce spread across departments, locations and job levels?
- 🚪 Who is leaving, and why?
- 💰 How does salary vary by department, level, gender and city?
- 🏆 Where are the high performers and promotions?
 ## 🎥 Video Demonstration

[![Watch Video](https://img.shields.io/badge/🎥-Watch_Video-red?style=for-the-badge)](https://drive.google.com/file/d/1RVzDwL4HN7tRSKfFxeK4Q8DvP4GNtHNl/view?usp=sharing) 
## ⚡ At a Glance
 
| 👥 Employees | ✅ Attrition records | 🏢 Departments | 📍 Locations | 🧾 Recruitment rows |
|:---:|:---:|:---:|:---:|:---:|
| **50,000** | **8,000** | **15** | **12** | **500,000** |
 
## 📑 Report Pages
 
| Page | What it shows |
|---|---|
| 🏠 **Home** | Landing page |
| 👥 **Workforce Overview** | Headcount, tenure, gender mix, department and city distribution |
| 🔄 **Attrition & Retention** | Exit reasons, attrition by department and gender, exit tenure, trend |
| 💰 **Compensation & Salary** | Payroll, average, median and highest salary, salary vs experience |
| 🏆 **Performance & Promotion** | Rating, promotions, high performers, training completion, talent scorecard |
| 📈 **Executive HR Summary** | Top KPIs, department health score, employee lifecycle funnel |
 
🎛️ **Slicers across pages** include Department, Location, Job Level, Gender, Year and Quarter (availability varies by page).
 
## 🧩 Data Model
 
```mermaid
erDiagram
    DimEmployee }o--|| DimDepartment : DepartmentID
    DimEmployee }o--|| DimLocation : LocationID
    DimEmployee }o--|| DimJobLevel : JobLevelID
    FactWorkforce ||--|| DimEmployee : EmployeeID
    FactCompensation ||--|| DimEmployee : EmployeeID
    FactPerformance }o--|| DimEmployee : EmployeeID
    FactTraining }o--|| DimEmployee : EmployeeID
    FactAttrition |o..o| DimEmployee : "EmployeeID (inactive)"
    FactRecruitment }o--|| DimDate : DateKey
    FactRecruitment }o--|| DimDepartment : DepartmentID
    FactRecruitment }o--|| DimLocation : LocationID
```
 
`FactAttrition` also links directly to Department, Location and Job Level.
 
| Table | Rows | Contents |
|---|---:|---|
| `DimEmployee` | 50,000 | Name, gender, department, location, level |
| `FactWorkforce` | 50,000 | Salary, tenure, experience, active flag |
| `FactCompensation` | 50,000 | Base salary, bonus, variable pay |
| `FactPerformance` | 150,000 | Rating, promotion and high-performer flags |
| `FactTraining` | 250,000 | Course category, completion flag |
| `FactRecruitment` | 500,000 | Candidate, source, stage, date |
| `FactAttrition` | 8,000 | Exit reason by employee |
 
## 🧮 Key Measures
 
| KPI | Logic |
|---|---|
| 👥 Total Employees | `COUNTROWS(DimEmployee)` |
| 🚪 Attrition Rate | Distinct exits ÷ distinct employees × 100 |
| 💵 Avg Salary (LPA) | Average base salary ÷ 100,000 |
| 🧾 Payroll (Cr) | Total base salary ÷ 10,000,000 |
| ⭐ Avg Rating | Average performance rating |
| 📈 Promotion Rate | Promoted employees ÷ total employees |
| 🎓 Training Completion % | Average of completion flag |
 
<details>
<summary>💡 <b>View sample DAX</b></summary>
 
```dax
Attrition Rate =
DIVIDE(
    DISTINCTCOUNT(FactAttrition[EmployeeID]),
    DISTINCTCOUNT(DimEmployee[EmployeeID]),
    0
) * 100
 
High Performer % =
DIVIDE([High Performers], [Total Employees])
```
 
</details>
 
## 🚀 Getting Started
 
1. 📥 Download or clone this repository.
2. 🖥️ Open `ACCENTURE_PROJECT_4_.pbix` in **Power BI Desktop**.
3. 🔗 To refresh data, go to **Transform data → Data source settings** and point each source to your CSV files.
4. 🔄 Click **Refresh** and explore with the slicers.
 
## 🛠️ Tools Used
 
📊 Power BI Desktop · 🧮 DAX · 🔧 Power Query (M) · 🗂️ CSV
 
## 👤 Author
 
**Your Name** · Kush kumar

 
<div align="center">
 
⭐ **If you found this project useful, give it a star!** ⭐
 
<sub>Portfolio project for learning purposes. Not affiliated with or endorsed by Accenture.</sub>
 
</div>
 
