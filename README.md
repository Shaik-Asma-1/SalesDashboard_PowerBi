# SalesDashboard_PowerBi

An interactive Sales Dashboard built using Microsoft Power BI to analyze sales performance, profitability, product categories, customer orders, and payment methods.

📌 Project Overview

This project focuses on transforming raw sales data into meaningful business insights through an interactive Power BI dashboard.

The dashboard helps users explore sales-related information, understand business performance, and identify patterns across different product categories, sub-categories, locations, and payment methods.

🎯 Project Objectives

- Analyze overall sales and profit performance.
- Understand sales distribution across product categories.
- Identify profitable product sub-categories.
- Analyze customer orders across different states and cities.
- Understand customer payment preferences.
- Explore sales trends using interactive visualizations.

🛠️ Tools & Technologies

- Microsoft Power BI – Dashboard development and data visualization.
- Power Query – Data cleaning and transformation.
- DAX – Data analysis and calculations.
- CSV – Source datasets.

📁 Dataset Description

The project uses two CSV datasets:

1. Orders.csv

Contains order and customer-related information.

Column| Description
Order ID| Unique order identifier
Order Date| Date of the order
CustomerName| Customer name
State| Customer's state
City| Customer's city

2. Details.csv

Contains sales transaction and product-related information.

Column| Description
Order ID| Order identifier
Amount| Sales amount
Profit| Profit generated
Quantity| Number of products sold
Category| Product category
Sub-Category| Product sub-category
PaymentMode| Mode of payment

The datasets can be connected using the common Order ID field.

📈 Dashboard Preview

"Sales Dashboard" (salesDashbord_img.png)

🔍 Key Analysis Areas

The project dataset supports analysis of:

- Sales Analysis: Understanding revenue generated from orders.
- Profit Analysis: Evaluating business profitability.
- Product Analysis: Comparing product categories and sub-categories.
- Geographical Analysis: Exploring sales across states and cities.
- Payment Analysis: Understanding payment method distribution.
- Quantity Analysis: Evaluating product sales volume.

⚙️ How to Run the Project

1. Clone this repository:
   
   git clone https://github.com/Shaik-Asma-1/SalesDashboard_PowerBi.git

2. Navigate to the project folder:
   
   cd SalesDashboard_PowerBi

3. Install or open Microsoft Power BI Desktop.

4. Open the "SalesDashboard.pbix" file.

5. If prompted, update the CSV file paths in the data source settings.

6. Refresh the data to load the datasets.

7. Explore the dashboard and its available interactive features.

💡 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Building data models and establishing relationships.
- Creating interactive dashboards in Power BI.
- Working with sales and profitability datasets.
- Developing data visualizations for business analysis.
- Converting raw data into meaningful insights.

🚀 Future Enhancements

- Add more advanced DAX measures.
- Include year-over-year sales comparisons.
- Develop customer segmentation analysis.
- Add forecasting and sales trend analysis.
- Improve dashboard interactivity and visual design.
