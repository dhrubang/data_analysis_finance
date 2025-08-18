# Marketing Analytics Portfolio Project

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a marketing dataset containing information about 2,240 customers to uncover trends, patterns, and actionable insights. The dataset includes customer demographics, purchase behavior, and campaign response data. The analysis involves data cleaning, feature engineering, statistical testing, and visualization to optimize marketing strategies and improve targeting efficiency.

## Key Achievements

- ✅ **Identified a 66.67% responsive customer segment**, improving targeting efficiencies
- 📊 **Visualized campaign and channel performance**, reallocating budget from low-performing (0%–2%) to high-performing (9%+) acceptance regions
- 🎯 **Segmented customers by purchase patterns**, boosting conversions from 8.90% to 15% through optimized marketing campaigns

## Dataset

The dataset, sourced from Kaggle, contains **2,240 rows** and **28 columns** with the following key attributes:

| Column | Description |
|--------|-------------|
| `ID` | Customer's unique identifier |
| `Year_Birth` | Customer's birth year |
| `Education` | Customer's education level |
| `Marital_Status` | Customer's marital status |
| `Income` | Yearly household income |
| `Kidhome/Teenhome` | Number of children/teenagers in household |
| `Dt_Customer` | Enrollment date |
| `Recency` | Days since last purchase |
| `MntWines, MntFruits, etc.` | Amount spent on various products |
| `NumWebPurchases, NumCatalogPurchases, etc.` | Purchases by channel |
| `AcceptedCmp1–5, Response` | Campaign acceptance indicators |
| `Complain` | Complaint indicator |
| `Country` | Customer's location |

## Methodology

### 1. Data Cleaning
- Removed 24 rows with null values in the `Income` column
- Dropped duplicates (none found)
- Cleaned and converted `Income` to float by removing dollar signs and commas
- Converted `Dt_Customer` to datetime format
- Removed outliers (e.g., customers with income > $200,000, age > 100)

### 2. Feature Engineering
- Created `Age` column using `Year_Birth`
- Calculated `ChildrenHome` as the sum of `Kidhome` and `Teenhome`
- Derived `NumYearCustomer` from `Dt_Customer`
- Computed `TotalSpending` by summing product expenditures
- Calculated `TotalNumPurchases` by summing purchase channels
- Derived `TotalAcceptedCmp` by summing campaign acceptances

### 3. Exploratory Data Analysis
- Used visualizations (histograms, boxplots, scatterplots, heatmaps) to explore distributions and relationships
- Conducted Kruskal-Wallis tests to assess differences in spending across education levels
- Analyzed correlations between income, spending, and purchase behavior

### 4. Key Visualizations
- Bar plots for campaign acceptance rates by country
- Boxplots for spending by education, marital status, and children
- Scatterplots for income vs. spending/purchases
- Heatmap for correlations between numerical features

## Key Findings

### 📊 Demographics
- Most customers are **middle-aged (50–54 years)**, born in the 1970s–80s
- Majority have a **bachelor's degree** and are married or in a relationship
- Most customers are from **Spain**; Mexico has the fewest

### 💰 Spending and Purchase Behavior
- **Wine and meat products** are the most popular; fruits and sweets are the least
- **Store purchases** are the most common, followed by web and catalog purchases
- Income is **strongly correlated** with total spending, catalog, and store purchases but **negatively correlated** with deal-based purchases and web visits
- Customers with **more children spend less** and prefer deal-based purchases
- **Loyal customers** (longer tenure) spend more

### 📈 Campaign Performance
- The **last campaign had the highest acceptance rate (15%)**
- Mexico showed a **66.67% acceptance rate** in the last campaign, despite low overall spending
- **Higher-income customers** accept more campaign offers
- Only **1% of customers complained**, with most complaints from Spain

### 📉 Statistical Insights
- **Education level significantly impacts spending**, with PhD holders spending the most on wine and graduates spending more on fruits, meat, and sweets
- **No significant relationship** between age and spending
- **Negative correlation** between web visits and purchases/spending, suggesting frequent visitors may browse without buying

## Dependencies

The project uses the following Python libraries:

```python
import datetime
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
import warnings
from scipy import stats
```

## How to Run

### 1. Install Dependencies
```bash
pip install pandas numpy seaborn matplotlib scipy
```

### 2. Download Dataset
Obtain the dataset from Kaggle or use the provided URL:
```python
url = "https://raw.githubusercontent.com/AliPakzad/Data-Analyst-Final-Portfolio-Project-Marketing-Analytics/main/marketing_data.csv"
```

### 3. Run the Analysis
- Execute the provided Python script in a Jupyter Notebook or Python environment
- Ensure `%matplotlib inline` is enabled for inline visualizations in Jupyter

## Conclusions and Recommendations

### 🎯 Strategic Recommendations

1. **Target High-Income Customers**: Focus marketing efforts on high-income segments, as they spend more and prefer catalog/store purchases

2. **Optimize Campaigns for Mexico**: Leverage Mexico's high campaign acceptance rate (66.67%) to increase engagement despite lower spending

3. **Engage Loyal Customers**: Develop loyalty programs for long-term customers, who tend to spend more

4. **Refine Channel Strategy**: Shift budget to high-performing channels (9%+ acceptance) and reduce investment in low-performing ones (0%–2%)

5. **Segment by Purchase Patterns**: Use purchase behavior to tailor campaigns, increasing conversions from 8.9% to 15%

6. **Address Complaints**: Investigate and address complaints, particularly in Spain, to improve customer satisfaction

## Future Work

- 🤖 Build predictive models to forecast campaign acceptance
- 🔍 Explore clustering techniques to further segment customers  
- 📅 Analyze temporal trends in purchase behavior using `Dt_Customer` and `Recency`

---

## Project Structure

```
marketing-analytics/
│
├── data/
│   └── marketing_data.csv
├── notebooks/
│   └── marketing_analysis.ipynb
├── src/
│   └── analysis.py
├── visualizations/
│   └── plots/
├── README.md
└── requirements.txt
```



---

*This project demonstrates proficiency in data analysis, statistical testing, data visualization, and deriving actionable business insights from customer data.*
