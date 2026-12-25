# Superstore Sales & Profitability Analysis Using Python

**Data Analyst | Python · Power BI** | Sales, Profit & Discount Analysis

This project analyzes 10,194 retail transactions from the Sample Superstore dataset to understand sales performance, product categories, regional trends, customer segments, and profitability. Python was used for data preparation and exploratory analysis, and Power BI was used to build an interactive dashboard.

## Key Results

- **Technology** recorded the highest total profit among the three product categories, at 146.5K USD.
- **Furniture** had sales comparable to Office Supplies but a low profit margin of 2.6%.
- **West** was the strongest region for both sales and profit.
- **Consumer** contributed 50.3% of total sales, followed by Corporate (30.8%) and Home Office (18.9%).
- **Discount and profit** showed a negative correlation of -0.22, indicating that higher discounts are associated with lower profit.
- **Sales and profit** showed a moderate positive correlation of 0.48.

*Note: Correlation indicates association, not causation.*

## Project Objectives

- Analyze sales and profit across product categories, regions, and customer segments.
- Compare sales performance with profitability.
- Examine the relationship between discounts and profit.
- Identify high-performing and low-performing product categories.
- Present analytical findings through an interactive Power BI dashboard.

## Dataset

- **Source:** Sample Superstore dataset (Kaggle)
- **Records:** 10,194 transactions
- **Key Fields:** Sales, Profit, Discount, Quantity, Category, Region, Segment, Order Date, and Ship Date

## Data Preparation

- Inspected the dataset structure, columns, and data types.
- Checked all columns for missing values; none were found.
- Checked for duplicate records; none were found.
- Verified numeric fields and converted order and ship dates to datetime format.
- Standardized column names for consistent analysis.

## Tools & Technologies

- **Python:** Primary analysis language
- **Pandas & NumPy:** Data preparation, analysis, and numerical operations
- **Matplotlib & Seaborn:** Data visualization and correlation heatmaps
- **Power BI:** Interactive dashboard development

## Exploratory Data Analysis

- Sales and profit comparisons across product categories
- Regional and customer segment performance analysis
- Correlation analysis of numerical variables
- Discount versus profit analysis

## Dashboard Preview

The Power BI dashboard includes four slicers (Year, Region, Category, and Segment), KPI cards for Total Sales, Total Profit, Profit Margin, and Quantity, and charts for monthly sales trend, profit by sub-category, discount versus profit, and sales by category.

![Power BI Dashboard](python%20dashboad.png.png)

## Business Recommendations

- Review high-discount transactions to help protect profit margins.
- Investigate low-profit products, such as Tables, for pricing or cost improvements.
- Study the practices of stronger-performing regions to identify opportunities in weaker ones.
- Use monthly sales trends to support planning and forecasting.

## How to Run

1. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Download `samplesuperstore.csv` and place it in the same folder as the notebook.
3. Open `Retail_Sales_Analysis.ipynb` in Jupyter Notebook and run all cells.
4. To explore the interactive dashboard, open `Superstore_Dashboard.pbix` in Power BI Desktop.

## Project Files

- `Retail_Sales_Analysis.ipynb`: Python notebook with data preparation, analysis, and visualizations
- `Superstore_Dashboard.pbix`: Interactive Power BI dashboard
- `dashboard_preview.png`: Dashboard screenshot

## Skills Demonstrated

Python · Pandas · NumPy · Data Cleaning · Exploratory Data Analysis · Matplotlib · Seaborn · Power BI · Data Visualization · Business Analysis

## Author

**Aliya C N**
Data Analyst | BCA Graduate
Excel · SQL · Python · Power BI

[GitHub Profile](https://github.com/aliyacnofficial) | [LinkedIn](https://linkedin.com/in/aliya-c-n-23b851283) | [Email](mailto:aliyacn.official@gmail.com)
