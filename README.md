
# Retail Customer Insights

### Excel | SQL | Python | Tableau
### Exploratory Data Analysis & Retail Marketing Analytics

---

## Overview

This project presents a multi-tool exploratory data analysis (EDA) of 2,212 retail customer records to identify customer engagement patterns, evaluate marketing campaign performance, and develop strategic recommendations for improving marketing effectiveness.

The analysis was conducted using four tools in sequence, each building on the findings of the previous one. Excel established a demographic baseline, SQL quantified campaign performance, Python explored relationships between customer characteristics and engagement, and Tableau synthesized the findings into an interactive dashboard.

---

## Business Context & Objectives

**Business Question:** Which customers respond to marketing campaigns, and how can that knowledge be used to improve targeting and return on investment (ROI)?

### Objectives

- Identify customer demographics and purchasing patterns
- Evaluate marketing performance across six campaigns
- Identify customer characteristics associated with campaign responsiveness
- Segment customers by engagement level
- Develop strategic marketing recommendations
- Create an interactive dashboard to support business decision-making

---

## Dataset Overview

The original dataset contained 2,240 customer records. Following data cleaning and validation, 2,212 records remained for analysis.

The dataset includes customer demographics, income, household composition, product spending, purchase channels, enrollment dates, purchase recency, and campaign responses.

### Data Cleaning & Validation

- Removed records with missing income values
- Removed a suspected income data entry error
- Standardized inconsistent marital status categories
- Removed records with implausible birth years
- Validated the final record count and checked for missing values

### Data Availability

The dataset was provided by Fullstack Academy as part of the Data Analytics Certification Program. The original dataset is not included in this repository out of respect for data ownership and distribution rights.

---

## Tools & Analytical Workflow

| Tool | Purpose |
| --- | --- |
| Excel | Data cleaning, initial exploration, and dashboard development |
| SQL | Data validation, aggregation, customer analysis, and campaign performance measurement |
| Python | Descriptive statistics, univariate and bivariate analysis, correlation analysis, and customer segmentation |
| Tableau | Interactive dashboard development, KPI reporting, and data storytelling |

---

## Excel — Initial Data Exploration

<img width="979" height="425" alt="image" src="https://github.com/user-attachments/assets/d39b80db-6d05-4f44-b841-0b36a71a3671" />


An exploratory dashboard was developed to establish a baseline understanding of customer demographics, purchasing behavior, and campaign engagement.

### Analysis Features

- Customer age and income distributions
- Total spending by product category
- Campaign responses by education and marital status
- Customer enrollment trends

### Key Findings

- The customer base is predominantly middle-aged, with the largest concentration in the 50–55 age bracket.
- Wine is the highest-selling product category, followed by meat products.
- Raw campaign response counts are influenced by customer segment size, highlighting the need to compare acceptance rates.

---

## SQL — Campaign Performance & Customer Analysis

<img width="476" height="289" alt="image" src="https://github.com/user-attachments/assets/b6219eea-0904-4499-8655-8d68f834f86c" />

SQL was used to quantify patterns identified in Excel and investigate campaign performance and customer behavior in greater detail.

### Analysis Features

- Dataset validation
- Product spending and campaign response aggregation
- Campaign acceptance rate calculations
- Customer income and household composition
- Web engagement by age group
- Customer demographic segmentation

### Campaign Performance

| Campaign | Responses | Acceptance Rate |
| --- | ---: | ---: |
| Campaign 1 | 142 | 6.4% |
| Campaign 2 | 30 | 1.4% |
| Campaign 3 | 163 | 7.4% |
| Campaign 4 | 164 | 7.4% |
| Campaign 5 | 161 | 7.3% |
| Latest Campaign | 333 | 15.1% |

### Key Findings

- The latest campaign achieved more than double the acceptance rate of any previous campaign.
- Campaign 2 was a notable performance outlier at 1.4%.
- Customers who responded to at least one campaign had an average income of approximately $61,719, compared with $51,959 across the overall customer base.

---

## Python — Exploratory Data Analysis

<img width="675" height="415" alt="image" src="https://github.com/user-attachments/assets/43db811b-eee8-4ccc-b423-8a78bc14d85d" />

Python was used to investigate relationships between customer characteristics, purchasing behavior, and campaign engagement.

### Analysis Features

- Descriptive statistics
- Univariate and bivariate analysis
- Histograms, box plots, and bar charts
- Correlation analysis and heatmaps
- Customer engagement segmentation
- Campaign response analysis

<img width="675" height="593" alt="image" src="https://github.com/user-attachments/assets/56f623f1-9b1e-4d68-bc33-a40d881fad25" />

### Key Findings

- Higher-income customers generally demonstrated greater campaign engagement.
- Wine spending increased across engagement tiers.
- Total spending showed a stronger positive correlation with overall campaign engagement than income alone.
- Campaign engagement was concentrated within a relatively small segment of the customer base.
- Purchase recency showed a weak negative relationship with overall campaign engagement.

<img width="975" height="414" alt="image" src="https://github.com/user-attachments/assets/7410470c-090b-4111-b1f0-2d525334ba59" />

---

## Tableau — Customer Engagement and Campaign Performance Insights

<img width="979" height="555" alt="image" src="https://github.com/user-attachments/assets/088ddff2-1bf0-40fc-92cd-04ef8d358dd7" />

An interactive Tableau dashboard was developed to synthesize the findings into a centralized reporting tool, allowing stakeholders to explore customer segments, purchasing behavior, and campaign performance.

### KPI Summary Cards

| Metric | Value |
| --- | ---: |
| Total Customers | 2,212 |
| Average Income | $51,959 |
| Average Total Spending | $607.27 |
| Average Wine Spending | $305.29 |
| Latest Campaign Response Rate | 15.05% |

### Dashboard Features

- Campaign response rate by engagement level
- Income vs. wine spending
- Customer distribution by education and marital status
- Total spending by product category
- Purchases by channel

### Interactive Filters

- Marital Status
- Education
- Engagement Level
- Age Group

---

## Key Business Insights

| Finding | Business Implication |
| --- | --- |
| Higher income and spending are associated with greater engagement | Incorporate purchasing behavior and income into customer segmentation |
| Wine and meat dominate product spending | Explore product-specific promotional opportunities |
| Latest campaign achieved a 15.1% acceptance rate | Investigate successful campaign characteristics |
| Campaign 2 achieved only 1.4% acceptance | Evaluate campaign design, targeting, and timing |
| Engagement is concentrated within a small customer segment | Develop targeted engagement and re-engagement strategies |
| In-store purchases exceed web purchases | Investigate potential digital conversion opportunities |

---

## Strategic Recommendations

### 1. Segment Customers by Engagement History

Develop targeted marketing strategies based on historical campaign engagement, prioritizing previously responsive customers while exploring re-engagement opportunities for less active segments.

### 2. Incorporate Income and Spending into Customer Targeting

Use income and purchasing behavior together to identify potential high-value customer segments and develop more personalized promotional strategies.

### 3. Evaluate Campaign Performance Differences

Investigate the factors that may have contributed to Campaign 2's low acceptance rate and the latest campaign's improved performance to inform future marketing initiatives.

### 4. Investigate the Potential Web Conversion Gap

Explore the relationship between website visits and online purchasing behavior to identify opportunities to improve digital conversion and customer engagement.

---

## Skills Demonstrated

- Data cleaning and validation
- Exploratory data analysis (EDA)
- SQL querying, aggregation, CTEs, and conditional logic
- Statistical analysis and visualization using Python
- Customer segmentation
- Retail and marketing analytics
- Campaign performance measurement
- KPI development and reporting
- Interactive dashboard development
- Data storytelling
- Strategic business recommendations

---

## About This Project

Completed in April 2026 as the capstone project for the Fullstack Academy Data Analytics Certification Program.

This project demonstrates an end-to-end analytical workflow, from data cleaning and initial exploration through SQL analysis, statistical exploration, interactive dashboard development, and strategic business recommendations.

The objective was not simply to visualize data, but to translate customer behavior and marketing performance into actionable business insights.

**Author:** Tessa Smith
