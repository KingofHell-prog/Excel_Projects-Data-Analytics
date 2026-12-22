# Excel Data Job Market & Skills Analysis

![Do More Skills Get You Better Pay?](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Chart1.png?raw=true)

## Introduction

This exploratory analytics workbook was created to uncover what actually drives compensation in the global data job market—analyzing the relationship between **median salary**, **skill density**, **geographic location (US vs. Non-US)**, and **individual skill demand** using **Microsoft Excel** and **Power Pivot**.

By modeling job postings and skills in a relational schema, the workbook answers practical career questions for aspiring analysts, scientists, and engineers without double-counting salary records.

> **Check out my work here:** `Project_Analysis.xlsx` — [Excel_Projects-Data-Analytics](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics)

---

## Data Model & Architecture

Built inside **Excel Power Pivot** using a **1-to-Many (`1 : *`) relationship** linking the main postings table (`data_jobs_all`) to the exploded skills table (`data_jobs_skill`) via `job_id`.

![Power Pivot 1-to-Many Data Model](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Screenshot5.png?raw=true)

---

## Key Analytical Findings & Visuals

### 1. Geographic Pay Gap: US vs. Non-US (`Salary_Analysis`)
Using Pivot Tables paired with an interactive `job_country` slicer, this sheet compares median annual compensation across **8 core roles**:
* **Overall Median:** **$118,940 (US)** vs. **$111,175 (Non-US)**.
* **Largest US Premiums:** **Machine Learning Engineer** (`$150,000` US vs. `$101,029` Non-US) and **Software Engineer** (`$125,000` US vs. `$89,100` Non-US).
* **Near-Parity Roles:** **Data Analyst** (`$90,000` both) and **Senior Data Engineer** (`$150,000` US vs. `$147,500` Non-US).

![US vs Non-US Median Salary Comparison](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Chart2.png?raw=true)

### 2. Top 10 In-Demand Skills (`Skill_Job_Analysis`)
Measures **Skill Likelihood (% of job postings)** for core technical tools. **SQL** (~70%) and **Python** (~66%) dominate overall demand, followed by cloud and big-data platforms including **AWS** (~43%), **Spark** (~31%), **Azure** (~31%), and **Snowflake** (~25%).

![Top Skills Likelihood in Job Postings](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Chart3.png?raw=true)

### 3. Pay vs. Demand Likelihood by Skill (`Skill_Salary_Analysis`)
A dual-axis combo chart plots **Median Salary (bars)** against **Skill Likelihood % (diamonds)** to separate must-have baseline tools from high-paying differentiators:
* **Highest Demand (Baseline):** **SQL** (~52% likelihood, ~$92,500 median) and **Excel** (~40% likelihood, ~$84,500 median).
* **Highest Median Pay:** **Python** (~$98,500, ~29% likelihood), **Oracle** (~$95,000, ~7% likelihood), and **Tableau** (~$95,000, ~28% likelihood).

![Median Salary and Skill Likelihood of Top 10 Skills](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Chart4.png?raw=true)

### 4. Additional Workbook Views & Pivot Setup
Supporting screenshots from the underlying workbook configuration and analytical pivot views:

![Project Analysis View 3](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Screenshot3.png?raw=true)

![Project Analysis View 4](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/2_Project_Analysis_Screenshot4.png?raw=true)

---

## How to Use
1. Open **`Project_Analysis.xlsx`** in **Microsoft Excel**.
2. Explore each of the four analytical tabs: `Salary_Vs_Skills`, `Salary_Analysis`, `Skill_Job_Analysis`, and `Skill_Salary_Analysis`.
3. Use the interactive **Slicers** (e.g., `job_country`) to dynamically slice salaries and skill demand by market.

---

## Connect
Explore more of my projects on GitHub: **[github.com/KingofHell-prog](https://github.com/KingofHell-prog)**
