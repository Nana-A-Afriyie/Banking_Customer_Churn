[Churn_Modelling.csv](https://github.com/user-attachments/files/35633175/Churn_Modelling.csv)

[Banking_customer_churn_Analysis.csv](https://github.com/user-attachments/files/35633117/Banking_customer_churn_Analysis.csv)
[banking_customer_chun_queries.sql](https://github.com/user-attachments/files/35633108/banking_customer_chun_queries.sql)
# Banking_Customer_Churn
Analyzed 10,000 banking customer records using SQL Server and Power BI to identify churn patterns and retention opportunities. Performed ETL, data cleaning, statistical analysis, customer segmentation and DAX calculations. Developed three interactive dashboards to assess customer behavior, financial exposure and recommend retention strategies.     
# Banking Customer Churn & Retention Analysis

## 1. Project Overview

This end-to-end data analytics project investigates customer churn within the banking industry to identify customer characteristics associated with attrition, evaluate customer engagement, assess financial exposure and develop actionable customer retention strategies.

The project analyzes 10,000 banking customer records across France, Germany and Spain using SQL Server and Power BI. It demonstrates data cleaning, ETL, exploratory data analysis, statistical analysis, feature engineering, DAX calculations and interactive dashboard development.

The analysis is designed to support data-driven decision-making and help banking institutions identify customer segments that may benefit from targeted retention initiatives.
<img width="1672" height="941" alt="Banking Churn Executive Dashboard" src="https://github.com/user-attachments/assets/a5cddb45-96df-4f92-9278-d31fe33a2538" />
<img width="1672" height="941" alt="Banking Customer Churn Dashboard" src="https://github.com/user-attachments/assets/68c324ba-495f-4d41-86d9-374c4c3e9688" />
<img width="1672" height="941" alt="Banking Customer Churn Risk Dashboard (1)" src="https://github.com/user-attachments/assets/71b41ae3-87b3-4981-b7ef-94665f2d98d0" />


## 2. Business Problem

Customer churn presents a significant challenge to banking institutions because customer attrition can affect long-term profitability, customer relationships and financial stability.

This project seeks to answer the following business questions:

- What percentage of customers have left the bank?
- Which geographical regions experience the highest churn rates?
- How do age, gender, credit score, salary and tenure relate to customer churn?
- Does customer engagement influence observed churn rates?
- How does banking product ownership relate to customer retention?
- What proportion of customer account balances is associated with churned customers?
- Which retained customer segments should be prioritized for retention initiatives?
- How does regional churn performance compare with the overall churn benchmark?

## 3. Project Objectives

- Evaluate overall customer churn and retention performance.
- Identify customer segments with elevated churn rates.
- Analyze customer demographics and financial characteristics.
- Assess the relationship between product ownership, membership activity and churn.
- Develop customer retention priority classifications.
- Create interactive dashboards to communicate actionable business insights.
- Recommend strategies to improve customer engagement and retention.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Preliminary data inspection |
| Microsoft SQL Server | Data cleaning, transformation and analysis |
| SQL Server Management Studio | Query execution and database management |
| Power BI Desktop | Interactive dashboard development |
| DAX | KPI calculations, benchmarking and analytical measures |
| GitHub | Project documentation and version control |

## 5. Dataset Description

The banking customer churn dataset contains 10,000 customer records and 14 original attributes, covering customer demographics, financial information, banking relationships and churn status.

| Column | Description |
|---|---|
| RowNumber | Sequential record identifier |
| CustomerId | Unique customer identifier |
| Surname | Customer surname |
| CreditScore | Customer credit score |
| Geography | Customer country |
| Gender | Customer gender |
| Age | Customer age |
| Tenure | Duration of banking relationship |
| Balance | Recorded customer account balance |
| NumOfProducts | Number of banking products owned |
| HasCrCard | Credit card ownership indicator |
| IsActiveMember | Customer membership activity indicator |
| EstimatedSalary | Estimated customer salary |
| Exited | Customer churn indicator |

### Target Variable

The Exited column represents customer churn status:

- 1 = Churned customer
- 0 = Retained customer

## 6. Project Workflow

Data Collection → Data Inspection → Data Cleaning → Data Transformation → Statistical Analysis → Exploratory Data Analysis → Power BI → DAX Calculations → Dashboard Development → Business Insights → Recommendations

## 7. Data Cleaning and ETL

The data preparation workflow focused on maintaining data accuracy, consistency, completeness and integrity before conducting business analysis.

### Data Quality Assessment

The data validation process included:

- Checking for missing and null values across all columns.
- Identifying duplicate records and duplicate customer IDs.
- Reviewing column names and data types.
- Checking categorical values for inconsistencies.
- Identifying unnecessary whitespace.
- Validating binary indicators.
- Reviewing negative and zero account balances.
- Examining unusually low estimated salaries.
- Investigating age and credit score outliers.
- Validating customer tenure and product ownership ranges.

### Data Cleaning and Transformation

SQL Server was used to prepare the dataset through:

- Data type conversion using CAST.
- Text standardization using TRIM and UPPER.
- Conditional transformations using CASE statements.
- Customer identifier validation.
- Numerical range validation.
- Creation of a separate cleaned dataset to preserve the original source records.

Zero account balances, zero tenure values and statistically unusual customer ages were treated as potentially valid observations rather than automatically classified as errors.

## 8. Feature Engineering

Additional analytical columns were designed to improve customer segmentation and support business analysis.

| Derived Column | Purpose |
|---|---|
| AgeGroup | Segment customers by age range |
| CreditScoreCategory | Classify customer credit scores |
| BalanceStatus | Distinguish zero and positive balances |
| TenureGroup | Segment customers by relationship duration |
| SalaryGroup | Classify estimated salary levels |
| CreditCardStatus | Identify credit card ownership |
| MembershipStatus | Classify active and inactive customers |
| ChurnStatus | Distinguish churned and retained customers |
| ProductCategory | Group customers by product ownership |
| Retention Priority | Identify customers for potential retention initiatives |

These derived attributes support customer profiling, segmentation, financial analysis and retention planning.

## 9. Statistical Analysis

Descriptive statistical techniques were incorporated into the analytical workflow to understand customer characteristics and investigate unusual observations.

The statistical analysis included:

- Mean and average calculations.
- Minimum and maximum values.
- Median calculations.
- Standard deviation.
- Quartile analysis.
- Interquartile range (IQR).
- Outlier detection.
- Customer distribution analysis.
- Comparative analysis of churned and retained customers.

The purpose of outlier detection was to identify unusual observations for investigation rather than remove legitimate customer records.

## 10. Exploratory Data Analysis Using SQL

SQL queries were developed to investigate customer behavior, identify churn patterns and evaluate customer retention performance.

### SQL Techniques

- SELECT and WHERE statements
- GROUP BY and ORDER BY
- Aggregate functions
- CASE statements
- Common Table Expressions (CTEs)
- Subqueries
- CROSS JOIN
- Window functions
- ROW_NUMBER
- DENSE_RANK
- NTILE
- PERCENTILE_CONT
- SQL views

### Areas of Analysis

- Overall customer churn and retention.
- Churn by geographical region.
- Churn by age and gender.
- Churn by credit score category.
- Churn by customer tenure.
- Churn by estimated salary.
- Churn by account balance.
- Churn by banking product ownership.
- Churn by credit card ownership.
- Churn by membership activity.
- Regional churn benchmarking.
- Customer retention prioritization.

- Root Cause Analysis

The analysis identified product ownership, customer age, geographical location and membership inactivity as key factors associated with elevated customer churn. Potential underlying causes include service dissatisfaction, excessive banking fees, inadequate customer engagement and competitive pressures. Further investigation using customer feedback, complaint records and transactional data is recommended to validate these hypotheses.

## 11. Power BI and DAX Calculations

Power BI was used to transform analytical findings into interactive business intelligence dashboards.

DAX measures were developed to calculate customer performance indicators, financial metrics, customer engagement and benchmark comparisons.

### Key DAX Measures

**Total Customers**

```dax
Total Customers =
DISTINCTCOUNT(
    'Banking_customer_churn_Analysis'[CustomerId]
)
```

**Churned Customers**

```dax
Churned Customers =
CALCULATE(
    [Total Customers],
    KEEPFILTERS(
        'Banking_customer_churn_Analysis'[Exited] = 1
    )
)
```

**Retained Customers**

```dax
Retained Customers =
CALCULATE(
    [Total Customers],
    KEEPFILTERS(
        'Banking_customer_churn_Analysis'[Exited] = 0
    )
)
```

**Churn Rate**

```dax
Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers]
)
```

**Retention Rate**

```dax
Retention Rate =
DIVIDE(
    [Retained Customers],
    [Total Customers]
)
```

**Overall Churn Benchmark**

```dax
Overall Churn Benchmark =
CALCULATE(
    [Churn Rate],
    REMOVEFILTERS(
        'Banking_customer_churn_Analysis'
    )
)
```

**Benchmark Variance**

```dax
Benchmark Variance =
[Churn Rate] - [Overall Churn Benchmark]
```

**Total Churned Customer Balance**

```dax
Total Churned Customer Balance =
CALCULATE(
    SUM('Banking_customer_churn_Analysis'[Balance]),
    KEEPFILTERS(
        'Banking_customer_churn_Analysis'[Exited] = 1
    )
)
```

Additional measures were developed for average customer age, average credit score, average tenure, estimated salary, credit card ownership and customer retention priority.

## 12. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Customers | 10,000 |
| Churned Customers | 2,037 |
| Retained Customers | 7,963 |
| Overall Churn Rate | 20.37% |
| Retention Rate | 79.63% |
| Average Customer Age | 38.92 |
| Average Credit Score | 650.53 |
| Average Customer Tenure | 5.01 |
| Average Estimated Salary | 100.09K |
| Credit Card Ownership Rate | 70.55% |
| Total Churned Customer Balance | 185.59M |

## 13. Dashboard Development

The Power BI report consists of three interactive dashboard pages designed to provide executive-level insights, detailed customer segmentation and retention analysis.

### Page 1 — Banking Customer Churn Overview

This dashboard provides a high-level overview of customer churn and retention performance.

**Key Metrics**

- Total customers
- Churned customers
- Churn rate
- Retention rate

**Visualizations**

- Churn rate by geography
- Churned versus retained customer distribution

**Interactive Filters**

- Geography
- Membership activity
- Age group
- Gender

![Executive Overview](images/executive-overview.png)

### Page 2 — Customer Segmentation

This dashboard evaluates customer demographic and financial characteristics to identify segments associated with elevated churn rates.

**Key Metrics**

- Average customer age
- Average credit score
- Average customer tenure
- Average estimated salary

**Visualizations**

- Churn rate by age group
- Churn rate by credit score category
- Churn rate by salary group
- Churn rate by tenure group

**Interactive Filters**

- Gender
- Geography
- Credit score category
- Age group

![Customer Segmentation]

### Page 3 — Retention & Risk Analysis

This dashboard focuses on customer engagement, product ownership, financial exposure and regional churn performance.

**Key Metrics**

- High-priority customer balance
- High-priority customer count
- Total churned customer balance
- Credit card ownership rate

**Visualizations**

- Churn rate by membership status
- Churn rate by product category
- Customer distribution by credit card ownership
- Regional churn benchmark variance
- Churn rate by account balance status

**Interactive Filters**

- Balance status
- Geography
- Product category

![Retention and Risk Analysis](images/retention-risk-analysis.png)

## 14. Key Business Insights

### Overall Customer Churn

The bank recorded an overall churn rate of 20.37%, representing 2,037 customers out of the 10,000 customers analyzed. The remaining 79.63% were retained.

### Geographical Churn

Germany recorded the highest churn rate among the three geographical regions.

| Country | Churn Rate | Benchmark Variance |
|---|---:|---:|
| Germany | 32.44% | +12.07 pp |
| Spain | 16.67% | -3.70 pp |
| France | 16.15% | -4.22 pp |

Germany's churn rate was significantly above the overall descriptive benchmark of 20.37%, indicating a need for further investigation into regional customer experiences and retention challenges.

### Customer Age

Customers aged 50–59 recorded the highest observed churn rate among the age groups analyzed, while customers aged 18–29 recorded the lowest.

This suggests that customer needs and banking experiences may differ across age segments.

### Customer Membership Activity

Inactive customers recorded a churn rate of 26.85%, compared with 14.27% among active customers.

Inactive customers experienced approximately 1.88 times the churn rate of active customers, highlighting customer engagement as an important area for retention analysis.

### Banking Product Ownership

Customers with three or more banking products demonstrated substantially higher churn rates than customers with two products.

Customers with two products recorded the lowest observed churn rate, suggesting that product suitability and customer satisfaction should be investigated.

### Credit Score and Salary

Churn rates across credit score and estimated salary categories showed comparatively smaller differences than those observed across age, geography and product ownership.

This suggests that credit score and estimated salary alone may provide limited insight into customer churn.

### Account Balance

Customers with positive account balances recorded a higher observed churn rate than customers with zero balances.

The total recorded account balance associated with churned customers was approximately 185.59 million, highlighting the financial relevance of customer retention.

### Credit Card Ownership

Approximately 70.55% of customers owned a credit card, while 29.45% did not.

Credit card ownership provides additional insight into customer product adoption and banking relationships.

## 15. Business Recommendations

### 1. Prioritize Customer Retention in Germany

Investigate regional service quality, customer satisfaction, product suitability and competitive pressures contributing to Germany's elevated churn rate.

### 2. Improve Customer Engagement

Develop targeted re-engagement campaigns for inactive customers through personalized communication, customer support and relevant banking services.

### 3. Develop Age-Specific Retention Strategies

Investigate the banking needs of customers aged 50–59 and develop services that address identified customer concerns.

### 4. Review Banking Product Portfolios

Evaluate the suitability, pricing and complexity of banking products offered to customers with multiple products.

### 5. Protect High-Value Customer Relationships

Develop proactive relationship management initiatives for retained customers with substantial account balances and other observed churn-related characteristics.

### 6. Implement Customer Retention Monitoring

Establish a recurring customer churn monitoring framework using Power BI dashboards, performance benchmarks and customer engagement indicators.

### 7. Improve Customer Feedback Collection

Collect customer satisfaction scores, complaints, service feedback and account closure reasons to better understand the underlying causes of churn.

## 16. Project Limitations

- The dataset does not contain transaction dates or customer exit dates, limiting time-series analysis and forecasting.
- Customer satisfaction, complaint history and reasons for account closure are not available.
- Observed relationships represent associations rather than proven causal relationships.
- Retention priority classifications are rule-based indicators, not validated predictive models.
- The overall churn benchmark represents the dataset average rather than an industry standard.
- Account balances associated with churned customers should not be interpreted as lost revenue.
- The dataset does not specify a currency.
- Customer segments with small sample sizes require careful interpretation.

## 17. Skills Demonstrated

- Data Cleaning and Validation
- ETL Processes
- SQL Programming
- Database Management
- Exploratory Data Analysis
- Statistical Analysis
- Feature Engineering
- Financial Data Analysis
- Customer Segmentation
- Customer Churn Analysis
- Business Intelligence
- DAX Programming
- KPI Development
- Performance Benchmarking
- Interactive Dashboard Development
- Data Visualization
- Business Recommendations
- Data Storytelling

## 18. Conclusion

This project demonstrates an end-to-end approach to banking customer churn analysis, transforming customer-level data into actionable business intelligence through SQL and Power BI.

The findings highlight geographical location, customer age, membership activity and product ownership as important characteristics associated with customer churn.

By combining data preparation, statistical analysis, customer segmentation, financial analysis and interactive dashboards, this project demonstrates how data analytics can support customer retention strategies and informed business decision-making.

Data Source
   |
Kaggle, Banking Churn modeling

**Data Analyst | SQL | Excel | Power BI | DAX | ETL | Statistical Analysis**

Portfolio: https://datascienceportfol.io/afriyiemends23









