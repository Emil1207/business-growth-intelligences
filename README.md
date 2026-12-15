# Business Growth Intelligence: End-to-End Sales, Customer & Profitability Analytics

An end-to-end **Business Intelligence & Data Analytics portfolio project** demonstrating how to diagnose margin erosion, identify loss-making products, segment customers using RFM analysis, and translate raw retail transaction data into executive strategy using **Python, SQL, and Power BI**.

> *Note: This is an independent portfolio project built on the publicly available Sample Superstore dataset (no private client data or credentials are included).*

---

## 1. Business Problem
A growing multi-category retail/e-commerce business is experiencing rising revenue alongside unpredictable profit margins. Management faces five core challenges:
- Inconsistent profit margins despite top-line growth.
- No visibility into which products drive profit vs. which high-volume SKUs lose money.
- Declining new-customer acquisition and unmonitored retention behavior.
- Regional performance disparities without clear root-cause diagnosis.
- Lack of a centralized BI dashboard for executive decision-making.

---

## 2. Project Objectives
- Quantify overall sales, profit, AOV, and YoY growth (`2015–2018`).
- Identify "silent profit killers" (high-sales, negative-profit products and sub-categories).
- Measure the exact impact of discounting on profit margins.
- Segment customers via **RFM (Recency, Frequency, Monetary)** analysis and track cohort retention.
- Deliver a 16-query SQL analytical layer, a 5-page Power BI dashboard blueprint, and a prioritized executive action plan.

---

## 3. Technology Stack
- **Python (`pandas`, `numpy`):** Data auditing, cleaning, deduplication, and feature engineering.
- **Visualization (`matplotlib`, `seaborn`):** Publication-ready exploratory charts.
- **SQL (`SQLite`):** 16 analytical queries using CTEs, `LAG()` & `NTILE()` window functions, `LEFT JOIN`s, and `CASE` statements.
- **Power BI:** 5-page interactive dashboard blueprint, Star Schema data model, DAX measures, and custom JSON theme.
- **Documentation:** Business Requirements Document (BRD), Data Quality Report, and Executive Summary.

---

## 4. Dataset Source & Licensing
- **Dataset:** Public *Sample Superstore* Retail/E-Commerce Benchmark Dataset (`data/raw/Sample_Superstore.csv`, `10,800` raw rows).
- **Usage:** Publicly available educational/benchmark dataset; all derived metrics (`Cost`, `Profit Margin`, `Unit Price`, `Shipping Days`, `Discount Band`) are explicitly separated from original fields (`Sales`, `Profit`, `Discount`, `Quantity`).

---

## 5. Methodology & Repository Structure
```text
business-growth-intelligence/
├── data/
│   ├── raw/                        # Original untouched CSV (Sample_Superstore.csv)
│   └── processed/                  # Cleaned Orders (9,993 rows), People, Returns & superstore.db
├── notebooks/
│   ├── 01_data_understanding.ipynb # Data audit, missingness, duplicates & outlier check
│   ├── 02_data_cleaning.ipynb      # Splitting stacked tables, type fixes & feature engineering
│   └── 03_exploratory_analysis.ipynb
├── sql/
│   ├── sales_analysis.sql          # Q1–Q6: KPIs, MoM growth, quarters, regions, categories
│   ├── customer_analysis.sql       # Q7–Q11: Top 10 VIPs, repeat rate, RFM, new vs. returning
│   └── profitability_analysis.sql  # Q12–Q16: Margins, loss-making SKUs, discount & return joins
├── dashboard/
│   ├── executive_theme.json        # Power BI JSON theme
│   └── powerbi_implementation_guide.md
├── reports/
│   ├── business_requirements_document.md
│   ├── data_quality_report.md
│   ├── business_insights_and_recommendations.md
│   └── executive_summary.md
├── visuals/                        # EDA charts & Power BI dashboard screenshots
├── README.md
└── requirements.txt
```

---

## 6. Key Findings
- **Overall Performance:** `$2,296,919.49` Revenue | `$286,409.08` Profit (`12.47%` Margin) | `5,009` Orders | `$458.56` AOV.
- **The Discount Cliff:** `0%` discount orders earn **`29.51%` margin** (`+$320,987.60`), whereas `>30%` discount orders lose **`-$125,006.78`** (**`-48.16%` margin**).
- **Category & Product Trap:** `Furniture` generates `32.3%` of revenue (`$741,718.42`) but only **`2.49%` margin** (`$18,463.33`), dragged down by `Tables` (`-$17,725.48`), `Bookcases` (`-$3,472.56`), and `25` high-revenue (`>$5K`) loss-making SKUs.
- **Regional Root Causes:** `Central` has the lowest margin (`7.92%`) due to `24.04%` average discounting (2.2× `West`'s `10.93%`), while `West` leads in margin (`14.94%`) but has an **`11.73%` return rate**.
- **Customer & Acquisition Alert:** `Champions` (`203`) and `Loyal Customers` (`206`) drive `75.4%` of revenue, while new customer acquisition dropped from `595` (`2015`) to **`11` (`2018`)**.

---

## 7. Visual Previews
| Monthly Revenue vs. Profit | Sub-Category Profitability |
| :---: | :---: |
| ![Monthly Trend](visuals/01_monthly_revenue_profit_trend.png) | ![Sub-Category Profit](visuals/02_subcategory_profitability.png) |

| Discount Impact on Margin | Regional Performance |
| :---: | :---: |
| ![Discount Impact](visuals/05_discount_impact_margin.png) | ![Regional Performance](visuals/04_regional_performance.png) |

---

## 8. Business Recommendations (Prioritized)
1. **Immediate (0–30 Days):** Cap discounts at `25–30%` with executive approval above; freeze promos on `Tables`, `Bookcases`, and top 25 loss-making SKUs; deploy the Power BI dashboard.
2. **Short-Term (1–3 Months):** Audit `Central` discounting; investigate `West`'s `11.73%` return rate; launch RFM win-back campaigns for `177` At-Risk customers.
3. **Long-Term (3–12 Months):** Align sales commissions to Gross Profit; rebuild top-of-funnel customer acquisition; track `Marketing Spend` and `Sales Channel` in the warehouse.

---

## 9. How to Reproduce This Analysis
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run notebooks in order
#    notebooks/01_data_understanding.ipynb
#    notebooks/02_data_cleaning.ipynb
#    notebooks/03_exploratory_analysis.ipynb

# 3. Query SQLite database (data/processed/superstore.db)
#    using sql/sales_analysis.sql, customer_analysis.sql, profitability_analysis.sql

# 4. Build Power BI Dashboard
#    Follow dashboard/powerbi_implementation_guide.md and import dashboard/executive_theme.json
```

---

## 10. Project Limitations
- `Marketing Spend`, `Customer Acquisition Cost (CAC)`, and explicit `Sales Channel` (Web/Mobile/Store) are not present in the public dataset and are documented as limitations rather than fabricated.
- `Cost` is derived as `Sales - Profit`.
- All customer retention and lifetime revenue figures are bounded by the `2015–2018` observation window.
