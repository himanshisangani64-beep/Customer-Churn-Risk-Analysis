# 📊 Customer Churn Risk Analysis
### Turning Losses into Loyalty: Analyzing Churn Risk in Subscription-Based Services

**SQL | Microsoft Excel | Power BI | Data Analytics | Business Intelligence | Data Visualization**

---


# 📋 Table of Contents

| No. | Section |
|---|---|
| 01 | [📌 Project Overview](#-1-project-overview) |
| 02 | [🎯 Problem Statement](#-2-problem-statement) |
| 03 | [✨ Key Features](#-3-key-features) |
| 04 | [🔄 Project Workflow](#-4-project-workflow) |
| 05 | [📊 SQL Data Analysis](#-5-sql-data-analysis) |
| 06 | [📗 Excel Data Analysis](#-6-excel-data-analysis) |
| 07 | [📊 Customer Churn Overview Dashboard](#-7-customer-churn-overview-dashboard) |
| 08 | [👥 Customer Churn Information Dashboard](#-8-customer-churn-information-dashboard) |
| 09 | [📈 Key Performance Indicators (KPIs)](#-9-key-performance-indicators-kpis) |
| 10 | [🔍 Business Insights](#-10-business-insights) |
| 11 | [❓ Business Questions](#-11-business-questions) |
| 12 | [📊 Interactive Dashboard Features](#-12-interactive-dashboard-features) |
| 13 | [📊 Tech Stack](#-13-tech-stack) |
| 14 | [🏆 Project Advantages](#-14-project-advantages) |
| 15 | [🚀 Future Scope](#-15-future-scope) |
| 16 | [🙏 Acknowledgements](#-16-acknowledgements) |
| 17 | [👤 Author](#-17-author) |
---

# 📌 1. Project Overview

The Customer Churn Risk Analysis is an end-to-end Data Analytics project developed using SQL, Microsoft Excel, and Power BI.

The main objective of this project is to analyze customer subscription behavior, identify churn patterns, understand customer engagement, and discover factors that may influence customer retention.

This project focuses on three major components:

**Part A — SQL Data Analysis**

Used SQL queries to extract, filter, aggregate, and analyze customer subscription data. Performed customer segmentation, churn analysis, feedback analysis, and login activity analysis.

**Part B — Excel Data Analysis**

Used Microsoft Excel for data cleaning, customer segmentation, age grouping, formulas, and data analysis.

**Part C — Power BI Interactive Dashboards**

Developed two interactive dashboard pages to visualize customer churn patterns, subscription performance, customer behavior, and important business insights.

The project helps transform raw customer data into meaningful insights to support customer retention and business decision-making.

# 🎯 2. Problem Statement

Subscription-based businesses often face customer churn, which directly affects recurring revenue and business growth.

When customers discontinue their subscriptions, businesses may lose revenue and customer relationships.

Analyzing customer behavior manually makes it difficult to identify churn patterns, inactive customers, customer dissatisfaction, and high-risk customer segments.

**Objective:** To analyze customer subscription data and develop interactive dashboards that help businesses understand customer churn and improve customer retention.

### Key Business Questions

1. Are younger customers more likely to churn?
2. Is monthly subscription less sticky than yearly?
3. Is low session attendance a churn predictor?
4. Are low-feedback customers more likely to leave?
5. Which subscription type has the highest churn rate?
6. Which age group has the highest customer count?
7. How many customers have not logged in during the last 60 days?
8. How does customer churn change month by month?
9. Is there a relationship between customer feedback and churn?
10. Which customer segments require more attention?

# ✨ 3. Key Features

| Feature | Description |
|---|---|
| Customer Analysis | Analyzes customer subscription information |
| Churn Analysis | Identifies active and churned customers |
| Subscription Analysis | Compares Basic, Standard, and Premium subscriptions |
| Age Grouping | Segments customers into different age groups |
| Feedback Analysis | Analyzes customer feedback scores |
| Login Activity | Identifies inactive customers |
| Session Analysis | Examines customer engagement |
| Monthly Trend | Tracks monthly customer activity and churn |
| KPI Cards | Displays important business metrics |
| Interactive Slicers | Filters dashboard information dynamically |
| Business Insights | Highlights important customer behavior patterns |

# 🔄 4. Project Workflow

```text
        Customer Dataset
               |
               v
        Data Understanding
               |
               v
        Data Cleaning
               |
               v
       -------------------
       |        |        |
       v        v        v
      SQL     Excel   Power BI
       |        |        |
       v        v        v
    Customer  Customer  Dashboard
    Analysis  Analysis  Development
       |        |        |
       -------------------
               |
               v
        Business Insights
               |
               v
       Customer Retention
        Recommendations
```

# 📊 5. SQL Data Analysis

SQL was used to extract, filter, summarize, and analyze customer subscription data.

### SQL Concepts Used

- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- Aggregate Functions: COUNT(), SUM(), AVG()
- Conditional Aggregation
- CASE Statements
- Date Functions: DATEDIFF(), DATE_SUB(), CURDATE()
- Window Functions
- Ranking Functions
- LIMIT and Sorting

### SQL Analysis Performed

| No. | Analysis | Purpose |
|---|---|---|
| 1 | Active vs. Churned Customers | Compare active and churned customers |
| 2 | Average Feedback Analysis | Analyze feedback by subscription type and gender |
| 3 | Low Session Customers | Identify customers with fewer than 5 sessions and feedback below 5 |
| 4 | Last 60 Days Inactive | Identify customers who have not logged in for 60 days |
| 5 | Churn by Subscription Type | Compare churned customer counts |
| 6 | Longest Subscription | Identify the top 10 longest-standing subscriptions |
| 7 | Age Group Analysis | Analyze customers across different age groups |

### SQL Key Findings

| Subscription Type | Active Customers | Churned Customers |
|---|---:|---:|
| Basic | 294 | 147 |
| Standard | 264 | 102 |
| Premium | 166 | 27 |
| **Total** | **724** | **276** |

**Total Customers: 1,000**

**Overall Churn Rate: 27.6%**

# 📗 6. Excel Data Analysis

Microsoft Excel was used for customer data preparation, segmentation, and analysis.

![Customer Churn Overview Dashboard](Dashboard%20Image/Excel%20Image/Customer%20Churn%20Risk.png)

### Excel Operations

- Data Cleaning and Formatting
- Sorting and Filtering
- Age Group Creation
- IF() and AND() Functions
- Conditional Formulas
- Customer Segmentation
- Data Analysis and Summary

### Age Group Segmentation

Created an Age Group calculated column using nested IF() and AND() functions.

Age categories:

- 18–25
- 26–35
- 36–45
- 46–55
- 56–65

### Excel Formula

```excel
=IF(AND([@Age]>=18,[@Age]<=25),"18-25",
IF(AND([@Age]>=26,[@Age]<=35),"26-35",
IF(AND([@Age]>=36,[@Age]<=45),"36-45",
IF(AND([@Age]>=46,[@Age]<=55),"46-55",
IF(AND([@Age]>=56,[@Age]<=65),"56-65","Other")))))
```

This formula categorizes customers into different age groups for demographic analysis.

# 📊 7. Customer Churn Overview Dashboard

### 1. Overview

![Customer Churn Overview Dashboard](Dashboard%20Image/PowerBI%20Image/Overview.png)

The Customer Churn Overview Dashboard provides a comprehensive analysis of customer retention, subscription performance, customer engagement, and churn trends.

It helps understand active versus churned customers, subscription-wise churn, monthly trends, and customer feedback patterns.

### 2. Dashboard Components

| Visualization | Business Purpose |
|---|---|
| Total Customers | Displays total customer count |
| Average Feedback Score | Shows average customer feedback |
| Churn Rate | Displays overall customer churn percentage |
| Active vs. Churned | Compares active and churned customers |
| Churn by Subscription Type | Compares churn across subscription plans |
| Monthly Churn Trend | Analyzes monthly customer churn patterns |
| Feedback by Churn | Compares feedback between active and churned customers |
| Gender Filter | Filters customer data by gender |
| Month Filter | Filters analysis by month |
| Subscription Date | Filters customers by subscription date |

### 3. Key Highlights

- Monitors overall customer churn.
- Compares active and churned customers.
- Identifies subscription types with higher churn.
- Analyzes monthly customer churn trends.
- Compares feedback scores between active and churned customers.
- Provides interactive customer filtering.

### 4. Outcome

The Overview Dashboard helps businesses monitor customer retention, understand subscription performance, and identify customer segments that may require retention strategies.

# 👥 8. Customer Churn Information Dashboard

### 1. Overview

![Customer Churn Overview Dashboard](Dashboard%20Image/PowerBI%20Image/Customer%20Churn%20Info.png)

The Customer Churn Information Dashboard focuses on individual customer records, customer inactivity, age-group analysis, and customer feedback.

It helps identify inactive customers and understand customer-level churn information.

### 2. Dashboard Components

| Visualization | Business Purpose |
|---|---|
| Customer Details | Displays individual customer information |
| Last 60 Days Inactive | Identifies customers who have not logged in recently |
| Churn by Age Group | Analyzes customer distribution across age groups |
| Subscription Type | Displays customer subscription categories |
| Feedback Score | Shows customer feedback information |
| Gender Analysis | Supports gender-based customer filtering |
| Month Analysis | Helps filter customer information by month |

### 3. Key Highlights

- Identifies customers inactive for the last 60 days.
- Analyzes customer distribution across age groups.
- Displays customer subscription information.
- Highlights customer feedback scores.
- Provides interactive filtering for customer-level analysis.

### 4. Outcome

The Customer Information Dashboard helps businesses investigate individual customer behavior and identify customers who may need additional attention.

# 📈 9. Key Performance Indicators (KPIs)

The following values are based on the latest supplied Power BI dashboard screenshot and SQL results.

### Overall Dashboard KPIs

| KPI | Value |
|---|---:|
| Total Customers | 1,000 |
| Average Feedback Score | 3.44 |
| Churned Customers | 276 |
| Active Customers | 724 |
| Churn Rate | 27.6% |

### Subscription-wise Churn Analysis

| Subscription Type | Churned Customers | Churn Rate |
|---|---:|---:|
| Basic | 147 | 33.33% |
| Standard | 102 | 27.87% |
| Premium | 27 | 13.99% |

### Age Group Analysis

The supplied SQL age-group output currently counts active customers:

| Age Group | Active Customers |
|---|---:|
| 18–25 | 179 |
| 26–35 | 298 |
| 36–45 | 207 |
| 46–55 | 36 |
| 56–65 | 4 |

**Note:** These age-group values are active customer counts, not churn counts.

# 🔍 10. Business Insights

Based on the supplied SQL results and Power BI dashboards:

### 1. Customer Retention Analysis

- Total customers analyzed: 1,000.
- Active customers: 724.
- Churned customers: 276.
- Overall churn rate: 27.6%.

### 2. Subscription Analysis

- Basic subscription has the highest churn rate at 33.33%.
- Standard subscription has a churn rate of 27.87%.
- Premium subscription has the lowest churn rate at 13.99%.
- Basic subscription customers require more attention.

### 3. Customer Age Analysis

- The 26–35 age group has the highest active customer count, with 298 customers.
- The 36–45 age group has 207 active customers.
- Further analysis is required to identify which age group has the highest churn rate.

### 4. Customer Feedback Analysis

- Average feedback score displayed in the latest dashboard is 3.44.
- SQL analysis compares feedback across subscription types and genders.
- Comparing feedback between active and churned customers can help identify satisfaction-related patterns.

### 5. Customer Engagement Analysis

- Customers with fewer than 5 sessions and feedback below 5 were identified.
- Customers inactive for more than 60 days were also identified.
- These customers are useful segments for further retention analysis.

### 6. Overall Business Insights

- Basic subscription customers show comparatively higher churn.
- Premium subscription customers show better retention.
- Customer inactivity is an important area to monitor.
- Customer feedback and engagement should be evaluated to understand potential churn risks.

# ❓ 11. Business Questions

### Q1. Are younger customers more likely to churn?

The 26–35 age group has the highest active customer count in the supplied SQL output. However, age-wise churn rates must be calculated before confirming whether younger customers are more likely to churn.

### Q2. Is monthly subscription less sticky than yearly?

The analyzed SQL dataset contains Basic, Standard, and Premium subscription types. It does not establish monthly versus yearly billing frequency. Additional billing-frequency data is required.

### Q3. Is low session attendance a churn predictor?

Customers with fewer than 5 sessions were identified. Comparing churn rates across different session groups will help determine whether low session attendance is associated with churn.

### Q4. Are low-feedback customers more likely to leave?

Customer feedback analysis can help identify satisfaction patterns. Comparing average feedback scores and churn rates between active and churned customers is necessary to validate this relationship.

# 📊 12. Interactive Dashboard Features

| Feature | Functionality |
|---|---|
| Month Slicer | Filters customer information by month |
| Gender Slicer | Filters customers by gender |
| Subscription Type | Filters Basic, Standard, and Premium plans |
| Subscription Date | Filters customers by subscription date |
| Age Group | Filters customers by age category |
| Cross Filtering | Updates related visuals dynamically |
| KPI Cards | Displays important customer metrics |
| Dashboard Navigation | Switches between dashboard pages |
| Customer Details | Displays individual customer records |

# 📊 13. Tech Stack

| Tool / Technology | Purpose |
|---|---|
| MySQL | Customer data querying and analysis |
| Microsoft Excel | Data cleaning, formulas, and segmentation |
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and KPI calculations |
| Data Modeling | Organizing data for analysis |
| Data Visualization | Presenting business insights |

# 🏆 14. Project Advantages

| Advantage | Description |
|---|---|
| Customer Retention | Helps identify customer retention challenges |
| Churn Analysis | Analyzes customer churn patterns |
| Customer Segmentation | Groups customers by age, gender, and subscription |
| Engagement Analysis | Identifies inactive and low-session customers |
| Feedback Analysis | Helps understand customer satisfaction |
| Interactive Reporting | Enables dynamic data exploration |
| Business Intelligence | Converts raw data into useful insights |
| Data-Driven Decisions | Supports customer retention strategies |

# 🚀 15. Future Scope

- Develop a Customer Churn Prediction Machine Learning model.
- Apply Logistic Regression and Random Forest.
- Predict customer churn probability.
- Identify high-risk customers before they leave.
- Perform model evaluation using Precision, Recall, F1-score, and ROC-AUC.
- Develop customer retention strategies based on predictive insights.

# 🙏 16. Acknowledgements

I would like to express my gratitude to everyone and every resource that supported my learning and project development.

- **Teachers and Mentors:** For their guidance and support.
- **My Learning Journey:** For helping me develop SQL, Excel, and Power BI skills.
- **Microsoft Excel:** For data preparation and analysis.
- **MySQL:** For querying and analyzing customer data.
- **Microsoft Power BI:** For interactive dashboard development and visualization.
- **Dataset:** For providing the customer information used in this project.

# 👤 17. Author

**Himanshi Sangani**

🎓 Education: Bachelor of Computer Applications (BCA) Graduate

💻 Career Focus: Aspiring Machine Learning Engineer

🛠️ Skills: Python, SQL, Microsoft Excel, Power BI, Data Analysis, Data Cleaning, Data Visualization, and Machine Learning.

⭐ Thank You for Visiting!

**Learning • Analyzing • Visualizing • Growing**
