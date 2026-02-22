# 🛒 Amazon Sales Insights - Deep Dive EDA

This project presents a comprehensive Exploratory Data Analysis (EDA) of Amazon product data. The objective is to uncover business insights related to pricing strategies, customer behavior, and product performance.

---

## 🎯 Project Overview
The analysis focuses on transforming raw marketplace data into actionable insights through structured data cleaning, feature engineering, and advanced visualization techniques.

### 🛠️ Tech Stack
- **Data Handling:** Pandas, NumPy
- **Visualizations:** Matplotlib, Seaborn, Plotly
- **Environment:** VS Code (managed with `uv`)

---

## 🧹 Data Preparation
Before analysis, the dataset underwent several preprocessing steps:
- **String Manipulation:** Cleaning currency symbols (₹), commas, and percentage signs from numeric columns.
- **Type Conversion:** Converting object types into `float` for mathematical operations.
- **Feature Engineering:** - Extracted **Main** and **Sub** categories for deeper insights.
  - Generated **Synthetic Time Features** (Month, Year, Day of Week) to analyze seasonal trends.
- **Handling Missing Data:** Managed symbols like `|` in ratings and dropped incomplete records.

---

## 📊 Key Analysis Sections

### 1. 📦 Category & Product Insights
Explored which categories dominate the catalog and which products have the highest market engagement.

### 2. 📈 Time-Series & Trend Analysis
Analyzed how sales and discounts fluctuate over months and identified peak shopping days.

### 3. 💰 Pricing & Discount Dynamics
Investigated discount intensity across segments and the relationship between actual prices and discounted rates.

### 4. ⭐ Quality & Rating Analysis
Measured customer satisfaction levels and built "Market Trust" metrics based on review volume.

### 5. 🔍 Correlations & Outliers
Uncovered hidden relationships between variables and detected "Best Value" deals and price outliers.

---

## 🔎 Key Findings
- **The Discount Hook:** Higher discount percentages generally correlate with increased popularity (rating counts).
- **Quality Stability:** Customer ratings remain remarkably stable month-over-month despite changes in discounts.
- **Dominant Segments:** Electronics and Computer Accessories lead in both volume and customer interaction.
- **Value Gems:** Identified products that provide high ratings at significantly lower-than-average price points.

---

## 🚀 How to Run
1. Ensure you have the `.venv` activated.
2. Install dependencies:
   ```bash
   uv pip install pandas numpy matplotlib seaborn plotly nbformat

---

## 👨‍💻 Author

**Yousef Ahmed**  
AI & Data Professional  
3+ Years Experience in Data & Machine Learning  
Focused on delivering data-driven business insights.