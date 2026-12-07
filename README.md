# Supply Chain & Late Delivery Risk Analysis

## Project Overview
This project focuses on analysing supply chain operations, delivery performance, and profitability using Python and Power BI. The objective is to identify late delivery risks, understand operational bottlenecks, and analyse factors affecting business profitability.

The project uses historical supply chain data to generate actionable business insights through data cleaning, exploratory data analysis (EDA), and an interactive Power BI dashboard.

## Business Problem
The business needs to understand:
- Why are late deliveries a major operational concern?
- Which shipping modes have higher late delivery rates?
- How does delivery performance vary across different markets?
- Which departments contribute the most to overall profit?
- How do discounts relate to profitability?
- Where are potential opportunities to improve supply chain performance?

## Tools & Technologies
- **Python:** Data Cleaning, Data Validation, Feature Engineering and EDA
- **Pandas & NumPy:** Data Manipulation and Analysis
- **Power BI:** Interactive Dashboard and Data Visualization
- **DAX:** Measures and KPI Calculations

## Project Workflow

1. **Data Loading:** Loaded the supply chain dataset using Python.
2. **Data Cleaning:** Removed unnecessary columns and handled data quality issues.
3. **Data Validation:** Checked duplicate records, missing values, and invalid dates.
4. **Feature Engineering:** Created `Shipping_Delay_Days` and `Discount_Band`.
5. **Exploratory Data Analysis:** Analysed delivery performance, shipping modes, markets, discounts, and profitability.
6. **Power BI Dashboard:** Created an interactive dashboard with KPIs, charts, and slicers.

## Dataset Information
- Original Records: 180,519
- Original Columns: 53
- Final Cleaned Columns: 37
- Duplicate Records: 0
- Invalid Date Records: 0

## Key Performance Indicators (KPIs)
- Total Orders
- Total Sales
- Total Profit
- Late Delivery Rate
- Average Shipping Days

## Key Insights

- Identified 98,977 late delivery records in the dataset.
- Overall Late Delivery Rate was approximately 57.29% based on eligible records.
- First Class shipping had a 100% late delivery rate in the analysed data.
- Second Class shipping had a late delivery rate of 79.83%.
- Standard Class had a comparatively lower late delivery rate of 39.77%.
- Fan Shop was the highest profit-contributing department.
- Identified 33,784 negative-profit records, representing approximately 18.71% of the dataset.

## Power BI Dashboard Features

- Delivery Status Distribution
- Market-wise Delivery Performance
- Late Delivery Rate by Shipping Mode
- Discount vs Profitability Analysis
- Market-wise Sales & Profit Analysis
- Profit Contribution by Department
- Top 5 Product Categories by Profit

**Interactive Filters:**
- Order Date
- Market
- Shipping Mode

## Business Recommendations

1. Investigate First Class and Second Class shipping performance to identify possible operational bottlenecks.
2. Review dispatch planning and delivery processes to improve on-time delivery performance.
3. Monitor market-wise delivery performance and investigate regional logistics challenges.
4. Review negative-profit orders to understand the impact of pricing, costs, and discounts.
5. Analyse department and product profitability to support better business decisions.

## Project Structure

```text
Supply-Chain-Late-Delivery-Risk-Analysis/
│
├── Python/
│   └── Supply_Chain_Analysis.ipynb
│
├── PowerBI/
│   └── Supply_Chain_Dashboard.pbix
│
├── Images/
│   └── Supply_Chain_Dashboard.png
│
└── README.md
```

## Conclusion
This project demonstrates an end-to-end data analytics workflow using Python and Power BI. It transforms raw supply chain data into meaningful insights about delivery performance, operational risks, and profitability, helping support data-driven business decisions.

## Skills Demonstrated
Python | Pandas | NumPy | Data Cleaning | Data Validation | Feature Engineering | Exploratory Data Analysis | Power BI | DAX | Data Visualization | Business Analysis
