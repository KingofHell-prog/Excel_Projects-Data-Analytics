# Excel Salary Dashboard

![Data Science Salary Dashboard](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/1_Salary_Dashboard.png?raw=true)

## Introduction

This interactive data jobs salary dashboard was created to help job seekers investigate salaries for their desired roles, compare compensation across countries and employment types, and identify the top hiring platforms—all inside a single, user-protected **Microsoft Excel** workbook.

Analyzing **32,672 global data job postings** across **10 core job titles**, **111 countries**, and **5 employment types**, the dashboard updates all KPIs, summary tables, and charts instantaneously whenever a user changes a dropdown selection.

> **Check out my work here:** `Salary_Dashboard.xlsx` — [Excel_Projects-Data-Analytics](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics)

---

## Key Features

* **Interactive Multi-Criteria Filtering:** Validated dropdown menus for **Job Title**, **Country**, and **Employment Type** powered by Named Ranges, `XLOOKUP`, `COUNTIFS`, and conditional `MEDIAN(IF)` array formulas.
* **Dynamic Summary Tables:** Self-updating tables built with `SORT` and `FILTER` dynamic array functions that automatically re-rank roles and employment types.
* **Conditional Series Highlighting:** Visually spotlights the active selection (e.g., **Data Analyst**, **Full-time**, **United States**) in dark teal against peer categories.
* **End-User Protection:** Built on structured Excel Tables with hidden calculation layers and worksheet/object protection for a clean, error-free experience.

---

## Dashboard Breakdown & Visuals

### 1. Role-Level Median Salary Table (Backend View)
Conditional array formulas calculate the baseline median annual salary across all 10 tracked roles—ranging from **$90,000** for **Data Analyst** and **Business Analyst** up to **$155,000** for **Senior Data Scientist**.

![Job Title Median Salary Table](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/1_Salary_Dashboard_Job_Title.png?raw=true)

### 2. Median Salary by Job Title
Compares median annual compensation across all 10 roles sorted from highest to lowest, highlighting the selected role (**Data Analyst: $90,000**) against senior and engineering tiers (**Senior Data Scientist: $155,000**, **Machine Learning Engineer: $150,000**, **Senior Data Engineer: $150,000**, and **Data Scientist: $130,000**).

![Median Salary by Job Title Chart](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/1_Salary_Dashboard_Chart1.png?raw=true)

### 3. Global Job Market Map
An animated world map visualizes posting availability across **111 countries**, giving instant regional context whenever the **Country** filter is updated.

![Global Job Market Country Map](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/1_Salary_Dashboard_Country_Map.gif?raw=true)

---

## Sample KPI Snapshot
*(Filter: **Data Analyst** | **United States** | **Full-time**)*
* **Median Salary:** `$90,000`
* **Top Job Platform:** `Indeed`
* **Job Count:** `5,849` postings

---

## How to Use
1. Open **`Salary_Dashboard.xlsx`** in **Microsoft Excel (365 or 2021+ recommended)** for dynamic array support.
2. Navigate to the **`Salary_Dashboard`** tab.
3. Select any **Job Title**, **Country**, and **Employment Type** from the orange dropdown cells.

---

## Connect
Explore more of my projects on GitHub: **[github.com/KingofHell-prog](https://github.com/KingofHell-prog)**
