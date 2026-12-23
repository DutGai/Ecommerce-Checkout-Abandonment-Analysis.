# Ecommerce Checkout Abandonment Analysis

An end-to-end analysis of 12,000 ecommerce checkout sessions, from inspecting and cleaning a deliberately messy raw dataset to finding where, and for which customers, checkout sessions are lost.

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook
**Data:** 12,150 raw checkout sessions (12,000 after cleaning), 1 June to 30 November 2026

> **Note:** The dataset is **synthetic**, generated for learning and practice. It does not represent any real company or transactions. Findings illustrate the analysis process.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Key Findings](#key-findings)
6. [Recommendations](#recommendations)
7. [Limitations and Assumptions](#limitations-and-assumptions)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Repository Structure](#repository-structure)

---

## Executive Summary

**70.2% of checkout sessions were abandoned** (8,428 of 12,000), and only 29.8% were completed. Abandonment is concentrated in the steps before payment: **6,695 of the 8,428 abandoned sessions never reached the payment stage**.

Mobile and Social Media traffic stand out as the weakest points. Product category and payment method matter far less.

| # | Finding |
|---|---------|
| 1 | **Overall abandonment is 70.23%**, with an average cart of $107.09. |
| 2 | **Mobile abandons 74.80%** of sessions, vs 66.00% on tablet and 62.46% on desktop. Mobile is higher in all four product categories. |
| 3 | **Social Media abandons 80.83%**, the highest of any traffic source. Email Campaign is lowest at 58.13%. |
| 4 | **Most lost sessions never reach payment.** Among sessions that did, abandonment is only 31.5% to 33.9% across payment methods. |
| 5 | **Abandoners leave quickly:** median checkout duration is 132 seconds vs 504 for completed sessions. |
| 6 | **Abandoned sessions carry higher shipping fees** (average $8.17 vs $6.35), though this is an association, not proof of cause. |
| 7 | **Category differences are small** (Beauty 71.66% to Electronics 67.35%). |

---

## Business Problem

Most checkout sessions end without an order. The business needs to know **where in the journey customers leave, and which devices, traffic sources and product categories lose the most sessions**, so that it can focus fixes where they will matter most. The analysis answers:

1. How serious is checkout abandonment overall?
2. Which devices, product categories, traffic sources and payment methods have the highest abandonment?
3. At which checkout step do sessions stop?
4. How do cart value, shipping fees and checkout duration differ between completed and abandoned sessions?
5. Which device and category combinations are the biggest problem?

---

## Dataset

| Item | Detail |
|------|--------|
| Source file | `ecommerce_checkout_data.xlsx` (sheets: `Data`, `Notes`) |
| Raw size | 12,150 rows × 16 columns |
| Clean size | 12,000 rows × 16 columns, 0 missing values |
| Unit of analysis | One checkout session (`session_id`) |
| Outcome | `is_abandoned` (1 = abandoned, 0 = completed) |
| Where they left | `furthest_step_reached` (Cart Viewed, Shipping Info, Payment Info, Order Completed) |
| Possible drivers | device, traffic source, product category, cart subtotal, shipping fee, guest checkout, payment error flag |

### Data quality issues found and fixed

| Issue | Scale | Action |
|-------|-------|--------|
| Repeated `session_id` (double-logging) | 150 (90 exact copies, 60 with timestamps a few seconds apart) | Removed, keeping the first record |
| Inconsistent `device_type` text | 18 variants | Standardised to 3 |
| Inconsistent `product_category` text | 24 variants | Standardised to 4 |
| `$` text and negative values in `cart_subtotal_usd` | column stored as text | Converted to numbers, negatives made positive |
| Impossible checkout durations (above 900 seconds) | outliers | Set to missing, then imputed |
| Completed orders marked as abandoned | 40 | Set `is_abandoned` to 0 |
| Missing `customer_id` | 5,425 (44.7%) | Labelled "Guest" |
| Missing `payment_method` | 6,774 (55.8%) | Labelled "Not Reached" |
| Missing `traffic_source` | 186 (1.5%) | Labelled "Unknown" |
| Missing `shipping_fee_usd` | 123 (1.0%) | Filled by rule (see below) |
| Missing `checkout_duration_sec` | 252 (2.1%) | Filled with the median for that checkout step |

---

## Methodology

The work follows three notebooks.

### 1. Inspect (`01_Data_Inspection_and_Understanding.ipynb`)
- Listed the workbook sheets, loaded the `Data` sheet and checked shape, data types and a preview.
- Profiled missing values (counts and percentages) per column.
- Checked duplicates two ways: exact copies (90) and repeated `session_id` (150).
- Listed unique values per categorical column to find spelling and case problems.
- Identified key variables: the outcome, where customers left, and possible reasons.

### 2. Clean (`02_Data_Cleaning_and_Preparation.ipynb`)
- Worked on a **copy**, leaving the raw data unchanged.
- **Duplicates:** removed 150 repeated sessions by `session_id`. Checking only exact copies would have missed 60 of them.
- **Text:** stripped spaces, applied title case and fixed typos (`Moblie`, `Desktp`, `Tabelt`, `Aparel`, `Beuty`, `Electronix`, `Home And Kitchen`).
- **Cart subtotal:** removed `$` text and converted to a number.
- **Logical contradictions:** completed orders marked abandoned were set to completed, trusting `furthest_step_reached`.
- **Outliers:** durations above 900 seconds were set to missing.
- **Missing values:** labelled guests, unreached payments and unknown sources. Shipping fee was set to 0 where the cart was $75 or more, and to the median paid fee otherwise. Duration was filled with the median by checkout step.
- Verified 12,000 rows, 0 missing values and unique session IDs, then saved `ecommerce_checkout_cleaned.xlsx`.

### 3. Analyse (`03_Ecommerce_Exploratory_and_Business_Analysis.ipynb`)
- Re-validated the cleaned data, then built KPIs (sessions, abandonment and completion rates, average cart, shipping fee and duration).
- Answered 11 business questions using `groupby`, `agg` and `pivot_table`, with a chart for each: donut, bar charts, count plot, box plots, histogram, heatmaps and a correlation matrix.
- Built a business-priority summary across device, category, traffic source and payment method.
- Wrote findings, recommendations and limitations.

---

## Key Findings

### 1. Overall performance
| Metric | Value |
|--------|------:|
| Total sessions | 12,000 |
| Abandoned | 8,428 (70.23%) |
| Completed | 3,572 (29.77%) |
| Average cart subtotal | $107.09 |
| Average shipping fee | $7.63 |
| Average checkout duration | 269 seconds |

### 2. Device
| Device | Sessions | Abandonment rate |
|--------|---------:|-----------------:|
| Mobile | 7,289 | 74.80% |
| Tablet | 947 | 66.00% |
| Desktop | 3,764 | 62.46% |

Mobile is higher in every category. Mobile Beauty is highest (76.76%), then Mobile Apparel (76.04%). Desktop Electronics is lowest (60.51%).

### 3. Traffic source
| Source | Sessions | Abandonment rate |
|--------|---------:|-----------------:|
| Social Media | 2,373 | 80.83% |
| Paid Ads | 2,606 | 72.06% |
| Organic Search | 3,435 | 71.30% |
| Unknown | 180 | 66.11% |
| Direct | 1,832 | 62.72% |
| Email Campaign | 1,574 | 58.13% |

### 4. Checkout step
| Furthest step | Sessions |
|---------------|---------:|
| Cart Viewed | 3,358 |
| Shipping Info | 3,337 |
| Payment Info | 1,733 |
| Order Completed | 3,572 |

6,695 sessions never reached payment, and all of them were abandoned. These are counts of the furthest step recorded, not a full funnel of unique customers.

### 5. Product category and payment method
- **Category:** Beauty 71.66%, Apparel 71.35%, Home & Kitchen 69.90%, Electronics 67.35%.
- **Payment method (sessions that reached payment):** Credit Card 33.92%, Buy Now Pay Later 31.99%, PayPal 31.58%, Digital Wallet 31.53%. "Not Reached" is not a payment method.

### 6. Cart value, duration and shipping
| Measure | Completed | Abandoned |
|---------|----------:|----------:|
| Median checkout duration | 504 s | 132 s |
| Average checkout duration | 518.91 s | 163.41 s |
| Median cart subtotal | $85.16 | $72.97 |
| Average cart subtotal | $112.57 | $104.77 |
| Average shipping fee | $6.35 | $8.17 |
| Median shipping fee | $0.00 | $6.72 |

### 7. Correlations
Checkout duration and abandonment: -0.79 (longer sessions are far more likely to be completed). Shipping fee and abandonment: +0.10 (weak). Cart subtotal and shipping fee: -0.56. Cart subtotal and abandonment: -0.04.

---

## Recommendations

1. **Improve mobile checkout:** investigate responsiveness, loading speed and ease of navigation.
2. **Review Beauty and Apparel:** investigate pricing, product descriptions and delivery costs.
3. **Improve Social Media traffic quality:** review campaigns so advertising attracts customers with genuine purchase intent.
4. **Optimise the checkout stages:** investigate why many customers fail to reach the payment stage.
5. **Review shipping charges:** consider free-shipping thresholds and transparent delivery pricing.
6. **Monitor payment performance:** investigate payment errors and compare payment methods.

---

## Limitations and Assumptions

- **Synthetic data:** results describe a generated dataset, not a real business.
- **Association, not causation:** the data is observational and cannot prove why customers abandon.
- **"Not Reached" is not a payment method.** It means the session did not reach payment, so it is excluded from payment comparisons.
- **Imputed values are estimates:** shipping fees and checkout durations were filled by rule or median. Durations above 900 seconds were treated as impossible.
- **Assumptions in cleaning:** negative cart subtotals were treated as sign errors, and `furthest_step_reached` was trusted over `is_abandoned` where they conflicted.
- **Not a full funnel:** step counts show the furthest step recorded. A real conversion funnel needs data on customers entering and leaving each stage.
- **Guest label:** 5,360 sessions have no customer ID and are labelled "Guest".

---

## Skills Demonstrated

| Area | Detail |
|------|--------|
| **Data inspection** | Workbook structure, missing-value profiling, duplicate detection two ways, unique-value checks |
| **Data cleaning** | Deduplication, text standardisation, type conversion, outlier handling, rule-based and median imputation, logical consistency checks |
| **Data analysis** | KPI design, `groupby`, `agg`, `pivot_table`, segmentation by device, source and category, correlation analysis |
| **Data visualisation** | Matplotlib, Seaborn and Plotly: donut, bar, box, histogram, count plot and heatmaps |
| **Analytical thinking** | Separating "Not Reached" from real payment methods, noting funnel limits, avoiding causal claims |
| **Data integrity** | Working on copies, documenting assumptions, validating results after cleaning |
| **Business communication** | Turning results into prioritised recommendations with clear limitations |
| **Tools** | Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Excel (openpyxl), Jupyter Notebook |


