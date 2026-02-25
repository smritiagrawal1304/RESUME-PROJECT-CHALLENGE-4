# 💻 SQL Business Insights Project  
## 📦 Consumer Goods Domain | Atliq Hardwares Case Study

---

## 📌 Project Overview

This project analyzes business performance for **Atliq Hardwares**, a leading computer hardware manufacturer operating across APAC, EU, NA, and LATAM.

The objective was to solve 10 executive-level ad-hoc business requests using SQL and translate raw transactional data into actionable business insights.

This project demonstrates strong SQL querying, analytical thinking, and business problem-solving capability.

---

## 🏢 About Atliq Hardwares

- Leading computer hardware manufacturer (India + Global presence)
- Operates across APAC, EU, NA, and LATAM
- Sales Channels: Retailers, Direct, Distributors
- Platforms: E-Commerce & Brick-and-Mortar
- Fiscal Year: September – August

---

## 🎯 Business Objective

Management required:

- Real-time performance visibility
- Product and segment growth tracking
- Channel-wise revenue contribution analysis
- Cost structure transparency
- Customer discount analysis
- Sales trend monitoring

Goal: Enable data-driven strategic decision-making through structured SQL analysis.

---

# 🗄 Database Schema

The project uses the `gdb023 (atliq_hardware_db)` database consisting of 6 key tables:

### 1️⃣ dim_customer
Contains customer-level data:
- customer_code
- customer
- platform (Brick & Mortar / E-Commerce)
- channel (Retailer / Direct / Distributor)
- market
- region (APAC, EU, NA, LATAM)
- sub_zone

### 2️⃣ dim_product
Contains product-level data:
- product_code
- division (P & A, N & S, PC)
- segment (Notebook, Accessories, Networking, etc.)
- category
- product
- variant

### 3️⃣ fact_gross_price
- product_code
- fiscal_year
- gross_price

### 4️⃣ fact_manufacturing_cost
- product_code
- cost_year
- manufacturing_cost

### 5️⃣ fact_pre_invoice_deductions
- customer_code
- fiscal_year
- pre_invoice_discount_pct

### 6️⃣ fact_sales_monthly
- date
- product_code
- customer_code
- sold_quantity
- fiscal_year

---

# 📊 Key Business Requests Solved

## ✅ 1. Market Presence Analysis
Identified markets where "Atliq Exclusive" operates in APAC region.

---

## ✅ 2. Unique Product Growth Analysis
Calculated percentage increase in unique products from 2020 to 2021.

**Insight:**  
The company experienced significant product expansion in 2021, indicating portfolio growth.

---

## ✅ 3. Segment-wise Product Distribution
Identified product count by segment and ranked them.

**Insight:**  
- Notebooks had the highest product count.  
- Networking had the lowest.  
- Notebooks, Accessories, and Peripherals contributed ~83% of total unique products.

---

## ✅ 4. Segment Growth Comparison (YoY)
Analyzed which segment had the largest increase in unique products.

**Insight:**  
Accessories showed the highest growth, followed by Notebook and Peripherals.

---

## ✅ 5. Manufacturing Cost Extremes
Identified products with highest and lowest manufacturing cost.

**Business Value:**  
Supports margin optimization and cost control strategies.

---

## ✅ 6. High Discount Customers (India, FY2021)
Retrieved top 5 customers receiving highest pre-invoice discounts.

**Insight:**  
Helps evaluate discount dependency and pricing strategy effectiveness.

---

## ✅ 7. Monthly Gross Sales Trend (Atliq Exclusive)
Generated month-wise gross sales report.

**Insight:**  
Significant drop observed during March FY2020 due to COVID-19 impact, followed by gradual recovery.

---

## ✅ 8. Quarterly Sales Volume Analysis (2020)
Identified quarter with maximum total sold quantity.

**Insight:**  
Quarter 1 recorded highest sales; sharp decline observed in Q3 due to pandemic-driven manufacturing slowdown.

---

## ✅ 9. Channel Revenue Contribution (FY2021)
Determined which channel generated maximum gross sales.

**Insight:**  
Retailers contributed over 70% of gross sales, indicating strong offline channel dominance.

---

## ✅ 10. Top Products by Division (FY2021)
Identified top 3 products in each division based on sold quantity.

**Insight:**  
Pen Drives, Mouse, and Laptops were top-performing products.

---

# 🚀 Business Impact Delivered

- Enabled data-backed channel investment decisions
- Highlighted high-growth product segments for expansion
- Identified cost extremes for margin optimization
- Evaluated discount-heavy customers for pricing review
- Provided executive-ready insights from raw transactional data
- Demonstrated structured analytical approach to solve business problems

---

# 🛠 Technical Skills Demonstrated

- Advanced SQL (JOIN, CTE, GROUP BY, Aggregations)
- Window Functions
- Subqueries
- Business KPI Calculation
- Data Cleaning & Filtering
- Time-based Analysis (YoY, Monthly, Quarterly)
- Analytical Storytelling through Data

---

# 🧠 Analytical Competencies

- Business Problem Translation into SQL Logic
- Revenue & Profitability Analysis
- Channel & Segment Performance Evaluation
- Cost Structure Diagnostics
- Growth & Trend Analysis
- Executive-Level Insight Communication

---

# 📌 Tools Used

- MySQL
- SQL Workbench
- Excel (for visualization support)

---

# 🏆 Why This Project Matters

This project showcases the ability to:

- Convert ambiguous business questions into structured SQL solutions
- Extract insights from multi-table relational databases
- Analyze growth, cost, and performance trends
- Support strategic business decisions using data

---

## 👩‍💻 Author
Smriti Agrawal   
