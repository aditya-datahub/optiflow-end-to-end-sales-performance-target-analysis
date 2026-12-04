# OptiFlow – End-to-End Sales Performance & Target Analysis

An end-to-end data analytics project focused on analyzing **sales performance against targets** using **Python, SQL, and Power BI**.  
This project covers the complete analytics lifecycle — from raw data cleaning and integration to KPI analysis and an interactive business dashboard.

---

## 🔎 About This Project
Organizations often track sales and targets separately, making it difficult to understand *why* targets are missed or *which areas require attention*.  
**OptiFlow** bridges this gap by integrating order-level sales data with target data to provide actionable insights on performance, profitability, and underperforming categories.

---

## 🗂️ Raw Data Sources
The project begins with **three raw CSV datasets**:

1. **List of Orders.csv**  
   - Order-level information (order date, state, order value, profit, etc.)

2. **Order Details.csv**  
   - Item-level details such as category, quantity, and sales distribution

3. **Sales target.csv**  
   - Monthly sales targets by product category

These datasets are cleaned **individually** before integration.

---

## 🔄 Project Workflow (Step-by-Step)

### 1️⃣ Data Cleaning (Python – Jupyter Notebooks)
Each raw dataset is cleaned separately to ensure accuracy and consistency:
- Handling missing and inconsistent values
- Data type corrections
- Feature engineering (year, month)
- Removing duplicates and anomalies

📓 Notebooks:
- `01_orders_data_cleaning.ipynb` → *List of Orders.csv*
- `02_order_items_data_cleaning.ipynb` → *Order Details.csv*
- `03_sales_target_data_cleaning.ipynb` → *Sales target.csv*

📁 Outputs:
- `orders_cleaned.csv`
- `order_items_cleaned.csv`
- `sales_target_cleaned.csv`  
(Location: `cleaned_data/`)

---

### 2️⃣ Data Integration
The cleaned datasets are merged to create analytical-ready tables:
- Orders + Order Details → consolidated sales dataset
- Sales data + Targets → **Sales vs Target** dataset

📓 Notebook:
- `04_data_integration.ipynb`

📁 Final integrated datasets:
- `orders_full.csv`
- `sales_vs_target.csv`

---

### 3️⃣ Exploratory Data Analysis (EDA)
EDA was performed to uncover early insights, including:
- Monthly sales and profit trends
- State-wise performance distribution
- Category-level sales contribution
- Identification of potential underperforming periods

📓 Notebook:
- `05_eda_analysis.ipynb`

---

### 4️⃣ SQL Analysis
SQL was used to:
- Calculate KPI metrics
- Compare actual sales vs targets
- Identify underperforming categories and months
- Prepare summarized tables for dashboard consumption

The analysis covers 9 queries:
1. Overall business performance (total orders, sales, profit)
2. Monthly sales and profit trend
3. State-wise sales performance
4. High-value but loss-making orders (order value above average with negative profit)
5. Target vs actual sales by category and month
6. Performance status of every category-month (Overachieved / Near Target / Underperforming / Critical Underperformance)
7. Critically underperforming categories (achievement below 50%)
8. Categories that exceeded their targets
9. Category-wise profit margin

📁 Location:
- `sql/`

---

### 5️⃣ Power BI Dashboard

The final datasets were loaded into **Power BI** to build an interactive dashboard that tracks sales performance, profit, and target achievement across time (monthly and yearly), categories, and states.

A stakeholder-ready PDF version of the dashboard is available in the `reports/` folder.

#### 📊 Dashboard Highlights
- Total Orders, Total Sales, Total Profit
- Profit Margin % with **conditional color formatting**
- Monthly Sales vs Profit trend
- State-wise sales performance
- Category-wise Sales vs Target comparison
- **Critically Underperforming Categories** table
- Dynamic slicers (Year, State)

---

## 🖼️ Dashboard Preview

### Main Dashboard

![Sales Performance & Target Achievement Dashboard](assets/dashboard_overview.png)

### Profit Margin Tooltip
A custom tooltip was designed for **Profit Margin %** to:
- Explain the metric clearly
- Provide business context for low margins
- Improve dashboard interpretability

![Profit Margin Tooltip](assets/profit_margin_tooltip.png)

---

## 📈 Key Insights
- Some categories meet targets but generate **low profit margins**
- Electronics category shows **high monthly volatility**
- Certain states consistently outperform others
- Target achievement alone does not guarantee profitability
- Furniture has the lowest profit margin (1.81%) against 8.03% for Clothing
- April–September 2018 were loss-making; October 2018–March 2019 were profitable
- Conditional formatting helps quickly flag **At Risk** and **Needs Attention** segments

---

## 📏 Definitions & Caveats
- **Target achievement %** (`achievement_pct`) = actual sales ÷ monthly target, calculated per category and month in the `sales_vs_target` table.
- **Performance bands**: 100% or above = Overachieved, 80–99% = Near Target, 50–79% = Underperforming, below 50% = Critical Underperformance.
- **Profit margin %** = total profit ÷ total sales, calculated on aggregated totals (not an average of order-level margins).
- **Why this matters**: the targets measure revenue only, so a category can hit its sales target and still be unprofitable. Targets and profit should be read side by side.
- **Caveat**: the dataset is small (roughly 500 orders), so category and state differences are directional, not statistically conclusive.

---

## 🛠️ Tools & Technologies
- **Python** (Pandas, NumPy)
- **SQL**
- **Power BI**
- **Jupyter Notebook**
- **Git & GitHub**

---

## 📂 Repository Structure
```
optiflow-end-to-end-sales-performance-target-analysis/
│
├── assets/             # Dashboard & tooltip screenshots
├── cleaned_data/       # Cleaned & integrated datasets
├── notebooks/          # Data cleaning, integration & EDA notebooks
├── sql/                # SQL queries for analysis
├── reports/            # Power BI dashboard PDF
│
├── List of Orders.csv
├── Order Details.csv
├── Sales target.csv
├── problem statement.txt
├── README.md
└── LICENSE
```

---

## 🚀 Future Enhancements
- Drill-through analysis for underperforming categories
- Sales forecasting vs targets
- Automated data refresh
- Region-wise profitability deep dive

---

## 👤 Author
**Aditya Sharma**  
Aspiring Data Analyst | Python | SQL | Power BI
