# Olist E-Commerce: Revenue & Customer Behavior Analytics

**End-to-End Data Analytics Case Study | PostgreSQL • Python • Statistical Analysis • Power BI**

## 📌 Project Overview

This project is an end-to-end data analytics case study based on the **Olist Brazilian E-Commerce Dataset**, which contains approximately 100,000 orders placed between 2016 and 2018.

The objective is to analyze revenue performance, customer purchasing behavior, geographical trends, and delivery experience to identify opportunities for business growth and improved customer retention.

The project combines **PostgreSQL for database management and SQL analysis, Python for exploratory data analysis and statistical testing, and Power BI for interactive dashboards and business intelligence.**

The analysis goes beyond traditional reporting by transforming raw transactional data into meaningful business insights and actionable recommendations.

### Dashboard Preview

![Olist Customer and Delivery Experience](upload/Customer%20Overview.png)

### Dashboard Preview


![Olist Revenue and Growth Overview](upload/Revenue%20Overview.png)

## 🎯 Business Objectives

The analysis addresses the following business questions:

- **Revenue Performance:** How has revenue evolved over time, and which product categories and geographical regions contribute the most?
- **Customer Retention:** What percentage of customers make repeat purchases, and which customer segments generate the highest revenue?
- **Customer Behavior:** Are high-value customers returning, or is the business primarily dependent on one-time buyers?
- **Delivery Performance:** How do delivery delays affect customer satisfaction and review scores?
- **Operational Efficiency:** How do freight costs, payment patterns, and regional performance influence overall business performance?

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database management and SQL analysis |
| pgAdmin | Database administration |
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical hypothesis testing |
| SQLAlchemy | Python–PostgreSQL connectivity |
| Power BI | Interactive dashboards and reporting |
| DAX | KPI calculations and analytical measures |
| Power Query | Data transformation and preprocessing |
| Jupyter Notebook | Exploratory data analysis |

## 📂 Dataset Description

The project uses the publicly available **Olist Brazilian E-Commerce Dataset**.

The dataset contains multiple relational CSV files representing different aspects of the e-commerce marketplace.

**Dataset Source:** [Olist Brazilian E-Commerce Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

### Dataset Files

| Dataset | Description |
|---|---|
| `olist_customers_dataset.csv` | Customer information and geographical location |
| `olist_geolocation_dataset.csv` | Customer and seller geographical coordinates |
| `olist_order_items_dataset.csv` | Products purchased within each order |
| `olist_order_payments_dataset.csv` | Payment methods, installments, and payment values |
| `olist_order_reviews_dataset.csv` | Customer reviews and satisfaction scores |
| `olist_orders_dataset.csv` | Order status and delivery timestamps |
| `olist_products_dataset.csv` | Product details and categories |
| `olist_sellers_dataset.csv` | Seller information and location |
| `product_category_name_translation.csv` | Product category translations into English |

**Dataset Coverage:** 2016–2018

**Total Orders:** 99,441

## 🗄️ 1. Database Setup & Data Ingestion

The first stage involved creating a relational database in PostgreSQL and importing the raw CSV datasets.

### Database Configuration

- Database Name: `ecommerce_db`
- Database System: PostgreSQL
- Administration Tool: pgAdmin

### Automated Data Ingestion

Python was used to automate the ingestion process instead of manually importing individual CSV files.

Using `os` and `pandas`, the script iterates through the dataset directory, reads each CSV file, extracts its filename, and creates corresponding PostgreSQL tables using the `to_sql()` method.

```python
import os
import pandas as pd
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg2://username:password@localhost:5432/ecommerce_db"
)

data_folder = "data"

for file in os.listdir(data_folder):

    if file.endswith(".csv"):

        file_path = os.path.join(data_folder, file)

        df = pd.read_csv(file_path)

        table_name = file.replace(".csv", "")

        df.to_sql(
            name=table_name,
            con=engine,
            if_exists="replace",
            index=False
        )

        print(f"{table_name} uploaded successfully")
```

*Database credentials should be stored securely using environment variables.*

### Relational Data Modeling

The imported datasets were connected through their respective keys.

Major entities include:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Payments
- Reviews
- Product Categories

Database relationships and table structures were inspected using PostgreSQL's `information_schema` views.

## 🔍 2. Data Cleaning & Validation

Before performing business analysis, the datasets were examined to identify data quality issues and ensure reliable calculations.

### Data Quality Checks

- Checked missing and null values across important columns.
- Analyzed order status distributions.
- Identified incomplete and unfulfilled orders.
- Checked duplicate records.
- Investigated missing delivery timestamps.
- Validated purchase, approval, shipping, and delivery date sequences.
- Examined negative or invalid price and freight values.
- Identified unusually long delivery durations and potential outliers.
- Validated customer review scores.

### Order Status Analysis

Order statuses were analyzed to understand the distribution of completed and incomplete transactions.

Approximately 96–97% of orders were delivered, while a smaller proportion consisted of canceled and other incomplete orders.

### Reusable SQL Views

To avoid repeatedly writing complex joins, reusable SQL views were created in PostgreSQL.

The views combine relevant information from:

- Orders
- Order Items
- Customers
- Products
- Product Category Translations
- Sellers
- Payments and Reviews, where required

These views handle missing category information and calculate baseline business metrics.

**Major analytical views:**

- `vw_order_summary`
- `vw_product_summary`
- `vw_payment_summary`

The prepared SQL views were subsequently used for Python analysis and Power BI reporting.

## 📊 3. Exploratory Data Analysis (Python)

After preparing the SQL views, the data was imported into Python using SQLAlchemy and Pandas.

The analysis focused on identifying business trends, customer behavior, geographical performance, and operational inefficiencies.

### A. Revenue & Growth Analysis

Analyzed monthly revenue and order trends to understand marketplace growth.

**Key areas investigated:**

- Monthly revenue trends.
- Month-over-month revenue growth.
- Month-over-month order growth.
- Average Order Value (AOV).
- Revenue contribution by product category.
- Revenue contribution by customer state.
- Top-performing product categories.
- High-revenue categories with below-average customer ratings.

### B. Geographical Analysis

Analyzed state-level business performance to identify regions contributing significantly to revenue.

Metrics included:

- Total revenue by state.
- Number of orders and customers.
- Average Order Value.
- Average freight charges.
- Late delivery percentage.
- Average customer review score.
- Freight-to-revenue relationship.

### C. Payment Analysis

Analyzed payment behavior to understand customer payment preferences and transaction patterns.

The analysis covered:

- Payment method distribution.
- Total payment value by payment type.
- Average payment value.
- Average installment count.
- Payment contribution percentage.
- Customer review performance across payment types.

Credit cards accounted for approximately 78% of payment activity by value, while Boleto contributed approximately 17%.

## 👥 4. Customer Behavior & RFM Segmentation

One of the primary objectives was to understand why customer retention remained low despite strong customer acquisition.

To investigate this, **RFM (Recency, Frequency, Monetary) Analysis** was implemented using Python.

### RFM Methodology

RFM analysis evaluates customers based on three dimensions:

| Metric | Meaning | Business Interpretation |
|---|---|---|
| Recency (R) | Days since the last purchase | How recently the customer purchased |
| Frequency (F) | Total number of unique orders | How often the customer purchases |
| Monetary (M) | Total product revenue generated | How much the customer spends |

### RFM Scoring

Customers were assigned scores based on their purchasing behavior.

- **Recency:** More recent purchases received higher scores.
- **Frequency:** More purchases received higher scores.
- **Monetary:** Higher spending received higher scores.

Quantile-based scoring was used for Recency and Monetary values, while Frequency was categorized using purchase frequency thresholds.

### Customer Segments

The RFM model classified customers into actionable business segments:

| Customer Segment | Business Interpretation |
|---|---|
| Champions / Loyal Repeat | Recent customers with strong repeat purchasing behavior |
| Active Repeat | Customers who have purchased more than once |
| High-Value Recent (1x) | Recent one-time customers with high spending |
| Recent One-Time Buyers | Customers who purchased recently but have not returned |
| Dormant High-Spenders | Previously valuable customers who have become inactive |
| Hibernating / Lost (1x) | Inactive customers with limited purchasing activity |

### RFM Business Insights

The analysis revealed several important customer behavior patterns:

- Approximately **97% of customers are one-time buyers**.
- Repeat purchasing represents only around **3% of the customer base**.
- High-value one-time buyers represent an important revenue retention opportunity.
- Dormant high-spenders can be targeted through personalized win-back campaigns.
- Loyal repeat customers represent a relatively small but strategically important segment.

### Exporting RFM Results to PostgreSQL

After creating customer segments, the final RFM DataFrame was exported directly into PostgreSQL using Pandas `to_sql()`.

```python
cust_rfm.to_sql(
    name="customer_rfm",
    con=engine,
    schema="public",
    if_exists="replace",
    index=False,
    chunksize=1000,
    method="multi"
)
```

This created a reusable `customer_rfm` table that could be connected directly to Power BI for customer segmentation and retention analysis.

## 📈 5. Statistical Analysis & Hypothesis Testing

To investigate the relationship between delivery performance and customer satisfaction, a **Chi-Square Test of Independence** was performed using SciPy.

### Research Question

**Is delivery timeliness associated with customer satisfaction?**

### Hypotheses

**Null Hypothesis (H₀):**

There is no significant association between delivery timeliness and customer satisfaction.

**Alternative Hypothesis (H₁):**

There is a significant association between delivery timeliness and customer satisfaction.

### Methodology

1. Calculated delivery delay using actual and estimated delivery dates.
2. Classified orders into late and non-late delivery groups.
3. Categorized review scores into three satisfaction levels:
   - Negative
   - Neutral
   - Positive
4. Created a contingency table using Pandas `crosstab()`.
5. Applied `scipy.stats.chi2_contingency()` to perform the statistical test.
6. Evaluated the p-value against a significance level of 0.05.

### Statistical Interpretation

- If p-value is less than 0.05, reject the null hypothesis.
- If p-value is greater than or equal to 0.05, fail to reject the null hypothesis.

The analysis indicated a statistically significant association between delivery performance and customer satisfaction.

**Note:** Statistical association does not independently establish that delivery delays cause lower customer satisfaction.

## 📊 6. Power BI Dashboard & Business Intelligence

The final stage involved building an interactive Power BI dashboard connected directly to PostgreSQL.

The dashboard is divided into two analytical pages, each designed to answer specific business questions.

### Page 1: Revenue & Growth Overview

This dashboard focuses on marketplace revenue, order performance, category contribution, and geographical distribution.

**Key Performance Indicators (KPIs):**

| KPI | Dashboard Value |
|---|---:|
| Total Revenue | $13.22M |
| Total Orders | 96K |
| Average Order Value | $137.04 |
| Freight % of Revenue | 16.63% |
| Voucher Order % | 3.81% |

**Visualizations:**

- Monthly revenue growth trend.
- Average Order Value trend.
- State-wise revenue contribution.
- Top-performing product categories.
- Revenue concentration across geographical regions.
- Interactive Year, State, and Category slicers.

**Key Business Insights:**

- Revenue experienced significant growth during 2017 but reached a plateau during 2018.
- Average Order Value remained relatively stable despite increasing revenue.
- São Paulo, Rio de Janeiro, and Minas Gerais together contributed approximately 63% of revenue.
- The top five product categories generated approximately 40% of total revenue.
- Freight charges represented approximately 16.63% of product revenue.



### Page 2: Customer & Delivery Experience

This dashboard focuses on customer retention, purchasing behavior, delivery performance, and customer satisfaction.

**Key Performance Indicators (KPIs):**

| KPI | Dashboard Value |
|---|---:|
| Total Customers | 93K |
| Repeat Purchase Rate | 3.0% |
| Revenue per Customer | $141.62 |
| Late Delivery Rate | 6.77% |
| Average Review Score | 4.16 |

**Visualizations:**

- Customer RFM segment distribution.
- Revenue contribution by customer segment.
- Average review score by delivery delay bucket.
- State-level delivery performance.
- Freight percentage by state.
- High-risk geographical watchlist.
- Interactive Year, State, and Category slicers.

**Key Business Insights:**

- The majority of customers purchase only once.
- High-value one-time buyers represent a significant revenue opportunity.
- Customer ratings decline as delivery delays increase.
- Regions with higher freight costs and late delivery rates require operational attention.
- Repeat customer acquisition and retention should become major business priorities.



## 📐 7. Data Modeling & DAX Measures

A dedicated `Dim_Date` table was created to support chronological reporting and time-based analysis.

The date table covers January 2017 through August 2018 and includes year, month, and month sort columns.

### Core DAX Measures

**Volume & Revenue**

- Total Orders
- Total Revenue
- Total Customers
- Category Revenue
- Average Order Value (AOV)
- Revenue per Customer

**Revenue Contribution & Percentage**

- State Revenue Share %
- Category Revenue Share %
- Segment Revenue Share %
- Freight % of Revenue
- Voucher Order %

**Customer Retention**

- Repeat Customers
- Repeat Rate %

**Delivery & Experience**

- Late Delivery Rate %
- Average Freight
- Average Review Score

DAX functions such as `SUM()`, `DISTINCTCOUNT()`, `CALCULATE()`, `ALL()`, and `DIVIDE()` were used to build dynamic measures that respond to dashboard filters and slicers.

Power Query was also used for data transformations, including purchase date preparation and delivery delay categorization.

## 💡 8. Key Business Recommendations

Based on the findings, the following strategies are recommended.

### 1. Improve Customer Retention

- Launch targeted campaigns for high-value one-time buyers.
- Introduce second-order incentives and personalized recommendations.
- Run win-back campaigns for dormant high-spenders.
- Implement post-delivery engagement campaigns within 15–35 days.

### 2. Improve Delivery Performance

- Prioritize regions with higher late-delivery rates.
- Use predictive analytics and route optimization to improve delivery estimates.
- Monitor logistics partners and identify recurring delivery bottlenecks.
- Improve estimated delivery date calibration.

### 3. Optimize Freight Costs

- Introduce free-shipping thresholds where commercially viable.
- Explore consolidated shipments.
- Investigate high-freight geographical regions.
- Monitor freight costs relative to product revenue and order value.

### 4. Optimize Revenue Generation

- Focus marketing efforts on high-performing product categories.
- Investigate high-revenue categories with below-average customer satisfaction.
- Develop region-specific growth strategies.
- Monitor revenue growth alongside AOV.

### 5. Improve Customer Experience

- Monitor customer satisfaction across delivery delay categories.
- Identify products and sellers associated with poor customer experiences.
- Introduce quality monitoring for high-revenue categories.
- Track delivery performance as an important customer experience KPI.

## 🔄 9. End-to-End Project Workflow

The complete analytical workflow followed in this project:

```text
             OLIST RAW CSV DATASETS
                       |
                       v
              PYTHON DATA INGESTION
                       |
                       v
                  POSTGRESQL
                       |
                       v
             RELATIONAL TABLE STRUCTURE
                       |
                       v
              DATA VALIDATION & AUDIT
                       |
                       v
              SQL JOINS & AGGREGATION
                       |
                       v
                REUSABLE SQL VIEWS
                       |
                       v
               PYTHON DATA ANALYSIS
                       |
             +---------+----------+
             |         |          |
             v         v          v
          Revenue   Customer   Delivery
          Analysis  RFM        Analysis
             |         |          |
             |         v          v
             |      RFM TABLE  STATISTICAL
             |         |       TESTING
             |         |
             +---------+----------+
                       |
                       v
                POWER BI MODEL
                       |
                       v
               DAX & POWER QUERY
                       |
                       v
             INTERACTIVE DASHBOARDS
                       |
                       v
           BUSINESS INSIGHTS & ACTIONS
```

## 🚀 10. How to Run the Project

### Prerequisites

- Python 3.9+
- PostgreSQL
- pgAdmin
- Power BI Desktop
- Jupyter Notebook

### Step 1: Clone the Repository

```bash
git clone https://github.com/aditya-students/Olist-E-Commerce-Revenue-Customer-Behavior-Analytics.git
```

```bash
cd Olist-E-Commerce-Revenue-Customer-Behavior-Analytics
```

### Step 2: Install Git LFS

Git LFS is required to download the Power BI dashboard.

```bash
git lfs install
git lfs pull
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary scipy jupyter
```

### Step 5: Configure PostgreSQL

1. Open pgAdmin.
2. Create a database named `ecommerce_db`.
3. Configure the PostgreSQL connection in your Python script.
4. Download the Olist datasets from Kaggle.
5. Place the CSV files inside the `data/` directory.
6. Run the ingestion script to load the datasets into PostgreSQL.

### Step 6: Execute SQL Queries

Use the SQL documentation included in the repository:

`Olist E-Commerce SQL Analysis Queries.pdf`

Execute the queries to inspect database relationships, validate datasets, perform joins, and create analytical views.

### Step 7: Run Python Analysis

Open Jupyter Notebook:

```bash
jupyter notebook
```

Open and execute:

`_Revenue & Customer Behavior Data Analytics.ipynb`

Run the cells sequentially to perform exploratory data analysis, customer segmentation, and statistical testing.

### Step 8: Open the Power BI Dashboard

Open:

`Olist_Business_Dashoard.pbix`

Configure the PostgreSQL connection if necessary, refresh the datasets, and explore both dashboard pages.

## 📁 11. Repository Contents

```text
Olist-E-Commerce-Revenue-Customer-Behavior-Analytics/
│
├── data/
│   └── Raw Olist CSV datasets
│
├── upload/
│   ├── Revenue Overview.webp
│   └── Customer Overview.webp
│
├── .gitattributes
│
├── README.md
│
├── Olist_Business_Dashoard.pbix
│
├── Olist E-Commerce SQL Analysis Queries.pdf
│
└── _Revenue & Customer Behavior Data Analytics.ipynb
```

**Note:** The raw CSV datasets are not included in the GitHub repository. Download them separately from Kaggle and place them inside the `data/` directory.

The Power BI dashboard is stored using **Git Large File Storage (Git LFS)** because of its file size.

## 📚 12. Skills Demonstrated

This project demonstrates practical experience in:

- End-to-end data analytics workflows.
- Relational database management.
- SQL joins, aggregations, and reusable views.
- Automated data ingestion using Python.
- Data cleaning and validation.
- Exploratory Data Analysis (EDA).
- Business KPI development.
- Customer segmentation using RFM analysis.
- Statistical hypothesis testing.
- Data visualization and storytelling.
- Power BI dashboard development.
- DAX measures and data modeling.
- Translating analytical findings into business recommendations.

## 🏁 Conclusion

This project demonstrates how raw e-commerce data can be transformed into meaningful business intelligence through a combination of SQL, Python, statistical analysis, and Power BI.

The analysis highlights three important business challenges: **low repeat customer retention, revenue concentration, and the relationship between delivery performance and customer satisfaction.**

By combining customer segmentation, geographical analysis, revenue trends, and statistical investigation, the project provides a data-driven foundation for improving customer retention, optimizing logistics, and supporting sustainable marketplace growth.

---

**Project Domain:** E-Commerce Analytics & Business Intelligence

**Tools:** PostgreSQL | Python | Power BI | DAX

**Dataset:** Olist Brazilian E-Commerce Public Dataset

**Analysis Period:** 2016–2018
