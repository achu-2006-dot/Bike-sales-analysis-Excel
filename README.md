Bike Sales Analysis & Interactive Dashboard Using Excel

Project Overview

This project focuses on analyzing bike purchase data using Microsoft Excel. The dataset was cleaned and transformed, followed by analysis using PivotTables and the development of an interactive dashboard to explore bike purchasing patterns.
## Dashboard Preview

![Bike Sales Dashboard](Bike_sales_dashboard.png)

Dataset Details

- Dataset: Bike Sales Dataset
- Source: GitHub repository 
- Purpose: To analyze customer demographics and bike purchasing patterns.

Project Workflow

1. Data Cleaning & Preparation

- Replaced "M" and "S" in the Marital Status column with "Married" and "Single" for user's better readability.
- Replaced "M" and "F" in the Gender column with "Male" and "Female".
- Created a new Age Category column using a Nested IF formula to categorize individuals into different age groups.

2. Data Analysis Using PivotTables

Created three PivotTables to analyze bike purchasing patterns.

PivotTable 1: Gender & Income Analysis

- Rows: Gender
- Columns: Bike Purchase Status
- Values: Average Income

PivotTable 2: Commute Distance & Bike Purchases

- Rows: Commute Distance
- Columns: Bike Purchase Status (Yes/No)
- Values: Count of Bike Purchase Status
- Created a pie chart to visualize the results.

PivotTable 3: Age Category & Bike Purchases

- Rows: Age Category
- Columns: Bike Purchase Status (Yes/No)
- Values: Count of Bike Purchase Status

3. Interactive Dashboard

Created an interactive dashboard using the three PivotTables and their visualizations.

Dashboard Features

- Interactive charts for data visualization
- Three slicers for dynamic filtering:
  - Marital Status
  - Education
  - Region
- Connected all three slicers to all three PivotTables to enable interactive filtering across the dashboard.

Tools & Skills

- Microsoft Excel
- Data Cleaning & Transformation
- Nested IF Formulas
- PivotTables
- Data Visualization
- Interactive Dashboard Development
- Slicers & Dynamic Filtering

Project Files

- "Raw_Dataset.xlsx" – Original dataset
- "Bike_Sales_Analysis.xlsx" – Cleaned dataset, three PivotTables, and interactive dashboard

Learning Outcomes

- Gained hands-on experience in cleaning and transforming raw data.
- Practiced using Excel formulas for data categorization.
- Analyzed bike purchasing patterns using PivotTables.
- Developed an interactive dashboard with slicers for dynamic data exploration.
