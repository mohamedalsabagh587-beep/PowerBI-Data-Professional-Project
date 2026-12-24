# PowerBI-Data-Professional-Project

## Projects in This Repository

1. **[AdventureWorks2022 Sales, Pricing & Discount Analysis](./adventureworks_sales_analysis)** — End-to-end SQL Server (`T-SQL`) & Power BI dashboard analyzing top products by revenue, product color vs. unit margin, and discount impact on order quantity.
2. **[Data Professional Survey Dashboard](./data_professional_survey_project)** — Power BI dashboard exploring salaries, demographics, and programming language preferences from a global data survey.


## 📊 Data Professional Survey Dashboard (Power BI Project)

### 🚀 Project Overview
An end-to-end data analysis project exploring a global survey of data professionals. The goal of this project is to clean raw survey data, transform text ranges into numerical values, and build an interactive Power BI dashboard to extract insights regarding salaries, demographics, and programming language preferences.

### 🛠️ Tools & Technologies Used
* **Power BI Desktop:** Dashboard design, data modeling, and layout formatting.
* **Power Query:** Data cleaning, handling missing values, splitting columns, and conditional column transformations.
* **Excel:** Initial data inspection.

### 🧹 Data Cleaning & Transformation (Power Query)
* Handled messy salary ranges by splitting minimum and maximum bounds to compute a clean `AVG_Salary` numeric column.
* Cleaned text data for job roles, industries, and programming languages.
* Removed data format errors and optimized data loading performance.

### 📈 Key Dashboard Insights
* **Demographics:** Analyzed age distribution, geographical spread, and metrics of data professionals.
* **Compensation:** Evaluated average salaries and overall financial benchmarks.
* **Job Satisfaction:** Measured work-life balance and salary satisfaction metrics using gauge charts and KPI cards.

### 📊 Dashboard Preview
![Data Professional Survey Dashboard](data_professional_survey_project/visuals/data_professional_survey_dashboard.png)

### Repository Structure
* `data_professional_survey_project/dashboard/Data_Professional_Survey_Dashboard.pbix` — Interactive Power BI Desktop report
* `data_professional_survey_project/visuals/data_professional_survey_dashboard.png` — Dashboard preview screenshot

---

**Author:** Mohamed Al Sabagh — Aspiring Remote Data Analyst
