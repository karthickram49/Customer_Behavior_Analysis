🛍️ Retail Customer Shopping Behavior Analysis


End-to-End Data Analytics Project | Python • SQL Server • Power BI


📌 Project Overview


This project focuses on analyzing retail customer shopping behavior to uncover purchasing trends, customer preferences, product performance, discount usage, and revenue patterns.

The goal is to transform raw customer shopping data into meaningful business insights that can help a retail company improve sales performance, customer engagement, customer loyalty, and marketing effectiveness.

The project follows a complete data analytics workflow:
- Data cleaning and preparation using Python
- Business analysis using SQL Server
- Interactive dashboard development using Power BI
- Business insights and strategic recommendations
- Project documentation and GitHub portfolio presentation
This project demonstrates how data analytics can support business decision-making by converting raw transactional data into actionable insights.
🎯 Business Problem Statement
A retail company wants to understand customer shopping behavior to improve sales, customer engagement, customer loyalty, and marketing effectiveness.

The company aims to identify how customer demographics, product preferences, discounts, shipping methods, product reviews, and subscription status relate to purchasing behavior and revenue.
Main Business Question
How can the company use customer shopping data to identify purchasing trends, improve customer engagement, and optimize marketing and product strategies?

🎯 Project Objectives
- Analyze customer purchasing patterns and spending behavior.
- Understand revenue contribution across customer demographics.
- Evaluate the relationship between discounts and customer spending.
- Identify top-rated products and popular products within categories.
- Compare customer spending across shipping methods.
- Analyze subscription status in relation to spending and revenue.
- Segment customers based on purchase history.
- Understand repeat buyer behavior and subscription participation.
- Build an interactive dashboard to communicate findings.
- Recommend data-driven strategies to improve customer engagement, loyalty, and sales.
🧰 Tools & Technologies
Technology	Application
Python	Data cleaning, preparation, and feature engineering
Pandas	Data manipulation, missing-value treatment, and transformation
NumPy	Numerical operations and data processing
Jupyter Notebook	Python analysis workflow
SQL Server	Business queries, aggregations, and customer analysis
Power BI	Interactive dashboard and KPI visualization
DAX	Measures and business metrics in Power BI
Git & GitHub	Version control and project portfolio documentation


📂 Dataset Overview
The dataset contains retail customer shopping information, including demographic details, purchase records, product information, discount usage, shipping preferences, review ratings, and subscription status.
Key Dataset Attributes
Attribute	Description
customer_id	Unique customer identifier
age	Customer age
gender	Customer gender
age_group	Engineered customer age category
item_purchased	Product purchased
category	Product category
purchase_amount	Amount associated with the purchase
previous_purchases	Number of previous purchases
purchase_frequency	Customer purchase frequency
discount_applied	Indicates whether a discount was applied
promo_code_used	Indicates promotional code usage
shipping_type	Shipping method selected
review_rating	Customer product review rating
subscription_status	Customer subscription status


The attributes listed above are based on the project fields discussed. Update this section if your actual dataset uses different names or contains additional columns.
🔄 Project Workflow
```mermaid
flowchart TD
    A[Raw Retail Customer Dataset] --> B[Python Data Cleaning]
    B --> C[Data Transformation & Validation]
    C --> D[Cleaned Dataset]
    D --> E[SQL Server Business Analysis]
    E --> F[Business Metrics & Findings]
    F --> G[Power BI Dashboard]
    G --> H[Business Insights & Recommendations]
    H --> I[GitHub Project Documentation]
```
🐍 1. Data Cleaning & Preparation — Python
Python was used to clean, standardize, and prepare the raw dataset for business analysis.

The main objective was to improve data quality, maintain consistency, and create analysis-ready data for SQL Server and Power BI.
Data Preparation Activities
1. Missing Value Treatment
- Identified missing values in the dataset.
- Found 37 missing review ratings.
- Imputed missing review ratings using the median rating of the corresponding product category.
- Used category-level median imputation to preserve differences in rating patterns across product categories.
Business benefit: Improves dataset completeness while using a category-specific value for missing ratings.
2. Column Name Standardization
- Converted column names into lowercase.
- Standardized names using snake_case.
- Removed inconsistent formatting and spaces from column names.
Example:
Original Column	Standardized Column
Customer ID	customer_id
Item Purchased	item_purchased
Purchase Amount (USD)	purchase_amount
Review Rating	review_rating


Business benefit: Makes the dataset easier to work with in Python, SQL Server, and Power BI.
3. Feature Engineering — Age Group
Created a new age_group feature to classify customers into four age categories.

This feature supports demographic analysis and customer segmentation.

Business benefit: Helps compare shopping behavior across different age groups and supports more targeted marketing strategies.
4. Data Transformation — Purchase Frequency
- Reviewed categorical purchase frequency values.
- Converted purchase frequency categories into numeric day values.
- Standardized the representation of customer purchase intervals.
Business benefit: Makes purchase frequency easier to compare, analyze, and visualize.
5. Redundant Column Removal
- Compared promo_code_used and discount_applied.
- Confirmed that the two columns matched across all records.
- Removed the redundant promo_code_used column from the analysis dataset.
Business benefit: Reduces duplicate information and simplifies downstream analysis.
6. Data Validation
- Checked for missing values after cleaning.
- Verified the transformed columns.
- Validated data consistency.
- Confirmed that no missing values remained after the preparation process.
Outcome: Prepared a cleaned and standardized dataset for SQL-based business analysis.
🗄️ 2. Business Data Analysis — SQL Server
SQL Server was used to perform business-focused analysis through filtering, aggregation, grouping, conditional logic, and ranking.

The objective was to answer practical business questions related to revenue, customer behavior, product performance, discounts, subscriptions, and loyalty.
SQL Business Questions
1. Revenue Analysis
Business Question: How much revenue is generated by male and female customers?

Analysis:
- Group customers by gender.
- Calculate total purchase amount for each group.
- Compare revenue contribution across customer demographics.
Business Value:
- Understand revenue distribution across customer groups.
- Support customer targeting and campaign planning.
- Identify opportunities for improving engagement.
2. Discount & Spending Analysis
Business Question: Are customers using discounts making purchases at or above the overall average purchase amount?

Analysis:
- Calculate the overall average purchase amount.
- Filter customers who have discounts applied.
- Identify discount users whose purchase amounts are at or above the overall average.
Business Value:
- Understand whether discounts are associated with higher-value purchases.
- Identify customer groups for targeted promotions.
- Support better discount strategy evaluation.
3. Product Rating Analysis
Business Question: Which five products have the highest average customer review ratings?

Analysis:
- Group records by product.
- Calculate average review rating.
- Rank products based on average ratings.
- Identify the top five products.
Business Value:
- Identify highly rated products.
- Support product promotion and merchandising.
- Highlight products with strong customer satisfaction signals.
4. Shipping Analysis
Business Question: How do average purchase amounts differ between Standard and Express shipping?

Analysis:
- Group customers by shipping type.
- Calculate average purchase amount for each shipping method.
- Compare Standard and Express shipping.
Business Value:
- Understand spending patterns across shipping options.
- Support shipping experience and service strategy.
- Explore opportunities to improve customer satisfaction.
5. Subscription Analysis
Business Question: How do subscribers and non-subscribers compare in customer count, average spending, and total revenue?

Analysis:
- Group customers by subscription status.
- Calculate customer counts.
- Calculate average purchase amount.
- Calculate total purchase amount.
Business Value:
- Understand the commercial value of subscription participation.
- Evaluate subscription engagement patterns.
- Identify opportunities for subscription growth and retention.
6. Discount Dependency Analysis
Business Question: Which five products have the highest percentage of purchases with discounts applied?

Analysis:
- Group purchases by product.
- Calculate total purchases per product.
- Count purchases where a discount was applied.
- Calculate the percentage of discounted purchases.
- Rank products by discount purchase percentage.
- Identify the top five products.
Business Value:
- Identify products with high discount usage.
- Support promotion planning and discount optimization.
- Help evaluate whether certain products depend heavily on promotional activity.
7. Customer Segmentation
Business Question: How can customers be classified based on their purchase history?

Analysis:
- Use previous_purchases to classify customer purchase history.
- Categorize customers into New, Returning, and Loyal segments.
Customer Segment	Purchase History
New	1 previous purchase
Returning	2 to 10 previous purchases
Loyal	More than 10 previous purchases


Business Value:
- Understand customer loyalty distribution.
- Support customer retention initiatives.
- Create targeted campaigns for different customer groups.
Confirm whether the dataset's purchase-count definition treats zero previous purchases as New customers before finalizing segmentation logic.
8. Product Popularity Analysis
Business Question: Which three products are most purchased within each product category?

Analysis:
- Group records by category and product.
- Count purchases for each product.
- Rank products separately within each category.
- Retrieve the top three products per category using SQL window functions.
Business Value:
- Identify popular products across categories.
- Support inventory planning and merchandising.
- Inform product recommendations and promotional strategies.
9. Repeat Buyer Analysis
Business Question: How does subscription status compare among customers with more than five previous purchases?

Analysis:
- Filter customers with more than five previous purchases.
- Compare subscription status among repeat buyers.
- Analyze subscription participation in this customer segment.
Business Value:
- Understand subscription patterns among repeat customers.
- Identify opportunities to improve subscription conversion.
- Support retention and loyalty program planning.
📊 3. Dashboard & Visualization — Power BI
Power BI is used to build an interactive dashboard that communicates the key business metrics and customer shopping patterns.

The dashboard is designed to provide a clear overview of retail performance and allow users to explore trends across customer and product dimensions.
Suggested Dashboard KPIs
KPI	Description
Total Revenue	Sum of purchase amounts
Total Customers	Count of unique customers
Total Purchases	Total purchase records
Average Purchase Amount	Average spending per purchase record
Discount Purchase Percentage	Percentage of purchase records with discounts
Subscriber Revenue	Revenue associated with subscribers
Non-Subscriber Revenue	Revenue associated with non-subscribers
Average Product Rating	Average review rating
Repeat Buyer Count	Customers meeting the repeat-buyer criteria
Top Products	Products ranked by purchase count


Suggested Dashboard Visuals
- KPI cards for revenue, customers, purchases, and average spending
- Bar chart comparing revenue by gender
- Product ranking visual for top-rated products
- Shipping type comparison chart
- Subscriber vs. non-subscriber revenue and spending comparison
- Discount usage by product
- Customer segmentation distribution
- Product popularity by category
- Repeat buyer subscription comparison
Suggested Dashboard Filters
- Gender
- Age group
- Product category
- Product purchased
- Subscription status
- Discount applied
- Shipping type
Dashboard Goal: Enable business users to explore shopping behavior, compare customer groups, and identify potential opportunities for improving business performance.

Add a screenshot of the completed dashboard in the images/ folder and embed it here when available.
<!-- Example:
![Power BI Dashboard](images/dashboard_screenshot.png)
-->💡 4. Business Insights & Recommendations
The analysis is designed to support actionable business decisions.

The recommendations below are strategic opportunities to investigate. They should be validated against actual project results before being reported as confirmed findings.
Customer Engagement
Opportunity: Understand differences in shopping behavior across demographic groups.

Recommendations:
- Develop customer campaigns based on purchasing patterns.
- Tailor product recommendations to relevant customer groups.
- Use demographic analysis to identify underserved customer segments.
Customer Loyalty
Opportunity: Understand the purchasing behavior of New, Returning, and Loyal customers.

Recommendations:
- Introduce loyalty rewards for repeat purchases.
- Offer targeted retention campaigns to returning customers.
- Encourage new customers to make a second purchase.
- Explore exclusive benefits for loyal customers.
Discount Optimization
Opportunity: Identify products with high percentages of discounted purchases.

Recommendations:
- Review discount frequency for high-discount-dependency products.
- Test targeted promotions instead of applying discounts broadly.
- Compare purchase behavior before and after promotional campaigns when time-based data is available.
- Evaluate whether discounts improve sales volume, revenue, or profit margin.
Product Strategy
Opportunity: Understand the relationship between product popularity and customer ratings.

Recommendations:
- Highlight highly rated products in marketing campaigns.
- Review low-rated products to identify customer experience issues.
- Use category-level product popularity to support inventory decisions.
- Explore complementary product recommendations.
Subscription Growth
Opportunity: Compare customer spending and purchasing behavior by subscription status.

Recommendations:
- Evaluate subscription conversion opportunities among repeat buyers.
- Communicate subscription benefits to relevant customer segments.
- Develop retention campaigns for existing subscribers.
- Compare subscriber revenue and spending with non-subscriber metrics.
Shipping Strategy
Opportunity: Understand purchasing patterns across shipping methods.

Recommendations:
- Review customer preferences for Standard and Express shipping.
- Evaluate shipping experience and customer satisfaction using available review or delivery data.
- Test shipping incentives where commercially appropriate.
Marketing Effectiveness
Opportunity: Use customer and product analysis to improve marketing targeting.

Recommendations:
- Develop segment-based marketing campaigns.
- Align promotions with product popularity and customer preferences.
- Monitor purchase and revenue metrics to assess campaign performance.
- Use further campaign-level data to measure marketing effectiveness directly.
📁 5. Project Repository Structure
Retail-Customer-Shopping-Behavior-Analysis/
│
├── data/
│   ├── raw/
│   │   └── customer_shopping_raw.csv
│   └── cleaned/
│       └── customer_shopping_cleaned.csv
│
├── python/
│   └── data_cleaning_preparation.ipynb
│
├── sql/
│   └── business_analysis_queries.sql
│
├── powerbi/
│   └── retail_shopping_behavior_dashboard.pbix
│
├── documentation/
│   └── business_insights_and_recommendations.md
│
├── images/
│   └── dashboard_screenshot.png
│
└── README.md
This is a suggested structure. Adjust the filenames and folders to match your actual repository. Do not upload confidential or restricted data to GitHub.
📦 6. Project Deliverables
Deliverable	Description
Python Notebook	Data cleaning, transformation, feature engineering, and validation
SQL Scripts	Nine business analysis queries
Power BI Dashboard	Interactive visualization of customer shopping behavior
Business Insights	Summary of findings and actionable recommendations
GitHub Documentation	Project overview, methodology, structure, and portfolio presentation


🧠 7. Skills Demonstrated
Technical Skills
- Python
- Pandas
- NumPy
- SQL Server
- SQL Aggregations
- CASE Statements
- Common Table Expressions (CTEs)
- Window Functions
- Data Cleaning
- Data Transformation
- Feature Engineering
- Power BI
- DAX
- Data Visualization
Analytical Skills
- Exploratory Data Analysis
- Revenue Analysis
- Customer Segmentation
- Product Performance Analysis
- Discount Analysis
- Subscription Analysis
- Customer Loyalty Analysis
- KPI Development
- Business Insight Generation
- Data-Driven Decision Making
🏁 Conclusion
This project demonstrates an end-to-end data analytics approach to understanding retail customer shopping behavior.

By combining Python data preparation, SQL Server business analysis, and Power BI visualization, the project transforms raw customer data into structured information that can support business decision-making.

The analysis focuses on revenue, product popularity, customer demographics, discount usage, shipping preferences, subscriptions, and repeat purchasing behavior.

The ultimate goal is to help retail businesses make informed decisions to improve customer engagement, strengthen loyalty, optimize promotions, and support sales growth.
