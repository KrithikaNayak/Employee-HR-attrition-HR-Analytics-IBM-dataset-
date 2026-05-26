#  Employee-HR-attrition-HR-Analytics-IBM-dataset
## Project Overview
Employee turnover costs organizations significant time, money, and productivity. This project performs an in-depth Exploratory Data Analysis (EDA) on the IBM HR Analytics Employee Attrition dataset to uncover the underlying factors that drive employees to leave their jobs. By mapping patterns across demographics, job roles, satisfaction levels, and compensation, this analysis provides actionable, data-driven recommendations to help HR departments optimize retention strategies.

## Dataset Description
The dataset used is `HR-Employee-Attrition.csv`, which contains information on **1,470 employees** across **35 features**.
  * **Target Variable:** `Attrition` (Yes/No)
  * **Key Feature Categories:**
  * **Demographics:** Age, Gender, Marital Status, Education, Education Field.
  * **Work Profiles:** Department, Job Role, Job Level, Total Working Years, Years at Company, Business Travel, Overtime.
  * **Compensation:** Monthly Income, Daily/Hourly/Monthly Rates, Stock Option Level, Percent Salary Hike.
  * **Surveys:** Environment Satisfaction, Job Satisfaction, Job Involvement, Relationship Satisfaction, Work-Life Balance.

## Data Preprocessing & Cleaning
Before diving into analysis, data wrangling was performed inside the Jupyter Notebook:
1. **Irrelevant Feature Removal:** Dropped constant and non-informative columns: `EmployeeCount`, `EmployeeNumber`, `Over18`, and `StandardHours`.
2. **Target Encoding:** Mapped the target variable `Attrition` from categorical (`Yes`/`No`) to numeric binary values (`1`/`0`).
3. **Categorical Categorization:** Utilized One-Hot Encoding (`pd.get_dummies()`) to transform categorical strings into fully numeric structures, preparing the dataset (`df_final`) for correlation mapping

## Key Insights & Findings
### 1. Top Positive Drivers of Attrition (Risk Factors)
* **Overtime:** Working overtime ($\approx +0.25$ correlation coefficient) is the strongest indicator of voluntary turnover. Employees working extra hours leave at a significantly higher rate.
* **Commute Distance:** Higher values in `DistanceFromHome` show a strong tie to higher turnover.
* **Job Hopping:** Employees with a high `NumCompaniesWorked` historical metric demonstrate higher attrition rates.
### 2. Top Negative Drivers of Attrition (Retention Factors)
* **Experience & Tenor:** `TotalWorkingYears` ($\approx -0.17$) and `YearsAtCompany` show that seasoned and long-term employees are highly stable.
* **Job Seniority & Wealth:** Higher `JobLevel` ($\approx -0.17$) and higher `MonthlyIncome` ($\approx -0.16$) strongly correlate with lower turnover risk.
### 3. Segmented Summaries
* **Job Roles:** *Sales Representatives*, *Laboratory Technicians*, and *Human Resources* positions suffer from the highest attrition rates. Conversely, *Research & Development* features some of the highest retention numbers.
* **Education Field:** Employees holding degrees in *Human Resources* and *Technical Fields* show a much greater propensity to quit compared to fields like *Life Sciences* or *Medical*.
* **Marital Status:** *Single* employees leave the company much faster than *Married* or *Divorced* colleagues.
* **Gender:** *Male* employees exhibit slightly higher attrition numbers than female counterparts.

## Key Questions Answered
### 1. What factors are contributing most to employee attrition?
  Based on the data, Excessive Overtime is the strongest individual catalyst driving attrition, closely followed by Low Compensation & Job Level. This most heavily impacts Single employees—often younger workers with less tenure—as well as those facing Role-Specific Friction in high-stress, entry-level execution roles.
### 2. Which business units face the attrition problem?
  Organizational attrition is heavily concentrated in Sales, which has the highest overall turnover rate at 20.6% (92 out of 446 employees), followed closely by Human Resources at 19% (12 out of 63 employees). Conversely, Research & Development (R&D) stands as the most stable department with a much lower attrition rate of 13.8%.

## Strategic Recommendations
  To systematically lower turnover, management should deploy targeted policies:
  1)Manage Overtime: Audit high-risk teams (like Sales and Lab Techs) to implement strict overtime caps, hire auxiliary staff, or offer milestone bonuses.
  2)Adjust Compensation: Raise the baseline salary bands for Sales Representatives and Laboratory Technicians to align them closer to the company's retention average.
  3)Define Mobility Tracks: Create clear, accelerated promotion pathways for young, single, entry-level hires to provide a visible future and boost retention.

## Repository Structure
    1)HR-Employee-Attrition.csv → Raw dataset containing 1,470 entries
    2)HR Analytics(IBM HR data).ipynb → Jupyter Notebook containing data cleaning, visual plots & EDA
    3)README.md → Project documentation and insight report 
