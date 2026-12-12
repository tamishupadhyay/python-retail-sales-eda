# Retail Sales Analysis: Python Exploratory Data Analysis

*Objective: analyse customer demographics and sales to identify the most valuable customer segments, states and product categories.*

This project cleans and explores about 11,200 retail transactions using Python (Pandas, Matplotlib, Seaborn). It answers 15 business questions on customer demographics, geography and product performance, and ends with key insights and recommendations.

\---

## Key Findings

1. **Female customers are the main driver of transaction volume.** Women made 7,836 transactions (69.7%) and men made 3,407 (30.3%). Women generated ₹7.45 Cr (70.0% of revenue) and men ₹3.19 Cr (30.0%).
2. **Women buy more often, not more expensively.** Women's average transaction (₹9,501) is only 1.4% higher than men's (₹9,371). Women's higher total revenue comes from buying more often, not from spending more per purchase.
3. **The 26–35 age group leads.** It makes 40.4% of transactions and generates ₹4.26 Cr (40.0%) of revenue. Customers aged 18–45 produce 77% of total revenue.
4. **Women aged 26–35 are the most valuable segment.** They account for 3,267 transactions, 29% of all transactions.
5. **Sales are concentrated geographically.** Uttar Pradesh, Maharashtra, Karnataka, Delhi and Madhya Pradesh (5 of 16 states) account for 60% of all orders and 63.1% of total revenue. Uttar Pradesh contributes ₹1.94 Cr (18.2%).
6. **No product category dominates.** Beauty generates the most revenue (₹2.25 Cr, 21.1%) and Health the least (₹2.05 Cr, 19.3%). All categories sit within about 2 percentage points of each other.
7. **Women lead in every category.** Women account for 69–71% of transactions in every category, including Electronics (69.7%) and Sports (68.6%).
8. **The top 5 professions make up over half of sales.** IT Sector, Healthcare, Aviation, Banking and Govt account for 56% of transactions and 56.2% of revenue. These are salaried, white-collar jobs, which suggests the customer base is mainly urban working professionals.
9. **No single product drives sales.** The top 10 products account for only 3.2% of all orders across 2,350 products.

\---

## Key Insights \& Recommendations

1. **Core customer:** women aged 26–35, working in IT, Healthcare or Aviation. This segment should be the main focus of marketing spend.
2. **Geographic focus:** 5 states produce 63% of revenue. Prioritise them for promotions and stock.
3. **Purchase frequency, not basket size, is the growth lever.** Spend per transaction is flat across gender, age and category, so loyalty programmes and repeat-purchase offers will grow revenue more than upselling.
4. **A balanced category mix:** every category contributes 19–21% of revenue, so no single product line dominates. Since demand is spread evenly, cross-category offers (e.g., a discount on Health products after a Beauty purchase) could encourage repeat purchases.
5. **Male customers:** growth among male customers would come from increasing how often they buy, not the size of their purchases.

\---

## Headline Numbers

|Metric|Value|
|-|-|
|Transactions (after cleaning)|11,243|
|Total revenue|₹10.6 Cr|
|Total orders|39,357|
|Median transaction amount|₹8,109|
|Transaction amount range|₹188 – ₹29,350|
|States|16|
|Product categories|5|
|Products|2,350|

\---

## Tools

* **Python 3**
* **Pandas** for data cleaning and aggregation
* **Matplotlib and Seaborn** for visualisation
* **Jupyter Notebook**

\---

## Dataset

* **Source:** Synthetic Data downloaded from GitHub.
* **Size:** 11,257 rows × 13 columns (raw); 11,243 rows × 12 columns after cleaning
* **Columns:** `User\_ID`, `Cust\_name`, `Product\_ID`, `Age`, `Age Group`, `Gender`, `State`, `Zone`, `Zipcode`, `Profession`, `Product\_Category`, `Orders`, `Amount`

\---

## Approach

1. **Load and inspect:** read the CSV, then check data types and null counts.
2. **Clean:** fix the data-quality issues listed below.
3. **Explore:** answer 15 business questions with grouped aggregations and charts.
4. **Interpret:** write an observation for each question.
5. **Recommend:** combine the findings into key insights and recommendations.

### Data-quality fixes

|Issue|Rows affected|Fix|
|-|-|-|
|`Zipcode` column completely empty|All rows|Dropped the column|
|Completely blank rows|12|Dropped with `dropna(how='all')`|
|Duplicate rows|2|Dropped with `drop\_duplicates()`|
|Inconsistent gender labels (`Female` vs `M`)|All male rows|Standardised `M` to `Male`|

### Python skills demonstrated

Data cleaning with Pandas (`dropna`, `drop\_duplicates`, `replace`), aggregation with `groupby`, `value\_counts` and `describe`, sorting and ranking for top-N analysis, and visualisation with Seaborn (`countplot`, `barplot`, `hue` for segment comparisons) and Matplotlib (pie charts, custom figure sizes, bar labels).

\---

## Analysis Questions

1. How many transactions have been made by male and female customers respectively?
2. What is the percentage of female and male transactions in our dataframe?
3. How much sales amount has been generated from each gender?
4. What is the average transaction amount for women and men?
5. Which age group of customers makes the most transactions?
6. Which gender in each age group makes the most transactions?
7. Which age group generates the most sales amount? Which generates the least?
8. What are the top 5 states which have ordered the most items?
9. What are the top 5 states that have generated the highest sales amount?
10. Which product category has seen the most transactions?
11. Which product category has generated the highest sales amount?
12. What are our product category transactions based on the gender of the customers?
13. Customers of which profession make the most transactions?
14. Which professions generate the most sales amount?
15. What are the top 10 most ordered products?

Each question is answered in the notebook with code, a chart and a written observation.

\---

## Repository Structure

```
├── python\_retail\_sales\_eda.ipynb   # Full analysis: cleaning, EDA, observations, recommendations
├── Sales\_Data.csv                  # Raw dataset
└── README.md
```

\---

## How to Reproduce

1. Clone the repository:

```
   git clone https://github.com/tamishupadhyay/python-retail-sales-eda.git
   ```

2. Install the dependencies:

```
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Open `python\_retail\_sales\_eda.ipynb` in Jupyter and run **Kernel → Restart \& Run All**.

\---

## Limitations

* **Since the data is synthetic.** User\_IDs and Product\_IDs are inconsistent across rows; for example, the same Product\_ID appears under several categories. Findings at the segment level are reliable, but findings about individual customers or products are not.

\---

## Author

**Tamish Upadhyay** · [LinkedIn](https://www.linkedin.com/in/tamish-upadhyay-901095141/) · [tamishupadhyay@gmail.com](mailto:tamishupadhyay@gmail.com)

### See Also

* [Olist E-commerce Analysis: SQL Cleaning, Analysis \& Power BI Dashboard](https://github.com/tamishupadhyay/olist-sql-powerbi)
* [Vendor Performance Analysis: Supply Chain Dashboard in Excel](https://github.com/tamishupadhyay/vendor-performance-excel)

