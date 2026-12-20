# IKEA Gifting – Customer Analytics & RFM Segmentation

**End-to-End Data Analytics Project | SQL • Python • Power BI**

## Project Overview

This project focuses on understanding customer purchasing behaviour, identifying high-value customers, and evaluating customer retention for a fictional UK-based e-commerce business specializing in gifts and home décor.

The project follows an end-to-end data analytics workflow, starting with business requirement analysis, followed by data cleaning in SQL, customer segmentation using Python, and interactive dashboard development in Power BI.

The primary objective is to transform raw transactional data into actionable insights that support customer retention, targeted marketing, and revenue growth.

## Business Problem

The business lacks a structured approach to understanding customer behaviour and identifying its most valuable customers.

Without customer segmentation, the marketing and retention teams struggle to identify customers who are becoming inactive, prioritize valuable customers, and allocate marketing resources effectively.

## Proposed Solution

Implemented an RFM-based customer segmentation framework to classify customers according to their purchasing behaviour.

A 90-day inactivity threshold was applied to identify churned customers. An interactive Power BI dashboard was developed to monitor customer performance, revenue contribution, customer value, and retention across different segments and geographical markets.

## Business Questions

- Which customer segments contribute the most revenue?
- How many customers are at risk of leaving the business?
- Which customer segments have the highest average customer value?
- How do revenue and customer activity vary across months, quarters, and years?
- Which countries generate the highest customer value?
- How can the business improve customer retention through targeted strategies?

## Key Findings

| Business Metric | Result |
|---|---:|
| Total Customers | 5,881 |
| Total Revenue | £17.4M |
| Customer Churn Rate | 50.9% |
| Average Customer Value | £2,954 |
| Customer Segments | 6 |

- **Revenue Concentration:** Champions account for approximately 22% of total customers but contribute nearly 68% of overall revenue.
- **High Churn Rate:** Approximately half of the customer base is classified as churned, highlighting a significant retention challenge.
- **Customer Value:** Champions have the highest average customer value of £9,165, compared to £429 for Lost customers.
- **Retention Opportunity:** The At Risk segment contains 825 customers who contributed approximately £1.6M in revenue.
- **Lost Customers:** With 1,527 customers, the Lost segment represents the largest customer group.
- **Seasonal Performance:** Q4 recorded the highest combined quarterly revenue of approximately £6.2M, with November showing the strongest monthly performance.
- **Geographical Performance:** The United Kingdom leads in customer count and revenue, while EIRE records the highest average customer value.

## Business Recommendations

| Customer Segment | Recommended Strategy |
|---|---|
| Champions | Exclusive rewards and premium loyalty programs |
| Loyal | Personalized offers and repeat purchase incentives |
| At Risk | Targeted reactivation campaigns and personalized discounts |
| New | Welcome offers and second-purchase incentives |
| Needs Attention | Product recommendations and engagement campaigns |
| Lost | Cost-effective win-back campaigns |

## Data Source

**Dataset:** Online Retail II – UCI Machine Learning Repository

- **Transaction Period:** December 2009 – December 2011
- **Raw Records:** 1,067,371
- **Business Type:** UK-based online retailer
- **Data Format:** Excel
- **License:** Creative Commons Attribution 4.0

The dataset contains invoice numbers, product information, quantities, unit prices, transaction dates, customer identifiers, and countries.

**Dataset Link:** [Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

## Tools & Tech Stack

| Tool | Purpose |
|---|---|
| SQL Server | Data cleaning, transformation and validation |
| SSMS | SQL query development and database management |
| Python | Customer behaviour analysis and segmentation |
| Pandas | Data manipulation, RFM scoring and churn classification |
| Jupyter Notebook | Python-based analytical development |
| Power BI | Interactive dashboard and data visualization |
| DAX | Business KPIs and analytical measures |
| Excel | Dataset storage and data exchange |

## Core Concepts Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis (EDA)
- SQL Window Functions
- Duplicate and Missing Value Handling
- RFM Analysis (Recency, Frequency, Monetary)
- Customer Segmentation
- Customer Churn Analysis
- Revenue and Retention Analysis
- Geographical Performance Analysis
- DAX Measures and KPI Development
- Power BI Bookmarks, Slicers and Page Navigation
- Business Intelligence and Data Storytelling

## Project Workflow

### 1. Business Requirement Analysis

Reviewed the Business Requirements Document to understand business objectives, analytical requirements, customer segment definitions, and expected outcomes.

### 2. Data Cleaning Using SQL

- Combined historical transaction datasets.
- Standardized inconsistent date formats.
- Corrected column data types.
- Identified and handled duplicate records.
- Addressed missing customer identifiers and invalid records.
- Prepared a structured dataset for further analysis.

### 3. Customer Analysis Using Python

- Imported the cleaned transactional dataset using Pandas.
- Calculated Recency, Frequency, and Monetary values for each customer.
- Assigned RFM scores on a scale of 1 to 5.
- Classified customers into six meaningful segments.
- Applied a 90-day inactivity threshold for churn identification.

### 4. Data Preparation for Power BI

Combined customer segmentation results with transaction-level data to prepare an analysis-ready dataset for reporting.

### 5. Dashboard Development

Developed a three-page interactive Power BI report with DAX measures, bookmark-based views, dynamic filtering, KPI cards, and navigation buttons.

## Dashboard Structure

### Page 1 – Home

A landing page providing easy navigation throughout the report.

- Business Overview navigation
- RFM Analysis navigation
- Key metrics glossary
- Definitions of Recency, Frequency, Monetary, Churn Rate and Customer Value

### Page 2 – Business Overview

Provides an executive-level summary of business performance and customer activity.

**Key Performance Indicators:**

- Total Customers
- Total Revenue
- Customer Churn Rate
- Average Customer Value

**Bookmark 1 – Revenue Analysis**

- Total Revenue by Segment
- Revenue Retention by Segment
- Monthly Revenue Performance
- Quarterly Revenue Performance
- Yearly Revenue Performance

**Bookmark 2 – Customer Analysis**

- Total Customers by Segment
- Customer Retention Breakdown
- Monthly Customer Activity
- Quarterly Customer Activity
- Yearly Customer Activity

### Page 3 – RFM Analysis

Provides detailed insights into customer segmentation, customer value, geographical performance, and churn.

**Bookmark 1 – Segment Analysis**

- Segment Performance Summary
- Customer Count and Revenue by Segment
- Average Recency, Frequency and Monetary Scores
- Average Customer Value by Segment
- Churn Percentage by Month, Quarter and Year

**Bookmark 2 – Country Analysis**

- Country Performance Summary
- Customer Count and Revenue by Country
- Average RFM Scores by Country
- Top 5 Countries by Average Customer Value
- Churn Percentage across Time Periods

### Interactive Features

- Month, Quarter and Year Filters
- Customer Segment Filter
- Country Filter
- Churn Status Filter
- Bookmark-based View Switching
- Clear All Slicers Button
- Page Navigation

