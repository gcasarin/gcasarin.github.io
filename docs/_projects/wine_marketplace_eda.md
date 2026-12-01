---
layout: project
title: "EDA for a Wine Marketplace with Python"
date: 2026-12-01
excerpt: "An exploratory data analysis (EDA) on nearly 300,000 wine reviews to uncover pricing trends, top-rated regions, outliers, and value-for-money gems for a data-driven marketplace."
image: https://raw.githubusercontent.com/gcasarin/Python_Project-EDA-Wine-Marketplace/main/Resources/wine_marketplace_cover.jpg
link: https://github.com/gcasarin/Python_Project-EDA-Wine-Marketplace

badges:
  - text: "Data Analysis"
    bg: "#f20266"
    color: "#ffffff"
  - text: "Data Visualization"
    bg: "#A020F0"
    color: "#ffffff"
  - text: "Python"
    bg: "#f5dd02"
    color: "#2d3436"
---

## Project Overview
This project explores how a data-driven marketplace can better connect small local wine producers with enthusiasts worldwide by importing and analyzing two large Kaggle datasets containing roughly 300'000 wine reviews with details on variety, origin, winery, price, and tasting notes.

The main goals of this exploratory data analysis (EDA) are:
* **Identify trends:** Discover popular varieties and wineries and examine how prices behave across major wine types.
* **Evaluate quality:** Inspect high-scoring wines and compare ratings across countries, regions, and vintages.
* **Uncover hidden gems:** Surface strong quality-to-price picks, keyword-based searches (such as *"dry"*), and sommelier/taster recommendations.
* **Spot outliers:** Analyze price dispersion and high-end outliers that can skew perceived market value.

🔗 **[View Full Python Notebook on Google Colab](https://colab.research.google.com/drive/1ixCTimDgQBkPmKL_pcCdoLHYk6hYC2Bo?usp=sharing)**
{: .blue-infobox}

---

## Tools & Libraries

| Category | Language / Library |
| :--- | :--- |
| **Core Language** | Python |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn, Plotly |

---

## Data Cleaning & Manipulation

The raw data comes from two large datasets on Kaggle containing almost 300 thounsand wine enthusiast reviews.

### Data Cleaning:
* **Column Selection:** Dropped columns not useful for analysis, then aligned columns across datasets.
* **Deduplication & Merging:** Removed duplicate records within each dataset and merged unique rows into a single dataframe.
* **Feature Engineering:** Extract bottle vintage information from the `title` field to create a dedicated `Vintage` feature for time-based comparisons.

```python
# Using 'regular expression' to retrieve the vintage from 'title' feature

pattern = r'\b(19\d{2}|20\d{2})\b'

df['vintage']=df['title'].str.extract(pattern).astype('Int64')
df.head()
```
![feature engineering: column vintage extraction](https://raw.githubusercontent.com/gcasarin/Python_Project-EDA-Wine-Marketplace/main/Resources/column_vintage.png)

---

## Exploratory Data Analysis (EDA)

Preliminary numerical statistics across the combined 169,675 rows (156,836 with a recorded price) show scores (`points`) ranging from **80 to 100** (mean **88.24**, median **88.00**, standard deviation **3.15**), while prices span from **$4 to $3,300** (mean **$34.67**, median **$25.00**, IQR **$16–$40**, standard deviation **$39.93**).

### Key Insights & Questions Explored:
* **Price Skew & Outliers:** High standard deviation and a maximum price of $3,300 point to strong upper-tail outliers, whereas quartiles remain tightly clustered around everyday-to-mid-range bottles.
* **Targeted Marketplace Queries:** The analysis is structured around actionable catalog questions—top-rated wines by country, average prices for the top 10 varieties, top vintages, selectable price-to-quality picks, and description keyword filtering (e.g., *"dry"*).

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px

df1 = pd.read_csv(r"winemag-data_first150k.csv")
df2 = pd.read_csv(r"winemag-data-130k-v2.csv")

df1 = df1.drop(columns="Unnamed: 0")
df2 = df2.drop(columns=["Unnamed: 0", "taster_twitter_handle"])

df1 = df1.loc[~df1.duplicated()].reset_index(drop=True).copy()
df2 = df2[~df2.duplicated()].reset_index(drop=True).copy()

df = (
    pd.concat([df2, df1], axis=0)
    .drop_duplicates(
        subset=["variety", "points", "price", "designation", "winery", "description"]
    )
    .reset_index(drop=True)
)
```

---

## Conclusions

Combining and cleaning nearly 281,000 raw reviews into 169,675 unique entries establishes a reliable baseline for catalog curation and pricing strategy on a wine marketplace. Because price distributions are heavily right-skewed by luxury outliers while most bottles sit between $16 and $40, pairing score thresholds with price caps and description filters helps highlight high-demand categories and high-value bottles for buyers. Detailed charts and interactive explorations are included directly inside the Jupyter Notebook.

---

## Links & Resources

> <span style="font-size: 1.05rem; line-height: 1.8;">
> ▶️ **GitHub:** [Project Repo](https://github.com/gcasarin/Python_Project-EDA-Wine-Marketplace)<br>
> 📌 **Dataset:** [Link to Kaggle](https://www.kaggle.com/datasets/zynicide/wine-reviews)
> </span>
