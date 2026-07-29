# Customer Correlation Analysis Using Python

## Project Overview

This project analyzes the relationship between customer characteristics and purchasing behavior using Python. Through data cleaning, feature engineering, exploratory data analysis (EDA), and correlation analysis, the project identifies which customer attributes are associated with higher spending and purchasing activity. The insights generated can help businesses better understand customer behavior and support data-driven marketing decisions.

---

## Objectives

* Clean and prepare customer data for analysis.
* Create new features such as customer age, total spending, and total purchases.
* Explore customer demographics and purchasing patterns.
* Analyze correlations between customer attributes and purchasing behavior.
* Visualize relationships using charts and a correlation heatmap.
* Generate actionable business insights to support customer segmentation and marketing strategies.

---

## Dataset Information

The project uses the **Marketing Campaign Dataset**, which contains customer demographic information, household characteristics, and purchasing history across multiple product categories.

### Key Features

**Customer Information**

* ID
* Year_Birth
* Education
* Marital_Status
* Income
* Kidhome
* Teenhome
* Dt_Customer
* Recency
* Complain

**Purchase Information**

* MntWines
* MntFruits
* MntMeatProducts
* MntFishProducts
* MntSweetProducts
* MntGoldProds
* NumDealsPurchases
* NumWebPurchases
* NumCatalogPurchases
* NumStorePurchases
* NumWebVisitsMonth

---

## Tools and Libraries

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Project Workflow

### 1. Data Collection

* Imported the Marketing Campaign dataset into Python.
* Loaded the dataset using Pandas.

### 2. Data Exploration

* Inspected dataset dimensions.
* Reviewed column names and data types.
* Generated descriptive statistics.
* Identified missing values and duplicate records.

### 3. Data Cleaning

* Removed duplicate records.
* Handled missing values.
* Verified data consistency.
* Prepared the dataset for analysis.

### 4. Feature Engineering

Created new variables to enhance analysis:

* Customer Age
* Total Spending
* Total Purchases
* Family Size

### 5. Exploratory Data Analysis (EDA)

Explored customer purchasing behavior through:

* Spending distribution
* Age distribution
* Income distribution
* Average spending by education
* Average spending by marital status
* Scatter plots of income, age, and family size versus spending

### 6. Correlation Analysis

Calculated Pearson correlation coefficients between numerical variables to identify relationships among customer characteristics and purchasing behavior.

### 7. Data Visualization

Created visualizations including:

* Correlation heatmap
* Scatter plots
* Histograms
* Bar charts

### 8. Business Insights

Interpreted the analysis results to identify factors that influence customer spending and purchasing behavior.

---

## Key Insights

The analysis revealed several meaningful relationships between customer characteristics and purchasing behavior:

* Customers with higher income generally spend more across product categories.
* Total spending is positively associated with the number of purchases made through web, catalog, and store channels.
* Wine purchases contribute a significant portion of overall customer spending.
* Customers with more recent purchases tend to exhibit different purchasing patterns than those who have not purchased recently.
* Demographic characteristics such as education level, marital status, and household composition may influence purchasing behavior.
* Correlation analysis helps identify customer segments that are likely to generate higher revenue.

---

## Conclusion

This project demonstrates how Python can be used to transform raw customer data into valuable business insights. By combining data cleaning, feature engineering, visualization, and correlation analysis, the project identifies important relationships between customer demographics and purchasing behavior. These findings can support customer segmentation, personalized marketing campaigns, and strategic business decision-making.

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Correlation Analysis
* Data Visualization
* Customer Analytics
* Business Intelligence
* Statistical Analysis
* Python Programming
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Repository Structure

```
Customer-Correlation-Analysis/
│
├── data/
│   └── marketing_campaign.csv
│
├── notebooks/
│   └── Customer_Correlation_Analysis.ipynb
│
├── images/
│   ├── correlation_heatmap.png
│   ├── spending_distribution.png
│   ├── income_vs_spending.png
│   ├── age_distribution.png
│   └── education_vs_spending.png
│
├── README.md
└── requirements.txt
```

---

## Future Improvements

* Perform customer segmentation using clustering techniques such as K-Means.
* Build predictive models to estimate customer spending.
* Develop an interactive dashboard using Tableau or Power BI.
* Conduct hypothesis testing to validate relationships between customer characteristics and purchasing behavior.
* Explore machine learning algorithms for customer behavior prediction.

---

## Author

**Jeycel Agustin**

Aspiring Data Analyst passionate about transforming data into actionable insights through Python, SQL, Tableau, and Power BI.
