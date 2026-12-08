# Project 1 — Exploratory Data Analysis of Historical Stock Market Data

🇪🇸 *Versión en español: [README_ES.md](README_ES.md)*

**Course:** BIA 240 — Data Analytics and Artificial Intelligence Project
**Program:** Diploma in Business Intelligence Analyst, Willis College
**Author:** Meryulis Zambrano
**Date:** December 2026

---

## Project Overview

This project explores a real-world dataset of daily stock prices from **1970 to 2018** to understand its structure, check its quality and identify unusual observations before any advanced analysis.

The project follows the process:

**Detect → Investigate → Document → Decide** (not *Detect → Delete*)

It is the foundation for **Project 2: Preparing Stock Data for Machine Learning**.

---

## Dataset

**Daily Historical Stock Prices (1970 – 2018)**

| File | Description | Rows | Columns |
|---|---|---|---|
| `historical_stocks.csv` | Information about each security: ticker, exchange, name, sector, industry | 6,460 (6,459 after cleaning) | 5 |
| `historical_stock_prices.csv` | Daily trading data: open, close, adj_close, low, high, volume, date | 20,973,889 | 8 |

The two datasets are connected through the `ticker` column (one-to-many relationship).

> **Note:** The dataset files are **not included** in this repository because the prices file is about 1.9 GB, larger than GitHub's file size limit. The data is available in the course Files section ("Daily Historical Stock Prices (1970 - 2018).zip").

---

## Repository Contents

| File | Description |
|---|---|
| `Project1_MeryulisZambrano.ipynb` | Jupyter Notebook with code, answers, visualizations, cleaning decisions and final summary |
| `Project1_MeryulisZambrano.pdf` | Technical report |
| `Project1_MeryulisZambrano_ES.ipynb` | Spanish version of the notebook (study version, with step-by-step explanations) |
| `README_ES.md` | Spanish version of this README |
| `README.md` | This file |

---

## Tools

- **Google Colab** (Python 3)
- **pandas**: data loading, cleaning and analysis
- **NumPy**: log transformations
- **Matplotlib**: visualizations
- **Google Drive**: storage of the large dataset

---

## How to Run

1. Upload `Daily Historical Stock Prices (1970 - 2018).zip` to your Google Drive (**My Drive**).
2. Open the notebook in Google Colab.
3. Run the first cells to mount Google Drive and unzip the data:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   !unzip "/content/drive/MyDrive/Daily Historical Stock Prices (1970 - 2018).zip" -d /content/data
   ```
4. Select **Runtime → Run all**.

Loading the prices file takes about 1 minute and uses about 1.3 GB of memory.

---

## Project Structure

| Part | Topic |
|---|---|
| 1 | Load and understand the data |
| 2 | Check data quality |
| 3 | Prepare and explore the date |
| 4 | Explore categorical data (exchanges and sectors) |
| 5 | Explore numerical data (descriptive statistics) |
| 6 | Investigate unusual values (close and adj_close) |
| 7 | Visualize the data (histograms and boxplots) |
| 8 | Explore one stock: Amazon (AMZN) |
| Extra | Monthly averages, 30-day rolling volume and closing prices by decade |
| Summary | Findings and future questions |

---

## Key Findings

**Data quality**
- No duplicate rows and no duplicate ticker + date combinations.
- 1,440 securities have no sector/industry, mostly ETFs and investment funds. They were kept, because the missing value is explained by the type of security.
- 661 price records (43 tickers) have logical inconsistencies (`high` < `low`, or `close` outside the `low`–`high` range). They were **flagged** in a new column `quality_issue`, not deleted.
- 2,682 records from tickers **AAN** and **ELJ** have impossible `adj_close` values (up to 10¹⁹). They were **flagged** in `adj_close_issue`, not deleted.
- One header row ("Symbol", "NAME", "SECTOR", "INDUSTRY") was found inside the stocks dataset and **removed**.

**Statistics and distributions**
- Prices and volume are **strongly right-skewed**: the mean closing price (76.11) is about 5 times the median (15.45).
- On a **log scale**, both close and volume show an approximately bell-shaped distribution.
- The highest closing prices (up to $1,779,750, mostly ticker **SCON** in 2000) are most likely caused by **reverse-split adjustments**, not typing errors.

**Amazon (AMZN)**
- The price grew from about $1.40 (1997) to $1,919.65 (2018), with clear drops during the dot-com crash (2000–2001) and the 2008 financial crisis.
- The highest trading volume was in 1998–1999, during the dot-com bubble.
- The only long gaps in the data match real market closures: September 11, 2001; the national day of mourning for President Gerald Ford (January 2, 2007); and Hurricane Sandy (October 2012).

---

## Future Questions

1. Does trading volume increase significantly during periods of large price movements?
2. Do different sectors show different levels of price volatility?

---

## AI Use Disclosure

AI tools (Claude) were used to support code development, code review, visualizations and report writing.
