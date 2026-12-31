# Online Retail Data Analysis
### Sales Performance, Customer Behaviour & Geographical Insights

An exploratory data analysis (EDA) project using the UCI Online Retail dataset to investigate sales performance, product demand, customer purchasing behaviour, and geographical revenue distribution.

## Business Question

How can an online retailer use historical transaction data to understand sales performance, customer behaviour, and product demand?

## Key Findings

- **Total revenue:** £10,642,110.80
- **Units sold:** 5,572,420
- **Invoices:** 19,960
- **Identified customers:** 4,338
- **Average invoice value:** £533.17
- **Top 10 customers' revenue contribution:** 17.30%
- **United Kingdom revenue share:** 84.59%
- **Highest-revenue month:** November 2011, at approximately £1.50 million

### Product observations

- `WHITE HANGING HEART T-LIGHT HOLDER` generated £104,284.24 across 2,189 invoices.
- `MEDIUM CERAMIC TOP STORAGE JAR` recorded 78,033 units sold.
- `PAPER CRAFT, LITTLE BIRDIE` recorded 80,995 units but appeared in only one invoice. This unusual record should be validated before drawing conclusions.
- The initial revenue ranking includes postage and administrative entries, so these should be separated from physical merchandise in a refined product analysis.

### Customer observations

The ten highest-spending customers contributed approximately 17.30% of total customer revenue. Purchasing patterns varied: some customers purchased frequently, while others generated substantial revenue through only a few invoices.

### Geographical observations

The United Kingdom generated £9,001,744.09, representing 84.59% of total revenue. The Netherlands and EIRE showed high revenue relative to their very small customer counts; these results should be interpreted cautiously.

## Dataset

- **Name:** Online Retail
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Dataset ID:** 352
- **Original records:** 541,909
- **Variables:** 8
- **Period:** December 2010 – December 2011
- **Currency:** British Pound Sterling (£)

The original dataset is not included in this repository. Download it directly from the UCI source above.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology

1. Inspect the dataset structure, data types, missing values, duplicates, and unusual values.
2. Remove duplicate records and convert columns to appropriate data types.
3. Identify cancellation records and non-standard transactions.
4. Create a sales subset for standard sales analysis by excluding cancellation invoices and rows with non-positive quantity or unit price.
5. Calculate revenue as `Quantity × UnitPrice`.
6. Conduct exploratory analysis across sales over time, products, customers, and countries.
7. Interpret findings and identify business implications.

Customer records with missing `CustomerID` are retained for general sales analysis but excluded from customer-level analysis.

## Repository Structure

```text
Online-Retail-Analysis/
├── notebooks/
│   └── online_retail_analysis.ipynb
├── reports/
│   └── final_report.pdf
├── images/
│   └── visualizations/
├── README.md
└── requirements.txt
```

Add your completed notebook, exported report, and chart images to the folders shown above.

## Limitations & Notes

- The dataset covers a limited historical period and does not establish current market conditions.
- December 2011 is incomplete, so its revenue should not be compared directly with full months.
- Some records contain unusual quantities or descriptions and require validation.
- Customer-level analysis excludes transactions without a `CustomerID`.
- Postage and administrative entries appear in the initial product ranking and should be filtered out for a merchandise-only ranking.
- Markets with very few identified customers can show unusually high average revenue per customer; this should not be treated as proof of broad market demand.
- The `PAPER CRAFT, LITTLE BIRDIE` record has an unusually large quantity associated with one invoice and needs investigation.

## Conclusion

The analysis shows strong sales concentration in the United Kingdom, a broad customer base, and meaningful differences between product volume and product revenue. It also highlights why customer frequency, invoice value, and data quality matter when interpreting retail performance.

The results provide a starting point for further work in customer segmentation, product analysis, and international market evaluation.

## Author

Add your name and portfolio links here.

---

**Data source:** [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
