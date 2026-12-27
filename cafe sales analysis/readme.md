# ☕ Café Sales Data Analysis Using Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-FF6F00?style=for-the-badge&logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" />
</p>

<p align="center">
  <b>End-to-End Exploratory Data Analysis (EDA), Data Cleaning, Business Analytics & Visualization</b><br/>
  <i>Red & White Skill Education — 5-Hour Practical Assessment</i>
</p>

---

## 📌 Project Overview

The **Café Sales Data Analysis** project focuses on analysing real-world café chain transaction data to uncover sales performance, top-selling products, city-wise revenue, monthly trends, customer payment preferences, and product ratings.

Using **Python, Pandas, NumPy, and Matplotlib**, the raw dataset (`520 rows × 9 columns`) is cleaned, standardized, enriched with derived features, analysed, and visualized to deliver actionable business recommendations for the café owner.

---

## 🎯 Project Objectives

- 🧹 **Clean & Standardize Data:** Remove duplicate orders, handle missing values, fix inconsistent city/text casing, and convert data types.
- 📊 **Measure Core KPIs:** Calculate Total Revenue, Total Orders, and Average Order Value (AOV).
- ☕ **Product Performance:** Identify the Top 5 items by Quantity Sold and by Total Revenue.
- 🏙️ **Regional & Category Insights:** Compare revenue across cities and product categories.
- 📅 **Trend & Behavior Analysis:** Track month-by-month sales, payment mode share, and customer ratings.
- 📈 **Data Visualization:** Build four clear, well-labelled charts using Matplotlib.
- 💡 **Business Strategy:** Translate analytical findings into practical growth recommendations.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| 🐍 **Python 3** | Core programming language |
| 🐼 **Pandas** | Data loading, cleaning, grouping & aggregation |
| 🔢 **NumPy** | Numerical operations & statistical calculations |
| 📊 **Matplotlib** | Creating bar, line, pie, and histogram charts |
| 📓 **Jupyter Notebook** | Interactive analysis & documentation |

---

## 📂 Dataset Information

- **Raw Dataset:** `cafe_sales.csv` (`520 rows × 9 columns`)
- **Cleaned Dataset:** `cafe_sales_cleaned.csv` (`500 rows × 11 columns`)

| Column | Type (Cleaned) | Description |
| :--- | :--- | :--- |
| `order_id` | `int64` | Unique order number |
| `order_date` | `datetime64[ns]` | Date of the order |
| `item_name` | `string` | Name of the café item sold |
| `category` | `string` | Product category (`Snacks`, `Coffee`, `Dessert`, `Tea`) |
| `quantity` | `int32` | Number of units sold |
| `unit_price` | `int64` | Price per unit (₹) |
| `city` | `string` | Café outlet city (`Surat`, `Ahmedabad`, `Vadodara`, `Rajkot`) |
| `payment_mode` | `string` | Method of payment (`UPI`, `Card`, `Cash`) |
| `rating` | `float64` | Customer rating (`1` to `5`) |
| `total_amount` ✨ | `int64` | Derived column: `quantity × unit_price` |
| `month` ✨ | `string` | Derived column: `YYYY-MM` extracted from `order_date` |

---

## ⚙️ Data Cleaning & Workflow

```text
Raw CSV (520 rows)
   │
   ├──► 1. Drop Duplicates ─────────► Removed 20 exact duplicate rows (500 unique orders)
   ├──► 2. Standardize Text ────────► Stripped spaces & fixed casing (e.g., "surat" → "Surat")
   ├──► 3. Fix Data Types ──────────► Converted order_date to datetime, numeric cols to int/float
   ├──► 4. Handle Missing Values ───► Median for quantity & rating | Mode for city & payment_mode
   ├──► 5. Feature Engineering ─────► Added total_amount & month columns
   │
   ▼
Cleaned CSV (500 rows, 0 nulls, 0 duplicates) ──► Analysis & Charts
```

---

## 📊 Key Analysis Results

### 💼 Executive Summary KPIs

| Metric | Result |
| :--- | :---: |
| 💰 **Total Revenue** | **₹1,71,000** |
| 🧾 **Total Orders** | **500** |
| 📈 **Average Order Value (AOV)** | **₹342.00** |
| 🏆 **Highest-Earning Category** | **Snacks (₹56,180)** |
| 🏙️ **Highest-Earning City** | **Surat (₹51,320)** |
| 💳 **Most Used Payment Mode** | **UPI (260 orders / 52.0%)** |
| ⭐ **Highest-Rated Item** | **Cold Coffee (3.74 / 5)** |
| ⚠️ **Lowest-Rated Item** | **Espresso (3.08 / 5)** |

---

### 🏆 Top 5 Items: Quantity Sold vs. Revenue

| Rank | 📦 Top 5 by Quantity | Units Sold | 💰 Top 5 by Revenue | Revenue (₹) |
| :---: | :--- | :---: | :--- | :---: |
| 1 | Green Tea | 164 | Paneer Wrap | ₹26,980 |
| 2 | Paneer Wrap | 142 | Cold Coffee | ₹24,120 |
| 3 | Brownie | 136 | Cheesecake | ₹20,020 |
| 4 | Masala Chai | 136 | Cappuccino | ₹19,520 |
| 5 | Cold Coffee | 134 | Brownie | ₹17,680 |

---

### 🏙️ City-Wise & 🍽️ Category-Wise Revenue

| City | Revenue (₹) | Category | Revenue (₹) |
| :--- | :---: | :--- | :---: |
| **Surat** | ₹51,320 | **Snacks** | ₹56,180 |
| **Ahmedabad** | ₹45,910 | **Coffee** | ₹54,200 |
| **Vadodara** | ₹38,910 | **Dessert** | ₹37,700 |
| **Rajkot** | ₹34,860 | **Tea** | ₹22,920 |

---

### 💳 Payment Mode Breakdown

| Payment Mode | Orders | Share (%) |
| :--- | :---: | :---: |
| 📱 **UPI** | 260 | 52.0% |
| 💳 **Card** | 128 | 25.6% |
| 💵 **Cash** | 112 | 22.4% |

---

## 📈 Data Visualizations

### 1️⃣ Top 5 Items by Quantity Sold
![Top 5 Items by Quantity Sold](charts/top_5_items.png)

### 2️⃣ Month-wise Sales Trend (2026)
![Month-wise Sales](charts/monthly_sales.png)

### 3️⃣ Payment Mode Distribution
![Payment Mode Distribution](charts/payment_modes.png)

### 4️⃣ Distribution of Customer Ratings
![Distribution of Customer Ratings](charts/customer_ratings.png)

---

## 💡 Key Business Insights

1. ☕ **High-Volume Tea Leader:** **Green Tea** is the most sold item (`164 units`), though lower unit pricing keeps the Tea category at ₹22,920 overall.
2. 🥪 **Snacks & Coffee Dominate Revenue:** **Snacks (₹56,180)** and **Coffee (₹54,200)** together drive **64.5%** of total café revenue, led by **Paneer Wrap (₹26,980)** and **Cold Coffee (₹24,120)**.
3. 🏙️ **Surat Leads Regional Sales:** **Surat** is the top-performing outlet with **₹51,320** (`30%` of total revenue), outperforming **Rajkot (₹34,860)** by nearly 47%.
4. 💳 **Digital-First Customers:** **UPI** is the dominant payment method (**52.0%** of orders), with digital payments (UPI + Card) accounting for **77.6%** of all transactions.
5. ⭐ **Rating Spread:** **Cold Coffee** achieves the highest customer satisfaction (**3.74/5**), whereas **Espresso** has the lowest average rating (**3.08/5**).

---

## 🚀 Actionable Suggestions for the Café Owner

1. **🎁 Launch High-Margin Combos:** Pair high-volume items like **Green Tea** and **Masala Chai** with top-earning snacks (**Paneer Wrap**, **Brownie**) to raise the Average Order Value above ₹342.
2. **⭐ Improve Quality of Low-Rated Items:** Review recipe consistency, coffee bean quality, and preparation standards for **Espresso** (3.08/5) and **Veg Sandwich** (3.19/5) based on customer feedback.
3. **📣 Off-Peak & Regional Promotions:** Introduce targeted discounts, happy-hour deals, or UPI cashback offers during slower months (**February, September, October**) and lower-revenue cities (**Rajkot, Vadodara**).

---

## ✅ Mandatory Testing Checklist

- [x] Notebook runs from start to finish without errors
- [x] No duplicate rows remain after cleaning (`0` duplicates)
- [x] Missing values are handled and documented (`0` nulls)
- [x] City names and text values are consistent
- [x] Date and numeric columns have correct data types
- [x] `total_amount` and `month` columns are accurately calculated
- [x] All business questions are answered
- [x] All four charts are generated, visible, and clearly labelled

---

## 📁 Project Structure

```text
Cafe-Sales-Data-Analysis/
│
├── 📄 cafe_sales.csv              # Original raw dataset (unchanged)
├── 📄 cafe_sales_cleaned.csv      # Cleaned & enriched dataset
├── 📓 cafe_sales_analysis.ipynb   # Complete Jupyter Notebook
├── 📄 README.md                   # Project documentation
│
└── 📂 charts/
    ├── 📊 top_5_items.png         # Bar chart: Top 5 items by quantity
    ├── 📈 monthly_sales.png       # Line chart: Monthly sales trend
    ├── 🥧 payment_modes.png       # Pie chart: Payment mode share
    └── 📉 customer_ratings.png    # Histogram: Customer rating distribution
```

---

## 💻 How to Run Locally

```bash
# 1. Clone the repository
git clone [https://github.com/your-username/Cafe-Sales-Data-Analysis.git](https://github.com/your-username/Cafe-Sales-Data-Analysis.git)

# 2. Navigate to the project directory
cd Cafe-Sales-Data-Analysis

# 3. Install dependencies
pip install pandas numpy matplotlib jupyter

# 4. Launch Jupyter Notebook
jupyter notebook
```

Open `cafe_sales_analysis.ipynb` and select **Run All Cells** to reproduce the cleaned dataset and all four charts.

---
🎥 **Demo Video:** [Watch 5–10 Min Walkthrough](https://drive.google.com/drive/folders/1AUeCw-ijpJFL5HbJymoWLWbfn3ng7mq0?usp=sharing)
---
## 👨‍💻 Author

**Yash Patel**  
🎓 B.Tech Computer Science Engineering Student  
📊 Data Analytics | Python | AI & Machine Learning  

---

## ⭐ Acknowledgement

Completed as part of the **Red & White Skill Education — 5-Hour Practical Assessment (Python, Pandas, NumPy & Matplotlib)**.

<p align="center">
  ⭐ If you found this project helpful, feel free to star the repository! ☕
</p>
