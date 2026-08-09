<div align="center">

# 🍔 Swiggy Sales Analysis
### Excel Dashboard + Python (Pandas/Plotly) Analysis of Swiggy Food Delivery Sales

![Excel](https://img.shields.io/badge/Excel-Dashboard-217346?style=for-the-badge&logo=microsoftexcel)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-DAX%20Measures-yellow?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Visualization-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

</div>

---

# 📌 Project Overview

This project analyzes Swiggy's food delivery sales performance across India — **twice, two different ways.**

1. An interactive **Excel dashboard** (Power Query + Power Pivot + DAX + PivotCharts) for executive reporting
2. A **Python notebook** (Pandas, NumPy, Matplotlib, Seaborn, Plotly) that recreates the same KPIs and charts from the same BRD, using code instead of a workbook

Both answer the same business requirements from a single BRD, giving a side-by-side look at BI-tool analysis vs. code-driven analysis on identical data.

---

# 🎯 Problem Statement

**BRD: KPI's**

- **Total Sales (₹)** — Overall revenue generated from food orders
- **Average Rating** — Customer satisfaction level across all restaurants
- **Average Order Value (₹)** — Revenue per order
- **Ratings Count** — Total number of customer reviews
- **Total Orders** — Number of food orders received

**BRD: Chart's**

- **Monthly Sales Trend** — Shows how total sales fluctuate month by month
- **Daily Sales Trend** — Highlights order and revenue variations across days of the week
- **Total Sales by Food Type (Veg vs Non-Veg)** — Compares revenue contribution by cuisine type
- **Total Sales by State (Map Visualization)** — Displays state-wise revenue distribution
- **Quarterly Performance Summary** — Combines Sales, Ratings, and Orders by Quarter
- **Top 5 Cities by Sales** — Identifies leading cities contributing the most revenue
- **Weekly Trend Analysis** — Monitors weekly fluctuations in sales to identify consistency or peak periods

---

# 🚀 Project Workflow

**Excel Track**
```
Raw Dataset → Power Query (Cleaning) → Power Pivot (Modeling) → DAX Measures → PivotTables/PivotCharts → Dashboard
```

**Python Track**
```
Raw Dataset → Pandas (Cleaning & Wrangling) → KPI Calculations → Matplotlib/Seaborn/Plotly (Charts) → Insights
```

---

# 📊 Excel Dashboard Features

- KPI cards for Total Sales, Avg Rating, Avg Order Value, Rating Count, and Total Orders, built with Power Pivot measures
- Excel Slicers for **Month**, **Category** (Desi Ghee, Chinese, Pasta, Roll, Sides, etc.), and **Restaurant Name**
- Monthly, Daily, and Weekly sales trend PivotCharts
- Donut chart comparing Veg vs Non-Veg sales share
- 3D Map / filled map visualization for state-wise sales
- Quarter-wise PivotTable combining Sales, Rating, and Orders
- Top 5 Cities by Sales bar chart

---

# 🐍 Python Analysis

A separate notebook (`Notebook/Swiggy Analysis.ipynb`) rebuilds every KPI and chart from the BRD independently in Python. [**View it live on nbviewer →**](https://nbviewer.org/github/swarparikh/Swiggy-Sales-Analysis/blob/main/Notebook/Swiggy%20Analysis.ipynb)

- Loaded and inspected the raw dataset with **Pandas** (`.info()`, `.describe()`, dtypes)
- Calculated all 5 BRD KPIs directly from the raw fields (Total Sales, Avg Rating, Avg Order Value, Rating Count, Total Orders)
- Engineered a **Veg / Non-Veg classifier** using keyword matching on dish names (`np.where` + regex over terms like chicken, egg, mutton, biryani, etc.)
- Built **Monthly** and **Daily** sales trend charts in Matplotlib
- Built **Food Type Split**, **Sales by State**, **Top 5 Cities**, and **Weekly Trend** charts in Plotly Express
- Computed a **Quarterly Performance Summary** table (Total Sales, Avg Rating, Total Orders by quarter) with Pandas `groupby`/`agg`

> **Note on Veg vs Non-Veg:** the Python notebook derives this split by matching keywords in the dish name (chicken, mutton, biryani, etc.), while the Excel dashboard reads it from a pre-existing category field — two different methods that landed on the same result: **Veg 63% / Non-Veg 37%**.

---

# 📈 Key Insights

- Total Sales reached **₹53.01M** across **197,430** total orders, with an average rating of **4.3–4.34**
- Average order value stood at **₹268.51**, backed by **5.59M** customer ratings
- **Bengaluru** led all cities with **₹5.46M+** in sales, followed by Lucknow, Hyderabad, Mumbai, and New Delhi — consistent across both the Excel and Python analyses
- Q2 recorded the highest quarterly sales, slightly ahead of Q1
- Saturday was the strongest day of the week for revenue in the Python daily-trend analysis
- Weekly sales trends show consistent performance with periodic peaks, useful for identifying high-demand periods
- Veg orders made up 63% of total sales vs 37% for Non-Veg, confirmed independently by both the Excel category field and the Python keyword-based classifier

---

# 🛠 Technologies Used

| Tool | Purpose |
|------|---------|
| Excel | Dashboard Development & Visualization |
| Power Query | Data Cleaning & Transformation |
| Power Pivot | Data Modeling & DAX Measures |
| PivotTables/PivotCharts | KPI Reporting & Interactive Visuals |
| Python | Independent KPI & Chart Analysis |
| Pandas / NumPy | Data Wrangling & Feature Engineering |
| Matplotlib / Seaborn | Static Chart Visualization |
| Plotly Express | Interactive Chart Visualization |

---

# 📂 Project Structure

```
Swiggy-Sales-Analysis/

│── Dashboard/
│     └── Dashboard.png
│
│── Analysis/
│     ├── Analysis-1.png
│     ├── Analysis-2.png
│     └── Analysis-3.png
│
│── Problem Satement/
│     ├── Problem Statement .png
│     └── PS 2.png
│
│── Notebook/
│     └── Swiggy Analysis.ipynb
│
│── Images/
│     └── (logos & icons used across the project)
│
│── Swiggy Data.xlsx
│── Swiggy Raw Data Excel.xlsx
│── README.md
```

---

# 💡 Skills Demonstrated

- Excel Dashboard Design
- Power Pivot & DAX Measures
- Power Query ETL
- PivotTable/PivotChart-based Data Modeling
- Python Data Analysis (Pandas, NumPy)
- Data Visualization (Matplotlib, Seaborn, Plotly)
- Business Requirement Gathering (BRD)
- Data Storytelling & Executive Reporting

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Translating business requirements (BRD) into KPIs and chart requirements
- Building interactive, slicer-driven Excel dashboards
- Writing DAX measures in Power Pivot for KPI cards and summary tables
- Rebuilding the same KPIs and charts in Python to compare a BI-tool workflow against a code-driven one
- Feature engineering (deriving a Veg/Non-Veg category from unstructured dish-name text)
- Communicating business insights through both executive dashboards and notebooks

---

# 👨‍💻 Author

### Swar Parikh

🎓 Master of Applied Computing

📊 Data Analyst | Business Intelligence | Python Developer

💼 IT Technical Analyst Intern @ Ornge

📍 Ontario, Canada

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

<div align="center">

**Made with ❤️ using Excel, Python & Data Analytics**

</div>