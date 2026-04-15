# Amazon Sales Dataset Analysis

## Project Overview
This project analyzes the **Amazon Sales Dataset** to explore product pricing, discounts, ratings, and customer engagement.  
The main goal is to uncover useful business insights that can support pricing strategy, promotional planning, and category-level decision-making.

---

## Dataset Source
- **Source:** Kaggle
- **Dataset:** Amazon Sales Dataset by karkavelrajaj

---

## Problem Statement
The goal of this project is to analyze Amazon product data, including prices, discounts, ratings, and review activity, in order to identify useful business insights that support pricing strategy, promotion planning, and category-level decision-making.

---

## Project Structure
1. Data Quality Checking  
2. Data Wrangling / Cleaning  
3. Exploratory Data Analysis (EDA)  
4. Business Questions  
5. Insights and Recommendations  
6. Final Summary  

---

## Steps Performed

### 1. Data Quality Checking
- Loaded the dataset
- Reviewed the dataset structure
- Checked column names and data types
- Identified missing values
- Checked duplicated rows
- Summarized overall data quality

### 2. Data Wrangling / Cleaning
- Removed symbols such as currency signs, commas, and percentage marks
- Converted columns to proper numeric data types
- Handled missing values in `rating` and `rating_count`
- Created new features:
  - `discount_amount`
  - `savings_ratio`

### 3. Exploratory Data Analysis (EDA)
- Analyzed distributions of numeric variables
- Identified outliers using boxplots
- Explored relationships between price, discount, rating, and rating count
- Created correlation heatmap
- Compared categories by average rating and discount
- Identified the most reviewed products

### 4. Business Questions
The project answered the following business questions:
- Which main category has the highest average rating?
- Which main category has the highest average discount percentage?
- Which products have the highest customer engagement based on rating count?
- Is there a strong relationship between discount percentage and product rating?
- Do lower-priced products receive more customer engagement?

---

## Key Insights
- Most products are concentrated in the low to moderate price range.
- Product ratings are generally high and centered around 4.0.
- Price-related columns contain many outliers, indicating a small number of very expensive products.
- There is no strong relationship between discount percentage and product rating.
- Lower-priced products tend to receive more customer engagement based on rating count.

---

## Recommendations
- Focus marketing efforts on lower to moderately priced products, since they attract more engagement.
- Highlight highly rated categories in promotional campaigns.
- Monitor high-discount products carefully, as large discounts do not necessarily lead to better ratings.
- Use category-level insights to guide pricing and promotion strategies.

---

## Tools and Libraries Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Files in This Repository
- `Amazon_Sales_Dataset_Analysis.ipynb` → Main project notebook
- `README.md` → Project documentation

---

## Final Summary
This project analyzed the Amazon Sales Dataset to evaluate product prices, discounts, ratings, and customer engagement.  
The dataset was first checked for quality issues, then cleaned and prepared for analysis.  
Through exploratory data analysis and business questions, the project identified key patterns in pricing, ratings, and customer behavior.  
The results can support better pricing decisions, promotional planning, and category-level business strategies.

