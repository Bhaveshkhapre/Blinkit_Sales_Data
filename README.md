# 🛒 Blinkit Grocery Sales Data Analysis

_Analyzing grocery sales, outlet performance, and product trends using SQL, Python, and Power BI._

---

## 📌 Table of Contents
- Overview
- Business Problem
- Dataset
- Tools & Technologies
- Project Structure
- Data Cleaning & Preparation
- Exploratory Data Analysis (EDA)
- Research Questions & Key Findings
- Dashboard
- How to Run This Project
- Final Recommendations
- Author & Contact

---

## 📖 Overview
This project focuses on **Blinkit Grocery Sales Data**, aiming to uncover insights on sales performance, outlet contribution, and product demand. 
A full data pipeline was designed using SQL for querying, Python for preprocessing/analysis, and Power BI for interactive dashboards.

---

## ❓ Business Problem
Retail businesses face challenges in **pricing, promotions, and inventory allocation**. This project helps answer:

- Which outlets contribute the most to revenue?
- What product categories drive maximum sales and profit?
- Are there underperforming outlets that need attention?
- Which items are best suited for promotions or bulk stocking?
- How does sales distribution vary across outlet types and sizes?

---

## 📂 Dataset
- File: `BlinkIT_Grocery_Data.csv`
- **Key Columns**:
  - Item_Identifier, Item_Type, Item_MRP, Item_Weight
  - Outlet_Identifier, Outlet_Size, Outlet_Type, Outlet_Location_Type
  - Sales, Profit, Purchase_Price, Item_Visibility

---

## 🛠 Tools & Technologies
- SQL – Data queries, aggregations, ranking
- Python – Pandas, NumPy, Matplotlib, Seaborn
- Power BI – Interactive dashboards
- GitHub – Version control and portfolio hosting

---

## 📂 Project Structure
```
blinkit-sales-analysis/
│
├── README.md                  # Project documentation with business problem, methodology & insights
│
├── Data/                      # Dataset folder
│   └── BlinkIT_Grocery_Data.csv       # Raw Blinkit grocery sales dataset
│
├── Scripts/                   # SQL scripts used for analysis
│   ├── sales_performance.sql          # Outlet-wise & product-wise sales analysis
```

## 🧹 Data Cleaning & Preparation
- Removed records with missing weights or sales = 0
- Standardized Outlet_Size categories (Small, Medium, High)
- Imputed missing values using mean/median for numerical features
- Created calculated fields for Profit Margin, Sales Rank, and Outlet Contribution

---

## 🔍 Exploratory Data Analysis (EDA)
**Key Observations:**
- Outlets with higher visibility → higher sales
- Supermarket Type 1 dominates sales share
- Top 5 outlets contribute ~60% of total revenue
- Packaged Foods & Dairy → highest selling product categories
- Price sensitivity observed: Mid-range MRP items sell the most

---

## 📊 Research Questions & Key Findings
1. **Best-Selling Products** → Dairy, Fruits, Snack Foods
2. **Top Outlets** → Tier 3 cities show higher sales growth potential
3. **Sales vs MRP** → Mid-priced items (₹100–₹200) dominate purchases
4. **Profit Contribution** → High margins from packaged products
5. **Sales Inequality** → Top 10 items contribute ~45% of sales

---

## 📈 Dashboard
Power BI Dashboard includes:
- Sales performance by Outlet & Item Type
- Profitability by Product Category
- Heatmap of Sales vs Outlet Location
- Trend analysis for MRP vs Sales

---

## ▶️ How to Run This Project
1. Clone the repository:
```bash
git clone https://github.com/yourusername/blinkit-sales-analysis.git
```
2. Run SQL scripts from `Scripts/` folder for data summary
3. Use Python notebooks for EDA & analysis
4. Open Power BI Dashboard: `blinkit_dashboard.pbix`

---

## ✅ Final Recommendations
- Focus marketing on mid-priced products
- Boost stock for high-demand categories like Dairy & Snacks
- Invest in Tier 3 outlets with growing sales
- Reduce dependency on top outlets by diversifying sales channels
- Identify & promote slow-moving products strategically

---

## 👤 Author & Contact
**Bhavesh Khapre**  
Data Analyst | SQL | Power BI | Python  
📧 Email: your.email@example.com  
🔗 [LinkedIn](https://www.linkedin.com/in/)  
🔗 [GitHub](https://github.com/Bhaveshkhapre)
