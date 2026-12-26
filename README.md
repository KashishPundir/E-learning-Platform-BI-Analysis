# E-Learning Analytics & Student Dropout Risk Dashboard

An interactive Power BI project for exploring student performance, learning engagement, dropout-risk indicators, and academic alerts.

---
# Dashboard Link:
https://krmangalameduin-my.sharepoint.com/:u:/g/personal/2301420006_krmu_edu_in/IQDVJGPKkBrkS7mKw6yBZmVqASaH5_HTQPGR65zP11QZXxA?e=VKgHmR

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Dataset Overview](#dataset-overview)
- [Data Model & Analysis](#data-model--analysis)
- [Key Metrics](#key-metrics)
- [Power BI Features](#power-bi-features)
- [Business Questions](#business-questions)
- [Business Value](#business-value)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Author](#author)

---

## Project Overview

The **E-Learning Analytics & Student Dropout Risk Dashboard** is an interactive business intelligence solution built in Microsoft Power BI. It brings together student, academic, dropout-prediction, alert, and system-performance data to support exploration of academic outcomes and student engagement.

The project combines six Excel datasets containing **3,000 records in total**. Its three report pages focus on:

1. Executive Overview
2. Student academic performance and learning engagement.
3. Student dropout-risk indicators and alert trends.

The dashboard is designed to help users move beyond isolated totals and explore patterns across students, programs, courses, academic periods, and alert categories.

## Business Objectives

- Analyze academic performance across programs, courses, and semesters.
- Explore the relationship between attendance, GPA, and LMS engagement.
- Review student enrollment and academic-status distributions.
- Identify students marked as potential dropout risks in the supplied data.
- Examine alert categories and resolution status.
- Provide interactive reporting for academic monitoring and decision support.

---

## Dashboard Pages

### 1. Executive Overview

This page provides a high-level view of student demographics, academic performance, enrollment trends, and retention indicators across the institution.

**Visuals and analysis include:**

- Total Students, Average GPA, Average Attendance, At-Risk Students, and Graduated Students KPIs.
- Total Students by Program.
- Student Status Distribution by Program (Active, Graduated, Dropped).
- Attendance vs GPA Analysis.
- Students at Risk of Dropout by Program.
- Student Enrollment Trend by Academic Year.

**Purpose:** Provide decision-makers with a consolidated overview of student performance, engagement, enrollment patterns, academic status distribution, and dropout-risk indicators for quick institutional monitoring.
![Executive Overview Dashboard](Screenshots/Executive%20Overview.png)

### 2. Student Performance & Engagement

This page focuses on academic achievement, student learning behavior, and engagement patterns across programs and courses.

**Visuals and analysis include:**

- Average Academic Marks KPI.
- Best Performing Program and Lowest Performing Program KPIs.
- GPA Distribution Histogram.
- LMS Engagement vs GPA Analysis.
- Course-wise Academic Performance Matrix.
- Student Performance Category Distribution.
- Average GPA by Academic Program.

**Purpose:** Analyze academic performance across programs and courses while exploring how GPA and LMS engagement relate to student learning outcomes. The page helps identify performance trends and compare academic results across different student groups.

![Student Performance Dashboard](Screenshots/Student%20Performance%20%26%20Engagement.png)


### 3. Student Dropout Risk & Alerts

This page focuses on student retention, dropout-risk identification, and academic alert monitoring.

**Visuals and analysis include:**

- Students at Risk of Dropout KPI.
- Students at Risk (%) KPI.
- Total Risk Alerts KPI.
- Average Attendance of At-Risk Students KPI.
- Attendance & LMS Engagement by Risk Status.
- At-Risk Student Distribution by Program.
- Student-Level Academic and Risk Details Table.
- Student Alerts by Trigger Type and Resolution Status.
  
**Purpose:** Identify students exhibiting risk factors associated with dropout, analyze attendance and engagement patterns among at-risk students, monitor academic alerts, and support timely intervention strategies to improve student retention and success.

![Student Retention & Dropout Rate Analysis](Screenshots/Student%20Retention%20%26%20Dropout%20Risk.png)

---

## Dataset Overview

The project uses six Excel datasets, each reported as containing 500 records.

| Dataset              |   Records | Contents                                                                  |
| -------------------- | --------: | ------------------------------------------------------------------------- |
| `Student_Info`       |       500 | Student information, programs, enrollment dates, and status               |
| `Academic_Records`   |       500 | Course marks, GPA, attendance, and semester information                   |
| `Academic_Year`      |       500 | Academic year, program, and semester information                          |
| `Dropout_Prediction` |       500 | Attendance, GPA, LMS engagement, financial status, and dropout-risk flags |
| `Alerts`             |       500 | Student alerts, trigger categories, descriptions, and resolution status   |
| `System_Performance` |       500 | CPU usage, memory usage, processed data, and uptime metrics               |
| **Total**            | **3,000** | **Six datasets**                                                          |


## Data Model & Analysis

The dashboard was developed using six interconnected Excel datasets containing student academic, engagement, enrollment, dropout prediction, and alert information. Data was imported into Power BI and structured using a relational data model centered on common identifiers such as Student_ID, enabling analysis across multiple dimensions including programs, academic years, semesters, courses, and student statuses.

**Data Modeling & Preparation:**

The data preparation and modeling process included:

- Importing and transforming six Excel datasets using Power Query.
- Cleaning and validating data types to ensure accurate calculations and aggregations.
- Creating relationships between student, academic performance, dropout prediction, and alert datasets using shared identifiers.
- Reviewing relationship cardinality and cross-filter behavior to support accurate reporting.
- Developing calculated columns and DAX measures for KPI reporting and analytical insights.
- Structuring data to support student-level, course-level, program-level, and institution-level analysis.
- Implementing slicers and filter interactions to enable dynamic exploration across all report pages.

## Key Metrics

The report includes or is designed around the following KPI areas:

| Metric                     | What it communicates                                     |
| -------------------------- | -------------------------------------------------------- |
| Total Students             | Student population represented in the report             |
| Average GPA                | Overall academic performance                             |
| Average Attendance         | Attendance level across the selected data                |
| Average LMS Engagement     | Learning-platform engagement level                       |
| Predicted At-Risk Students | Students flagged in the supplied dropout-prediction data |
| Graduated Students         | Number of students with graduated status                 |
| Total Risk Alerts          | Total academic and engagement alerts generated                               |
| Students at Risk (%)       | Percentage of students predicted as at risk                    |


## Power BI Features


### Data Preparation & Modeling

- Excel data import and transformation using Power Query.
- Relational data modeling through shared identifiers.
- Data cleansing, validation, and type management.
- Creation of calculated columns and DAX measures.
- Support for multi-dimensional analysis across students, programs, courses, semesters, and academic years.
  
### Measures & Reporting

- DAX measures for KPI calculations and performance monitoring.
- Program-level, course-level, and student-level aggregations.
- Enrollment, engagement, performance, and retention reporting.
- Dynamic KPI cards and summary indicators across dashboard pages.
  
### Visualizations & Interactivity

- KPI cards for executive-level monitoring.
- Scatter plots for attendance, GPA, and LMS engagement analysis.
- Bar and column charts for program and risk comparisons.
- Histogram for GPA distribution analysis.
- Matrix visual for course-wise academic performance comparison.
- Trend analysis visual for student enrollment patterns.
- Detailed student-level tables for retention monitoring.
- Interactive slicers for Program, Academic Year, Semester, Student Status, and Dropout Prediction.
- Cross-filtering and drill-down interactions across report pages.
- Bookmark-driven filter panel for improved user experience.
- Consistent color themes, titles, labels, and visual formatting standards.

---

## Business Questions Addressed:

The dashboard is designed to answer key academic and retention-related questions, including:

1. What is the overall academic and retention performance of the institution?
2. How does attendance influence student academic performance?
3. Is there a relationship between LMS engagement and GPA?
4. Which academic programs demonstrate stronger or weaker student outcomes?
5. How are students distributed across Active, Graduated, and Dropped statuses?
6. Which programs contain the largest proportion of students identified as at risk of dropout?
7. What percentage of students are currently classified as at risk?
8. Which alert categories generate the highest number of risk alerts?
9. What is the current resolution status of student alerts?
10. What attendance and engagement patterns are associated with at-risk students?
11. How does academic performance vary across programs and courses?
12. How have enrollment levels changed across academic years?



## Business Value

The dashboard provides a centralized reporting view that can help academic teams:

- Monitor student performance and engagement.
- Explore potential academic-risk patterns.
- Identify students who may need closer review.
- Track alert volume and resolution status.
- Compare outcomes across programs and courses.
- Support more informed academic planning and intervention discussions.


## Technology Stack

| Technology          | Role                                      |
| ------------------- | ----------------------------------------- |
| Microsoft Power BI  | Dashboard development and visualization   |
| Power Query         | Data import and transformation            |
| DAX                 | Measures and KPI calculations             |
| Microsoft Excel     | Source datasets                           |
| Power BI Data Model | Table relationships and filtering         |
| GitHub              | Version control and project documentation |

## Repository Structure

```text
E-Learning-Analytics-Dashboard/
│
├── Data/
│   ├── Student_Info.xlsx
│   ├── Academic_Records.xlsx
│   ├── Academic_Year.xlsx
│   ├── Dropout_Prediction.xlsx
│   ├── Alerts.xlsx
│   └── System_Performance.xlsx
│
├── Dashboard/
│   └── E-learning Dashboard.pbix
│
├── Screenshots/
|   ├── Executive Overview.png
│   ├── Student_Performance.png
│   └── Dropout_Risk_Analytics.png
│
└── README.md
```

## Getting Started

1. **Clone the repository.**
   ```bash
   git clone https://github.com/KashishPundir/E-learning-Platform-BI-Analysis.git
   ```

2. **Open the project folder** on your computer.

3. **Install Power BI Desktop** if it is not already installed:
   [Download Microsoft Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).

4. **Open the `.pbix` file.** 

5. **Check the data-source paths** in Power Query. If the Excel files are stored in a different location, update the source paths.

6. **Refresh the data** and confirm that the tables and visuals load correctly.

7. **Explore the report** using the slicers, filters, and visual interactions.

---

## Dashboard Highlights
✅ Executive Overview for institution-wide performance monitoring

✅ Student Performance & Engagement analysis using GPA, Attendance, and LMS Engagement metrics

✅ Student Retention & Dropout Risk monitoring through predictive indicators and alert tracking

✅ Interactive filtering by Program, Academic Year, Semester, Student Status, and Dropout Prediction

✅ Program-level, Course-level, and Student-level analytical insights

✅ KPI-driven reporting to support academic decision-making

✅ Retention-focused analytics for proactive student intervention strategies

✅ End-to-end Power BI solution incorporating data modeling, DAX, Power Query, and interactive visualizations

## Author

**Kashish Pundir**
B.Tech — Computer Science & Engineering (Data Science)

**Areas of interest:** Data Analytics · Business Intelligence · Data Science · Machine Learning

---

Turning student data into meaningful academic insights.

If you find this project useful, consider giving the repository a star.
