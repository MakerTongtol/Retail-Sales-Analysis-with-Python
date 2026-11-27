# Kakuma Fresh Mart: Sales Analysis

**A data analysis project using Python and pandas to explore, clean and analyse retail sales data from three branches, turning raw transactions into clear staffing and stock recommendations.**

![Python](https://img.shields.io/badge/Python-3.14-blue)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626)

---

## Executive Summary

Kakuma Fresh Mart operates three branches (Kakuma Town, Lodwar and Kitale). This project analysed **three weeks of sales (1 to 21 October 2026)** to show where revenue comes from and when the business sells most.

The raw file contained duplicates, inconsistent labels, mixed date formats and missing values. After cleaning, the analysis produced **net revenue of KES 949,214** and four main conclusions:

- **Kakuma Town earns about 40% of revenue** because it records more sales, not because customers spend more per sale.
- **Revenue is concentrated:** 5 of 19 products generate **54%** of revenue, and Grains, Cooking and Dairy make up **72%**.
- **Loyalty and payments show no difference:** returning and new customers spend about the same, and payment habits are alike across branches.
- **Weekends are the peak:** weekend days earn about **41% more** than weekdays, in every branch.

**Bottom line:** no branch is weak. Sales depend on a few products and on the weekend, so staffing and stock should follow those.

## Business Problems

Management needs to plan staffing and stock with evidence. The analysis answers four questions:

1. **Branches:** Which branch brings in the most revenue, and is it because customers spend more or because there are more sales?
2. **Products:** Which categories and products drive revenue?
3. **Customers:** Do returning customers spend differently from other shoppers, and how do customers pay?
4. **Timing:** When does the business sell most?

## Dataset

| Item | Detail |
|---|---|
| Source | `kakuma_fresh_mart_sales.csv` |
| Period | 1 to 21 October 2026 |
| Raw size | 2,509 rows, 9 columns |
| Clean size | 2,467 rows, 13 columns |
| Scope | 3 branches, 19 products, 6 categories |

**Raw columns:** `receipt`, `date`, `branch`, `product`, `category`, `qty`, `price`, `payment`, `customer`
**Added in cleaning:** `imputed_price`, `is_return`, `unusual_qty`, `new_customer`
**Added in analysis:** `revenue` (`qty` x `price`)

> Each row is a sales line (an item sold on a receipt), not a distinct shopper or visit.

## Methodology

The work follows three stages, each in its own notebook.

```
Raw CSV  →  1. Explore  →  2. Clean  →  Clean CSV  →  3. Analyse  →  Insights
```

### 1. Explore (`Exploring_Data_with_pandas.ipynb`)
Inspected shape, data types, missing values, duplicates, summary statistics and category labels. This surfaced 30 duplicates, 12 missing quantities, 44 missing prices, 61 missing payments, text-typed prices (including `TBC`), two date formats (199 slash dates), and inconsistent spellings.

### 2. Clean (`Cleaning_Data_with_Pandas.ipynb`)

| Issue | Action |
|---|---|
| 30 duplicate rows | Removed |
| Branch in 9 spellings and cases | Standardised to 3 branches |
| Category in 18 case variants | Standardised to 6 categories |
| `mpesa`, `Mpesa`, `M-PESA` | Standardised to `M-Pesa` |
| 61 missing payment methods | Labelled `Unknown` |
| Two date formats | Parsed both into one datetime column |
| 12 missing quantities | Rows dropped |
| Text prices, `TBC` and zero prices | Converted to numeric; invalid values treated as missing |
| Missing prices | Filled with the product median and flagged in `imputed_price` |
| Negative quantities | Flagged as `is_return` |
| Quantities of 999, 500 and 250 | Flagged as `unusual_qty` |
| Blank customer IDs | Flagged as `new_customer` |

**Principle:** flag unusual records instead of silently deleting them, so every decision stays visible and reversible.

### 3. Analyse (`Analysing_Data_with_pandas.ipynb`)
Calculated `revenue`, excluded the three extreme quantities, then used `groupby`, `agg`, `crosstab` and `pivot_table` to compare branches, products, categories, customer types, payment methods and weekdays against weekends.

## Findings

**Net revenue: KES 949,214**

### 1. Branch performance
Kakuma Town earns about 40% of revenue through volume. Its average value per line is the lowest of the three.

| Branch | Revenue (KES) | Sales lines | Avg per line (KES) |
|---|---:|---:|---:|
| Kakuma Town | 375,795 | 1,000 | 376 |
| Lodwar | 287,493 | 727 | 395 |
| Kitale | 285,926 | 737 | 388 |

### 2. Products and categories
- Top 5 products by revenue (54% of total): **Eggs** (141,984), **Cooking oil** (127,392), **Rice** (93,931), **Wheat flour** (80,237), **Detergent** (73,359).
- Category share: Grains 25.2%, Cooking 24.5%, Dairy 22.6%, Household 10.9%, Drinks 10.3%, Produce 6.5%.
- **Revenue is not volume:** Eggs earn about 15% of revenue but rank tenth by units sold, while Water sells the most units.

### 3. Customers and payments
- Average spend per line: **returning KES 386** vs **new KES 384** (medians 250 vs 260). Practically the same.
- Cash (42 to 46%) and M-Pesa (40 to 45%) lead in every branch.

### 4. Timing
- Average daily revenue: weekend **KES 57,141** vs weekday **KES 40,425**.
- Saturday (about KES 56,000) and Sunday (about KES 58,000) are the strongest days.
- Weekend lift by branch: Kakuma Town **38%**, Kitale **42%**, Lodwar **45%**.

## Recommendations

1. Schedule more staff and keep stock full for **Saturday and Sunday** at all branches.
2. Keep **Eggs, Cooking oil, Rice, Wheat flour and Detergent** in stock and well displayed.
3. Judge products by **revenue, not units sold alone**.

## Limitations

- **Three weeks only:** seasonal products may be missed, and each weekday appears just three times, so differences between individual weekdays are weak evidence.
- **To confirm:** slash dates were read as day first, and the three extreme quantities were excluded.
- **Imputed prices** assume stable pricing for each product.
- **Not covered:** customer counts and visits, because the file records items sold.

## Skills

| Area | Demonstrated |
|---|---|
| **Python / pandas** | `read_csv`, `groupby`, `agg`, `crosstab`, `pivot_table`, `to_datetime`, `fillna`, `transform` |
| **Data exploration** | `info()`, `describe()`, `isna()`, `duplicated()`, `value_counts()` |
| **Data cleaning** | Deduplication, text standardisation, multi-format date parsing, type conversion, median imputation, outlier flagging |
| **Analysis** | Revenue and share-of-total calculations, branch and product comparison, weekday versus weekend analysis |
| **Business thinking** | Separating revenue from volume, stating caveats, turning findings into actions |
| **Communication** | Writing insight summaries and an executive slide deck |
| **Tools** | Jupyter Notebook, Git and GitHub |


Run the notebooks in order: **Exploring → Cleaning → Analysing**. The cleaning notebook writes the clean CSV that the analysis notebook reads. Notebooks load from `datasets/`, so run them from the project root or adjust the paths.

## Author

**MAKER**
Aspiring Data Analyst | Student, AReL Data Science & ML Program

- GitHub: [your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)
- Email: your.email@example.com
