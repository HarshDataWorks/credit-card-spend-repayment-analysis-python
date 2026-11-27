# Credit Card Customer Spend & Repayment Analysis (Python Case Study)

An exploratory data analysis of credit card customers' spending and repayment behaviour for a fictional multinational bank, built with **Python (pandas, NumPy, Matplotlib, Seaborn)** as part of my data analyst training.

The notebook cleans three related tables, answers a set of business questions about customers, cities, products and profit, produces the requested charts, and ends with a reusable function that finds the top customers per city by repayment.

> **Note on data:** the source dataset is training material and is **not included in this repository** (see [Data](#data) below). All results are saved inside the notebook's outputs, so you can read the full analysis without running it.

---

## Table of contents

- [Business problem](#business-problem)
- [Data](#data)
- [Approach](#approach)
- [Key findings](#key-findings)
- [Selected visuals](#selected-visuals)
- [The reusable function (Task 5)](#the-reusable-function-task-5)
- [Repository structure](#repository-structure)
- [How to reproduce](#how-to-reproduce)
- [Tools](#tools)
- [Author](#author)

---

## Business problem

PSPD Bank operates in more than 50 countries. Its CEO wants a clearer view of customer spending and repayment so the bank can assess risk areas (bankruptcy, fraud and collections) and respond to customers with proactive offers and service. The case asks for data cleaning rules, nine summary metrics, a city-by-product-by-year spend analysis, three comparison charts and a reusable Python function. The full brief is in [`docs/Credit_Card_Case_Study_Brief.pdf`](docs/Credit_Card_Case_Study_Brief.pdf).

## Data

The analysis uses three tables:

| File | Rows | Description |
|---|---|---|
| `Customer Acqusition.csv` | 100 | Customer details recorded at card issue: age, city, card product (Gold / Silver / Platinum), per-transaction card limit, employer and segment |
| `spend.csv` | 1,500 | Card spend records: customer, date, spend type (category) and amount |
| `Repayment.csv` | 1,500 | Card repayment records: customer, date and amount |

The records cover **January 2004 to December 2006**, 100 customers in 8 cities.

**The data files are not redistributed** because they are supplied as part of a training program. To reproduce the analysis, place your own copies in the [`data/`](data/) folder using the exact file names above (the spelling "Acqusition" matches the original file). The expected column layout is documented in [`data/README.md`](data/README.md).

## Approach

1. **Inspect and prepare:** check missing values and duplicates (none found), fix the typo `Platimum` to `Platinum` in the product column, and parse the date column.
2. **Apply the case's sanity rules (Task 1):**
   - Ages under 18 are replaced with the mean age (6 customers affected; the mean is 46).
   - Spend amounts above the card limit are replaced with 50% of the limit (607 records).
   - Repayment amounts above the limit are replaced with the limit (600 records).
3. **Merge safely:** spend and repayment are each merged with the customer table separately (1,500 rows each). Merging spend and repayment directly on customer would create a 37,284-row many-to-many join and inflate every total.
4. **Answer the business questions (Tasks 2 to 4)** with grouping, pivot tables and charts.
5. **Build the reusable function (Task 5)** with input validation.

### Analytical decisions and caveats

- **"Average monthly spend and repayment" (Q2c, Q2d)** are the average transaction amount for each calendar month, pooled across all three years. They are not averages per customer.
- **"Distinct categories" (Q2b)** is ambiguous in the brief, so the notebook reports all three possibilities: 5 customer segments, 3 card products and 15 spend types.
- **Bank profit (Q2e):** monthly profit is repayment minus spend; 2.9% interest is applied only when that figure is positive. The total interest profit across all months in the data is **998,733.65**.
- **Uneven records per month:** the data is not spread evenly across the calendar. For example, January has 349 spend records while December has only 28. The strong January-to-May peak in the seasonality chart therefore reflects both higher activity and more records in those months. Comparing average spend per record or per customer would be a sensible next step to separate the two effects.

## Key findings

| # | Question | Result |
|---|---|---|
| Q1 | Records corrected by the sanity rules | 6 ages, 607 spend records, 600 repayment records |
| Q2a | Distinct customers | 100 |
| Q2b | Distinct categories | 5 segments, 3 products, 15 spend types |
| Q2e | Total bank interest profit at 2.9% | 998,733.65 |
| Q2f | Top 5 spend types by total spend | PETRO, CAMERA, FOOD, AIR TICKET, TRAIN TICKET |
| Q2g | City with the highest spend | Cochin (45,963,513.50) |
| Q2h | Highest-spending age group | 46-55 (60,884,178.22) |
| Q2i | Top customer by repayment | A61, Cochin, Gold (10,539,142.91) |
| Q4b | Air-ticket spend by year | 2004: 4.36M, 2005: 10.55M, 2006: 5.25M |
| Q4c | Seasonality | Spend peaks from January to May for all three card products, led by Gold, and is much lower from June to October and in December (see the caveat above) |

Monthly averages (Q2c, Q2d), the monthly profit table (Q2e), the city-by-product-by-year table (Q3) and the top-10 repayment list (Q2i) are in the notebook.

## Selected visuals

**City-wise yearly spend by card product (Task 3)**

![City-wise yearly spend by product](images/city_product_yearly_spend.png)

**Monthly spend by card product, seasonality check (Task 4c)**

![Monthly spend by card product](images/monthly_product_seasonality.png)

## The reusable function (Task 5)

`top_10_customers_repayment(product, time_period)` returns the top 10 customers in **each city** by total repayment for a chosen card product and time period.

```python
top_10_customers_repayment('Platinum', 'yearly')   # repayment per year, top 10 per city
top_10_customers_repayment('Gold', 'monthly')      # repayment per calendar month, top 10 per city
```

- `product` accepts Gold, Silver or Platinum (case-insensitive).
- `time_period` accepts yearly or monthly.
- Any other input raises a clear error message rather than returning a wrong result.

## Repository structure

```
credit-card-spend-repayment-analysis-python/
├── Credit_Card_Data_Analysis.ipynb   # Full analysis: code, outputs and written observations
├── README.md                         # Project overview (this file)
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Keeps the dataset files out of version control
├── data/
│   └── README.md                     # Where to put the data files and what columns they need
├── docs/
│   └── Credit_Card_Case_Study_Brief.pdf   # Case study brief (scenario, data and tasks)
└── images/                           # Charts used in this README
```

## How to reproduce

1. **Get the code.** Clone the repository (GitHub Desktop or `git clone`) or download it with the green **Code** button on GitHub, then open a terminal inside the project folder.
2. **Add the data.** Copy `Customer Acqusition.csv`, `spend.csv` and `Repayment.csv` into the `data/` folder. These files are git-ignored, so they will never be committed by accident.
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Open the notebook**
   ```bash
   jupyter notebook Credit_Card_Data_Analysis.ipynb
   ```
   Then run all cells (*Kernel > Restart & Run All*).

The notebook was developed with Python 3.12.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Author

**Harsh Kumar Sharma**
Data analyst (Certified Data Analyst program graduate).
