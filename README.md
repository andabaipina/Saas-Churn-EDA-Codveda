SaaS Customer Churn — Exploratory Data Analysis (EDA)
A Python notebook-based analysis project for exploring, visualizing, and identifying key drivers behind SaaS customer churn.

📌 Project Overview
This project performs an end-to-end Exploratory Data Analysis (EDA) on a dataset of 5,000 SaaS customers. The analysis focuses on understanding customer behaviors, product usage, support interactions, and financial metrics to identify patterns associated with churn.

Key Objectives
Compute Summary Statistics: Calculate mean, median, standard deviation, variance, and percentiles across numeric attributes.

Data Visualization: Analyze univariate and bivariate distributions using histograms, scatter plots, and box plots.

Correlation Analysis: Construct a correlation matrix to isolate linear associations between usage metrics and churn status.

Insights Synthesis: Generate an automated summary report outlining key retention metrics and risk factors.

🛠️ Tools & Libraries
Python 3.10


Pandas — Data manipulation and numerical summaries

NumPy — Synthetic data generation and numerical operations

Matplotlib & Seaborn — Statistical data visualization

📊 Dataset Structure
The dataset contains 5,000 customer records with the following features:

Feature Name	Type	Description
customer_id	String	
Unique identifier (CUST00000 to CUST04999)

tenure_months	Integer	
Length of customer relationship in months (1–72)

contract_type	Categorical	
Subscription contract type (Annual vs. Month-to-month)

monthly_spend	Float	
Monthly recurring revenue ($15 to $1,200)

num_users	Integer	
Total user seats allocated (1–200)

product_usage_score	Float	
Normalized user activity/engagement score (0–100)

support_tickets_90d	Integer	
Support tickets logged in the last 90 days (0–25)

payment_failures_12m	Integer	
Failed billing transactions in the past 12 months (0–6)

nps_score	Float/NaN	
Net Promoter Score (-100 to 100, includes ~8% missingness)

churned	Binary	
Target variable (1 = Churned, 0 = Retained)

Note: The notebook contains built-in self-contained data generation code (using numpy.random), meaning no external file downloads or uploads are strictly required to run it. Instructions are included for swapping in a custom CSV file.

🚀 Execution Guide
Clone or download the Jupyter Notebook (SaaS_Churn_EDA.ipynb).

Open the file in Google Colab, Jupyter Lab, or VS Code.

Run the cells sequentially from top to bottom:

Step 0: Setup & environment styling

Step 1: Data generation/loading

Step 2: Structural inspection (info(), isna())

Step 3: Descriptive statistics calculation

Step 4: Histogram plot generation (hist_grid.png)

Step 5: Bivariate scatter plots (scatter_grid.png)

Step 6: Box plots & IQR outlier screening (box_grid.png)

Step 7: Correlation matrix calculation (correlation_matrix.png)

Step 8: Executive insights summary generation

💡 Key Findings
Distribution Skewness: Most financial and interaction metrics (e.g., monthly_spend, tenure_months) demonstrate right-skewed distributions where mean values exceed medians.

Churn Signals: Lower product_usage_score and shorter tenure_months exhibit the strongest linear relationships with customer churn. Account size (num_users) and spending (monthly_spend) show minimal direct linear impact on churn.

Contract Impact: Contract structure (Month-to-month vs. Annual) represents one of the largest single gaps in overall churn rates.
