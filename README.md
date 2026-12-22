# Global Data Job Market Analytics & Salary Dashboard (Microsoft Excel)

A two-part **Microsoft Excel** portfolio exploring **32,672 global data job postings** across **10 core job titles**, **111 countries**, and **5 employment types**. This repository pairs an **interactive salary benchmarking dashboard** with a **Power Pivot market & skills analysis workbook**.

> ### Check Out My Work!
> * **Project 1 (Interactive Salary Dashboard):** - (Project_1-Dashboard)
> * **Project 2 (Job Market & Skills Analysis):** - (Project_2-Analysis)

---

## Project 1: Interactive Data Science Salary Dashboard

An interactive, user-protected **Microsoft Excel** dashboard that lets users filter by **Job Title**, **Country**, and **Employment Type** via validated dropdowns to instantly inspect median salary benchmarks, top hiring platforms, and posting counts.

![Data Science Salary Dashboard Overview]([assets/1_Salary_Dashboard_Final_Dashboard.jpg](https://github.com/KingofHell-prog/Excel_Projects-Data-Analytics/blob/main/Images/1_Salary_Dashboard.png))

### Key Features & Excel Architecture
* **Dynamic Multi-Criteria Filtering:** Driven by Named Ranges, Data Validation dropdowns (`Job Title`, `Country`, `Type`), `XLOOKUP`, `COUNTIFS`, and conditional `MEDIAN(IF)` array formulas.
* **Self-Updating Summary Tables:** Uses `SORT` and `FILTER` dynamic array functions to re-rank roles and employment types automatically on every filter change.
* **Conditional Series Highlighting:** Visually spotlights the active user selection (e.g., **Data Analyst**, **Full-time**, **United States**) in dark teal against peer categories.
* **Production Polish:** Built on structured Excel Tables with hidden calculation layers and worksheet/object protection for an error-free end-user experience.

### Dashboard Breakdown & Visuals

#### 1. Role-Level Median Salary Table (Backend View)
The underlying summary table calculates the baseline median annual salary for each of the 10 tracked roles using conditional array formulas (`$90,000` for **Data Analyst** and **Business Analyst** up to `$155,000` for **Senior Data Scientist**).

![Median Salary Summary Table](assets/1_Salary_Dashboard_Screenshot1.png)

#### 2. Median Salary by Job Title Comparison
This horizontal bar chart dynamically sorts all 10 job titles from highest to lowest median salary and highlights the currently selected role (**Data Analyst: $90,000**) against higher-paying engineering and science tiers (**Senior Data Scientist: $155,000**, **Machine Learning Engineer: $150,000**, **Senior Data Engineer: $150,000**, and **Data Scientist: $130,000**).

![Median Salary by Job Title Chart](assets/1_Salary_Dashboard_Chart1.png)

#### 3. Global Job Market Geographic Distribution
A filled world map chart visualizes global posting availability across 111 countries so users can immediately see regional demand intensity while changing the country dropdown filter.

![Global Job Market Country Map](assets/1_Salary_Dashboard_Country_Map.jpg)

#### 4. Key KPI Snapshot (Sample Selection: Data Analyst | United States | Full-time)
* **Median Salary:** `$90,000`
* **Top Job Platform:** `Indeed`
* **Job Count:** `5,849` postings

---

## Project 2: Data Job Market & Skills Analysis

An exploratory analytics workbook built in **Microsoft Excel** using **Power Pivot Data Modeling**, **Pivot Tables**, and **dynamic slicers** to uncover relationships between **median compensation**, **skill density**, **geographic pay gaps (US vs. Non-US)**, and **skill demand likelihood**.

### Data Model & Architecture
To analyze both job-level salaries and individual skill frequencies without duplicating salary records, the workbook uses a **1-to-Many (`1 : *`) relational data model** inside Excel Power Pivot linking `data_jobs_all` to `data_jobs_skill` on `job_id`.

![Power Pivot 1-to-Many Data Model](assets/2_Project_Analysis_Screenshot5.jpg)

### Analytical Findings & Visuals

#### 1. Do More Skills Get You Better Pay? (`Salary_Vs_Skills`)
Across all postings, there is a positive correlation between the average number of skills requested per posting and median annual compensation:
* **Highest Skill Density:** **Senior Data Engineer** (~8.1 skills, `$147,500`) and **Data Engineer** (~7.0 skills, `$125,000`).
* **Highest Median Pay:** **Senior Data Scientist** (`$155,000` with ~5.3 skills).
* **Entry/Analyst Tier:** **Business Analyst** (`$85,000`, ~3.3 skills) and **Data Analyst** (`$90,000`, ~3.6 skills).

![Median Salary vs Skills Requested Per Job Posting](assets/2_Project_Analysis_Chart1.png)

#### 2. Geographic Compensation Comparison: US vs. Non-US (`Salary_Analysis`)
Using an interactive `job_country` slicer alongside Pivot Table comparisons, the workbook breaks down median annual pay across 8 core roles:
* **Overall Median:** `$118,940` (**US**) vs. `$111,175` (**Non-US**).
* **Largest US Premiums:** **Machine Learning Engineer** (`$150,000` US vs. `$101,029` Non-US) and **Software Engineer** (`$125,000` US vs. `$89,100` Non-US).
* **Near-Parity Roles:** **Data Analyst** (`$90,000` both) and **Senior Data Engineer** (`$150,000` US vs. `$147,500` Non-US).

![US vs Non-US Median Salary Comparison Table with Slicer](assets/2_Project_Analysis_Chart2.jpg)

#### 3. Top 10 In-Demand Skills (`Skill_Job_Analysis`)
Measures **Skill Likelihood (% of job postings)** for core technical tools. **SQL** (~70%) and **Python** (~66%) lead by a wide margin, followed by cloud and big-data tools including **AWS** (~43%), **Spark** (~31%), **Azure** (~31%), and **Snowflake** (~25%).

![Top Skills Likelihood in Job Postings](assets/2_Project_Analysis_Chart3.png)

#### 4. Pay vs. Demand Likelihood for Top 10 Skills (`Skill_Salary_Analysis`)
A dual-axis combo chart compares each skill's **Median Salary (bars, left axis)** against its **Skill Likelihood % (diamonds, right axis)** to separate baseline requirements from high-paying differentiators:
* **Highest Demand (Baseline Skills):** **SQL** (~52% likelihood, ~$92,500 median) and **Excel** (~40% likelihood, ~$84,500 median).
* **Highest Median Pay:** **Python** (~$98,500, ~29% likelihood), **Oracle** (~$95,000, ~7% likelihood), and **Tableau** (~$95,000, ~28% likelihood).

![Median Salary and Skill Likelihood of Top 10 Skills](assets/2_Project_Analysis_Chart4.png)

---

## How to Use
1. Open **`Salary_Dashboard.xlsx`** or **`Project_Analysis.xlsx`** in **Microsoft Excel (365 or 2021+ recommended)** for full dynamic array and Power Pivot support.
2. In **Project 1**, go to the **`Salary_Dashboard`** tab and choose any **Job Title**, **Country**, and **Employment Type** from the orange dropdowns.
3. In **Project 2**, explore `Salary_Vs_Skills`, `Salary_Analysis`, `Skill_Job_Analysis`, and `Skill_Salary_Analysis` using the interactive **Slicers**.

---

## Connect & Explore More
Check out my other analytics, Python, and web projects on GitHub: **[github.com/KingofHell-prog](https://github.com/KingofHell-prog)**
