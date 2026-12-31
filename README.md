# Online Retail Data Analysis

### Exploratory Data Analysis using Python

## Project Overview

This project explores transactional data from an online retail business to identify patterns in sales performance, product behaviour, customer purchasing activity, and geographical distribution.

Using Python and exploratory data analysis techniques, the project transforms raw retail transactions into meaningful insights through data cleaning, aggregation, statistical analysis, and visualization.

## Objectives

The analysis aims to answer the following questions:

- How does revenue change over time?
- Which products generate the highest revenue?
- Which products have the highest sales quantities?
- Who are the highest-spending customers?
- How is revenue distributed across customers?
- Which countries contribute most to total sales?

## Dataset

**Online Retail Dataset – UCI Machine Learning Repository**

- Original records: 541,909
- Variables: 8
- Observation period: December 2010 – December 2011
- Main currency: GBP (£)

**Dataset source:** [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

The original dataset is not included in this repository. Please download it from the source above.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |

## Project Structure

```text
Online-Retail-Analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── 01_online_retail_analysis.ipynb
│
├── reports/
│   └── online_retail_analysis_report.pdf
│
├── images/
│   └── visualizations/
│       ├── 01_monthly_revenue.png
│       ├── 02_top_products_revenue.png
│       ├── 03_top_products_quantity.png
│       └── 04_revenue_by_country.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Methodology

The project follows these main stages:

1. **Data Inspection:** Examining the dataset structure, variables, missing values, duplicates, and numerical distributions.
2. **Data Cleaning:** Removing duplicate records, cancelled invoices, and invalid sales entries.
3. **Feature Engineering:** Creating a revenue variable from quantity and unit price.
4. **Sales Analysis:** Examining monthly revenue and overall sales performance.
5. **Product Analysis:** Comparing products by revenue and quantity sold.
6. **Customer Analysis:** Exploring customer spending and invoice frequency.
7. **Geographical Analysis:** Comparing revenue across countries.
8. **Visualization:** Presenting the main findings through charts.

## Key Findings

- Total revenue reached approximately **£10.64 million**.
- Total sales volume reached **5,572,420 units**.
- The dataset contains **19,960 completed-sales invoices** after cleaning.
- **November 2011** recorded the highest monthly revenue, approximately £1.50 million.
- The **United Kingdom** contributed approximately 84.59% of total revenue.
- Product rankings differ depending on whether performance is measured by revenue or quantity.
- The ten highest-spending identified customers accounted for approximately 17.30% of revenue attributed to identified customers.

## Visualizations

The project includes visualizations covering:

- Monthly revenue trends.
- Top products by revenue.
- Top products by quantity sold.
- Revenue distribution by country.

## Report

The complete analytical report is available in:

`reports/online_retail_analysis_report.pdf`

It provides detailed explanations of the methodology, findings, recommendations, and limitations.

## How to Run the Project


Navigate to the project directory:

```bash
cd Online-Retail-Analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Download the dataset from the UCI repository and place the dataset file in the `data/` directory.

Open the notebook:

```bash
jupyter notebook
```

## Limitations

- Some customer identifiers are missing.
- December 2011 contains incomplete monthly data.
- Certain unusual transactions require further validation.
- The analysis is descriptive and does not establish causal relationships.
- The dataset represents historical transactions from 2010–2011.

## Conclusion

This project demonstrates the application of Python-based exploratory data analysis to real-world retail transaction data.

It combines data preparation, statistical aggregation, and visualization to investigate business performance and extract meaningful patterns from transactional information.

---

**Project Category:** Data Analysis | Exploratory Data Analysis  
**Language:** Python  
**Dataset:** UCI Machine Learning Repository
