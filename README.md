# E-Commerce Sales Analysis Using Python

**Company:** ShopKart India | **Data:** 2024 orders | **Tools:** Pandas, NumPy, Matplotlib, Seaborn, Plotly

A data analysis project that cleans a raw e-commerce orders file and answers practical business questions: what sells, where, when, and how customers pay. It ends with key insights, recommendations and a conclusion.

---

## Project Files

| File | Description |
|------|-------------|
| `project.ipynb` | Main notebook: data cleaning, feature engineering, analysis, charts, key insights, recommendations and conclusion |
| `ShopKart_Sales_Analysis_Report.pdf` | 7-page report summarising the method, charts, insights and recommendations |
| `README.md` | This file |
| `raw_ecommerce_data.csv` | Input data (3,090 rows, 17 columns). Place it in the same folder as the notebook |
| `clean_data.csv`, `final.csv` | Created by the notebook: cleaned data, and cleaned data with the new columns |

---

## Dataset

The raw file has 3,090 orders with these columns: `order_id`, `order_date`, `customer_id`, `customer_age`, `gender`, `city`, `product`, `category`, `unit_price`, `quantity`, `discount_pct`, `payment_method`, `order_status`, `rating`, `state`, `delivery_days`, `total_amount`.

It covers 10 cities in 8 states, 18 products in 5 categories (Electronics, Fashion, Home & Kitchen, Beauty, Stationery), and two order statuses (Delivered, Returned).

---

## Workflow

1. **Data collection:** load the raw CSV with Pandas.
2. **Data cleaning**
   - Dropped rows with missing values (3,090 → 2,422).
   - Standardised gender, city (including Bangalore → Bengaluru), category and payment method text.
   - Removed impossible ages (100+) and zero or negative quantities.
   - Replaced discounts above 50% with the average discount; replaced delivery days above 30 with the median.
   - Converted `unit_price` (text with "Rs.") to numbers, and parsed order dates in two different formats.
   - Recalculated `total_amount` = unit price × quantity × (1 − discount ÷ 100).
   - Final dataset: **2,391 orders** (2,153 delivered, 238 returned).
3. **Feature engineering:** month, year, quarter, day name, month name and age group (18–25, 26–35, 36–45, 46–65).
4. **Exploratory analysis (EDA):**
   - KPIs
   - Revenue by category
   - Top 10 products
   - Payment methods
   - Order status
   - Age group and ratings
   - Revenue by city and state
   - Monthly trend
   - Interactive city map, state map and 3D monthly chart (Plotly)
5. **Key insights, recommendations and conclusion** (last sections of the notebook).

Revenue figures count **delivered orders only**.

---

## Key Findings

- Total revenue: **₹50.01 lakh**; average order value **₹2,323**; 1,024 unique customers; average rating **3.84 / 5**.
- **Electronics, Fashion and Home & Kitchen** bring in 88.4% of revenue; Stationery only 2.2%.
- **Smartwatch, Mixer Grinder and Running Shoes** are the top products (about 36% of revenue together).
- **October alone gives 20.1%** of annual revenue (about 2.9x a normal month); October + November give 30.7%.
- **Maharashtra** is the top state (33.7%), **Mumbai** the top city; Nagpur and Rajasthan are lowest.
- **UPI** is the most used payment method (40.9% of orders).
- About **1 in 10 orders (9.95%) is returned**.
- Customers aged **26–45** place 69% of delivered orders.

## Main Recommendations

1. Plan stock, delivery and marketing early for the October–November festive peak.
2. Protect the top categories and hero products; try product bundles.
3. Run planned offers to lift the quiet months and soften the December drop.
4. Review the Stationery and Beauty range.
5. Keep strong cities strong and run city-specific campaigns in the lower-revenue cities.
6. Keep checkout UPI-first.
7. Investigate and reduce returns by product and city.
8. Focus on the 26–45 age group and test offers for 46–65.
9. Improve delivery times to raise the average rating above 4.

See the notebook or the PDF report for the full list.

---

## How to Run

1. Install Python and the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly requests geopy nbformat jupyter
   ```
   The notebook was run with a recent Pandas version (3.x) on Python 3.14.
2. Put `raw_ecommerce_data.csv` in the same folder as `project.ipynb`.
3. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook project.ipynb
   ```
4. Run all cells from top to bottom.

**Note:** the city map cells look up city locations through the free OpenStreetMap geocoder (`geopy`), and the state map downloads an India GeoJSON file from GitHub, so those cells need an internet connection.

---

## Limitations

- The data covers a single year, so the festive-season pattern cannot be confirmed across years.
- Rows with missing values were dropped, so results reflect the cleaned dataset.
- Revenue counts delivered orders only, and returns are analysed only as an overall rate.
