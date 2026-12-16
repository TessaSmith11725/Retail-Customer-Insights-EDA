
# Retail Customer Insights

### Excel · SQL · Python · Tableau | Exploratory Data Analysis · Retail Marketing Analytics

---

## Overview

This project presents a comprehensive exploratory data analysis (EDA) of 2,212 retail customer records to identify customer engagement patterns, evaluate marketing campaign performance, and develop data-driven recommendations for improving campaign targeting and return on investment (ROI).

The analysis was conducted using four analytical tools in sequence, with each building on the findings of the previous one. Excel established a demographic baseline, SQL quantified campaign performance, Python explored relationships between customer characteristics and engagement, and Tableau synthesized the findings into an interactive dashboard.

---

## Business Context

Understanding which customers respond to marketing campaigns — and what characteristics those customers share — is critical to developing effective marketing strategies.

Rather than treating the entire customer base as a single audience, businesses can use customer segmentation, purchasing behavior, and historical campaign engagement to develop more targeted marketing initiatives.

This project was designed to answer the central business question:

**Which customers respond to marketing campaigns, and how can that knowledge be used to improve targeting and return on investment?**

### Business Objectives

- Identify key customer demographics and purchasing patterns
- Evaluate marketing campaign performance across six campaigns
- Identify customer characteristics associated with campaign responsiveness
- Segment customers by engagement level
- Identify opportunities to improve marketing effectiveness
- Develop an interactive dashboard to support business decision-making

---

## Dataset Overview

The original retail marketing dataset contained 2,240 customer records. Following data cleaning and validation, 2,212 records remained for analysis.

The dataset includes:

- Customer demographics
- Income and household composition
- Product purchasing behavior
- Purchase channels
- Customer enrollment dates
- Purchase recency
- Marketing campaign responses

### Data Availability

The dataset used in this project was provided by Fullstack Academy as part of the Data Analytics Certification Program. The original dataset is not included in this repository out of respect for data ownership and distribution rights.

The analytical methodology, visualizations, and findings are documented to demonstrate the workflow and skills applied throughout the project.

### Data Cleaning & Validation

- Removed one suspected income data entry error of $666,666
- Removed 24 records with missing income values using listwise deletion
- Standardized seven inconsistent marital status entries
- Removed three records with implausible birth years
- Validated the final record count using SQL
- Confirmed data types and the absence of missing values using Python

---

## Analytical Workflow

| Tool | Analytical Focus |
| --- | --- |
| Excel | Initial data exploration, customer demographics, purchasing behavior, and campaign response |
| SQL | Dataset validation, campaign acceptance rates, spending patterns, and customer segmentation |
| Python | Descriptive statistics, univariate and bivariate analysis, correlation analysis, and engagement patterns |
| Tableau | Interactive dashboard development, KPI reporting, and data storytelling |

Each stage builds on the previous findings, moving from descriptive analysis toward actionable business insights.

---

## Excel — Initial Data Exploration

An exploratory Excel dashboard was developed to establish a baseline understanding of the customer base.

The analysis focused on three foundational questions: Who is the customer? What do they purchase? How do they interact with marketing campaigns?

### Analysis Features

- Customer age and income distributions
- Total sales by product category
- Campaign responses by education and marital status
- Customer enrollment trends

### Key Findings

- The customer base is predominantly middle-aged, with the largest concentration in the 50–55 age bracket.
- Wine is the highest-selling product category, followed by meat products.
- Customer enrollment peaked in 2013.
- Raw campaign response counts are influenced by customer segment size, highlighting the need to compare acceptance rates rather than response volume alone.

---

## SQL — Campaign Performance & Customer Analysis

SQL was used to quantify the patterns identified during the initial Excel exploration and investigate customer behavior in greater detail.

### Analysis Features

- Dataset record count validation
- Total spending by product category
- Campaign response counts and acceptance rates
- Average income of campaign participants
- Household composition
- Web engagement by age group
- Customer distribution by education and marital status

### Campaign Performance

| Campaign | Responses | Acceptance Rate |
| --- | ---: | ---: |
| Campaign 1 | 142 | 6.4% |
| Campaign 2 | 30 | 1.4% |
| Campaign 3 | 163 | 7.4% |
| Campaign 4 | 164 | 7.4% |
| Campaign 5 | 161 | 7.3% |
| Latest Campaign | 333 | 15.1% |

Campaign 2 represents a significant performance anomaly, while the most recent campaign achieved more than double the acceptance rate of any previous campaign.

Customers who responded to at least one campaign had an average income of approximately $61,719, compared with approximately $51,959 across the overall customer base. This identified income as a potentially valuable segmentation variable for future marketing initiatives.

---

## Python — Exploratory Data Analysis

Python was used to conduct a deeper statistical exploration of customer characteristics and their relationships with marketing campaign engagement.

### Descriptive Statistics & Univariate Analysis

Examined the distributions of individual customer characteristics, including:

- Income
- Age
- Purchase recency
- Wine spending
- Education
- Campaign engagement

### Bivariate & Correlation Analysis

Explored relationships between customer characteristics and campaign responsiveness, including:

- Income vs. engagement level
- Wine spending vs. engagement level
- Recency vs. engagement level
- Customer demographics vs. latest campaign response
- Correlations between numerical variables and campaign engagement

### Customer Engagement Segmentation

Customers were grouped into engagement tiers based on their campaign response history.

| Engagement Level | Campaign Responses |
| --- | --- |
| None | 0 |
| Low | 1–2 |
| Medium | 3–4 |
| High | 5–6 |

### Key Findings

- Higher-income customers generally demonstrated higher campaign engagement.
- Wine spending increased across engagement tiers.
- Total spending showed a stronger positive correlation with overall campaign engagement than income alone.
- Purchase recency showed a weak negative relationship with overall campaign engagement.
- Campaign engagement was concentrated within a relatively small segment of the customer base.

These findings suggest that purchasing behavior and campaign engagement history may provide valuable signals for developing more targeted marketing strategies.

---

## Tableau — Customer Engagement & Campaign Performance Dashboard

The Tableau dashboard was designed to synthesize the analytical findings into an interactive reporting tool that allows stakeholders to explore customer segments, purchasing behavior, and campaign performance without reviewing individual queries or statistical outputs.

### KPI Summary Cards

Top-level metrics visible at a glance:

| Metric | Value |
| --- | ---: |
| Total Customers | 2,212 |
| Average Income | $51,959 |
| Average Total Spending | $607.27 |
| Average Wine Spending | $305.29 |
| Latest Campaign Response Rate | 15.05% |

### Interactive Filters

The dashboard allows users to explore customer segments by:

- Marital Status
- Education
- Engagement Level
- Age Group

These filters allow stakeholders to evaluate how customer characteristics, spending patterns, and campaign response rates vary across different segments.

---

### Campaign Response Rate by Engagement Level

A horizontal bar chart compares the latest campaign response rate across customer engagement tiers.

This visualization highlights differences in campaign responsiveness between customer segments and provides a starting point for evaluating engagement-based targeting strategies.

---

### Income vs. Wine Spending

A scatter plot with a trend line illustrates the positive relationship between customer income and wine spending.

The largest concentration of customers falls within the $30,000–$80,000 income range. Higher-income customers demonstrate greater variation in spending, suggesting that income alone may not be sufficient for effective targeting.

---

### Customer Distribution by Education and Marital Status

A bubble chart displays the distribution of customers across education and marital status categories.

Bubble size represents the number of customers within each segment, making it easy to identify the largest customer groups and explore their characteristics using dashboard filters.

---

### Total Spending by Product Category

A bar chart compares total customer spending across six product categories.

Wine and meat products account for the largest shares of spending, highlighting opportunities for product-specific marketing campaigns.

---

### Purchases by Channel

A bar chart compares purchasing activity across three channels:

- In-store
- Web
- Catalog

In-store purchases dominate, followed by web and catalog purchases. When considered alongside web visit frequency, this finding identifies a potential digital conversion gap worth investigating.

---

## Key Business Insights

| Finding | Business Implication |
| --- | --- |
| Latest campaign achieved a 15.1% acceptance rate | Investigate successful campaign characteristics for future initiatives |
| Campaign 2 achieved only 1.4% acceptance | Review campaign design, timing, and targeting |
| Higher spending is associated with greater engagement | Incorporate purchasing behavior into customer segmentation |
| Wine dominates product spending | Explore product-specific promotional opportunities |
| Engagement is concentrated within a small customer segment | Evaluate engagement-based targeting strategies |
| In-store purchases exceed web purchases | Investigate potential digital conversion opportunities |

---

## Strategic Recommendations

### 1. Segment Customers by Engagement History

Develop targeted marketing strategies based on historical campaign engagement. Prioritize previously responsive customers for relevant offers while developing separate re-engagement strategies for less active segments.

### 2. Incorporate Income and Spending into Customer Targeting

Use income and purchasing behavior together to identify potential high-value customer segments.

The mid-income customer segment represents the largest addressable market, while higher-income customers may benefit from more personalized offers.

### 3. Investigate Campaign Performance Differences

Evaluate the factors that may have contributed to Campaign 2's low acceptance rate and the latest campaign's improved performance.

Understanding differences in messaging, timing, offers, and targeting could inform future campaign design.

### 4. Investigate the Web Conversion Gap

Explore why web engagement does not translate into purchasing activity at the same volume as in-store transactions.

Additional analysis of the digital customer journey could identify opportunities to improve conversion and customer engagement.

---

## Technical Details

- **Excel:** Data cleaning, exploratory analysis, and dashboard development
- **SQL:** Data validation, aggregation, conditional logic, common table expressions (CTEs), and campaign performance analysis
- **Python:** Descriptive statistics, univariate analysis, bivariate analysis, correlation matrices, and statistical visualizations
- **Tableau:** Interactive dashboards, KPI cards, calculated metrics, filters, scatter plots, and data storytelling

---

## Skills Demonstrated

- Data cleaning and validation
- Exploratory data analysis (EDA)
- SQL querying and aggregation
- Statistical analysis and visualization using Python
- Customer segmentation
- Retail and marketing analytics
- Customer behavior analysis
- Campaign performance measurement
- KPI development and reporting
- Interactive dashboard development
- Data storytelling
- Translating analytical findings into strategic business recommendations

---

## Analytical Limitations

This project is exploratory and identifies associations rather than establishing causation.

Additional information about campaign costs, marketing channels, offer details, and campaign timing would be needed to determine the causes of campaign performance differences and quantify potential ROI improvements.

Further analysis using exclusively historical campaign responses would also help evaluate the predictive value of prior customer engagement.

---

## About This Project

This project was completed as the capstone for the Fullstack Academy Data Analytics Certification Program.

It demonstrates an end-to-end analytical workflow, from data cleaning and initial exploration through SQL analysis, statistical exploration, interactive dashboard development, and strategic business recommendations.

The objective was not simply to visualize data, but to translate customer behavior and marketing performance into meaningful insights that could support business decision-making.

**Author:** Tessa Smith
