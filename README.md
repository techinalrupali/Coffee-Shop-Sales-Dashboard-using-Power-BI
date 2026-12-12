# Coffee-Shop-Sales-Dashboard-using-Power-BI
Interactive Coffee Shop Sales Dashboard created using Microsoft Power BI to analyze transactions, revenue, profit, store performance, city sales, and product categories.
# Coffee-Shop-Sales-Dashboard-using-Power-BI

This project is an interactive Coffee Shop Sales Dashboard created using Microsoft Power BI to analyze coffee shop sales data and identify useful insights related to transactions, quantity sold, revenue, profit, branches, shops, cities, and product categories.

## ☕ Coffee Shop Sales Dashboard – Power BI Project

### 📌 Project Overview

The **Coffee Shop Sales Dashboard** is a Power BI data analytics project designed to analyze coffee shop retail transactions and generate meaningful business insights.

This dashboard provides an overview of total transactions, total quantity sold, total revenue, total profit, branch performance, shop-level sales volume, city-wise revenue breakdown, and product category performance using KPI cards, interactive slicers, and charts.

The main objective of this project is to transform raw coffee shop sales data into meaningful visual insights that help stakeholders track sales performance, compare store locations, and identify top-performing products.

### 🎯 Project Objectives

* Track core business metrics through KPI cards (`Total Transaction`, `Total Quantity`, `Total Revenue`, and `Total Profit`).
* Provide interactive filtering across `Year` (`2021`–`2023`), `Month`, and `Shop Name`.
* Compare revenue and quantity sold across different store branches.
* Analyze the share of total quantity sold across individual coffee shop locations.
* Evaluate revenue contributions across major cities (`Chicago`, `Los Angeles`, `New York`, `Austin`, and `Seattle`).
* Examine revenue share and unit volume across product categories (`Sandwiches`, `Snacks`, `Tea Beverages`, `Specialty Drinks`, `Desserts`, `Cold Drinks`, and `Coffee Beverages`).

### 🛠️ Tools & Technologies Used

* Microsoft Power BI
* Power Query (Data Cleaning & Transformation)
* DAX (Measures & KPI Calculations)
* Interactive Slicers & Filters
* Data Modeling
* Data Visualization

### 📊 Dashboard KPIs

The dashboard includes the following key performance indicators (shown for the selected filter view `2023` / `All` months):

| KPI | Value |
| :--- | :--- |
| Total Transaction | 3.33K |
| Total Quantity | 5K |
| Total Revenue | 15.37K |
| Total Profit | 5.38K |

### 📈 Dashboard Visualizations

The dashboard contains five major visualizations along with three interactive slicers (`Year`, `Month`, and `Shop Name`):

1. **Revenue by Qty Sold by Branch**: A combo column-and-line chart comparing `Sum of REVENUE` and `Sum of QTY SOLD` across branches from `Central Park` (`3.6K` revenue / `1.1K` qty) to `Hollywood Hills` (`0.9K` revenue).
2. **Total Qty Sold by Shop Name**: A donut chart displaying the quantity sold and percentage share across coffee shops (`Suburban Sip Spot`, `Perk Café`, `Brew Cafe`, `Hills Cafe`, `Park Roaste`, `Lakeside Brew`, `Loop Latte Lounge`, `Magnificent Mile Cafe`, `Coffee House`, etc.).
3. **Revenue by City**: A waterfall chart breaking down total revenue (`15.4K`) across `Chicago` (`3.7K`), `Los Angeles` (`3.4K`), `New York` (`3.3K`), `Austin` (`2.8K`), and `Seattle` (`2.1K`).
4. **Revenue by Product Category**: A pie chart showing revenue distribution across product categories, led by `Sandwiches` (`2.35K` / `15.27%`), `Tea Beverages` (`2.3K` / `14.95%`), and `Specialty Drinks` (`2.27K` / `14.77%`).
5. **Qty Sold by Product Category**: A treemap comparing unit sales across categories, including `Sandwiches` (`731`), `Snacks` (`702`), `Tea Beverages` (`701`), `Specialty Drinks` (`698`), `Desserts` (`663`), `Cold Drinks` (`632`), and `Coffee Beverages` (`608`).

### 🔍 Key Insights

* For `2023` across all months, the business recorded **3.33K** transactions, **5K** units sold, **15.37K** in total revenue, and **5.38K** in total profit.
* **Central Park** is the top-performing branch, generating **3.6K** in revenue and **1.1K** in quantity sold—nearly double the next highest branches (`Madison Street` and `Capitol Hill` at `1.9K` each).
* **Chicago** (`3.7K`), **Los Angeles** (`3.4K`), and **New York** (`3.3K`) contribute the largest shares of total city revenue (`15.4K`).
* **Sandwiches** lead both revenue (`2.35K` / `15.27%`) and unit volume (`731` units), closely followed by **Tea Beverages** (`2.3K` / `701` units) and **Snacks** (`702` units).
* Quantity sold is evenly distributed across top shop locations, with **Suburban Sip Spot** (`316` units / `6.67%`), **Perk Café** (`308` units / `6.5%`), and **Brew Cafe** (`307` units / `6.48%`) leading the group.

### 📁 Project Files

* `Coffee Shop Sales Dashboard.pbix` – Power BI Desktop file containing the data model, DAX measures, and interactive dashboard.
* `Coffee Shop Sales Dashboard.png` – Screenshot of the completed Power BI dashboard.
* `Coffee Shop Sales Dataset.xlsx` *(or `.csv`)* – Raw dataset used for analysis.

### 📂 Dataset Columns

Update or confirm the exact column headers from your dataset file:

| Column Name | Description |
| :--- | :--- |
| Transaction ID | Unique identifier for each transaction |
| Transaction Date | Date of the transaction (used for `Year` and `Month` slicers) |
| Shop Name | Name of the coffee shop location |
| Branch | Store branch name |
| City | City where the coffee shop is located |
| Product Category | Category of the item sold (e.g., Sandwiches, Snacks, Tea Beverages) |
| Quantity | Number of units sold in the transaction |
| Revenue | Total sales revenue generated |
| Profit | Net profit earned from the transaction |
### 💡 Skills Demonstrated

* Data Cleaning and Transformation (Power Query)
* Data Modeling
* DAX Calculations & KPI Development
* Exploratory Data Analysis (EDA)
* Interactive Dashboard Design
* Data Visualization
* Business Insight Generation

### 🚀 How to Use This Project

1. Download the `.pbix` file from this repository.
2. Open the file using **Microsoft Power BI Desktop**.
3. Use the `Year`, `Month`, and `Shop Name` slicers on the left panel to filter the visuals dynamically[cite: 6].
4. Hover over charts and data points to explore detailed tooltips and insights.

### 👩‍💻 Author

Rupali Birajdar  
Aspiring Data Analyst | Excel | SQL | Power BI | Tableau | Python
