---
layout: project
title: "World Happiness Report: a Tableau Dashboard"
subtitle: "Interactive exploration of global well-being trends and disparities (2015–2019)"
date: 2024-01-15
image: /images/projects/world-happiness-dashboard.png
tags: [Tableau, Excel, Power Query, Data Visualization]
---

> **Live Dashboard:** Explore the interactive version on my [Tableau Public Profile](INSERISCI_LINK_TABLEAU_PUBLIC).

## Project Overview

This project is an interactive **Tableau dashboard** that visualizes data from the **World Happiness Report** spanning from **2015 to 2019**.

Its primary goal is to analyze the evolution and disparities of perceived happiness across geographical regions and countries. This exploration serves as a foundational step to investigate the impact of key socio-economic drivers—such as **economy (GDP per capita)**, **social support**, **healthy life expectancy**, **freedom to make life choices**, **absence of corruption**, and **generosity**.

---

## Data Sources

The **World Happiness Report** is an annual survey on the state of global happiness, published on the occasion of the *International Day of Happiness* (March 20). Ranking more than 150 countries, it is widely used by governments, organizations, and civil society to inform policy decisions.

* **Survey Methodology:** Scores and rankings are derived from data collected by the **Gallup World Poll**, based on respondents' evaluations of their overall quality of life.
* **Timeframe:** Annual data covering **2015–2019**.
* **Original Dataset:** Available divided by year [here](INSERISCI_LINK_DATASET_ORIGINALE).

---

## Tools & Techniques

* **Tools:**
  * **Microsoft Excel (Power Query):** Data cleaning, normalization, and schema preparation.
  * **Tableau:** Data modeling, interactive visual analytics, and dashboard design.
* **Techniques Applied:**
  * Tableau Data Modeling & Data Blending
  * Interactive Filters & Dynamic Parameters
  * Calculated Fields
  * Dashboard Actions (filter & highlight interactions)

---

## Data Cleaning and Preparation

Starting from the raw annual files, the data was cleaned and structured into two separate tables in Excel using **Power Query**:

1. **World Happiness Report:** Contains all annual metrics and happiness indicators organized by country and year.
2. **Countries & Continents:** A lookup table mapping each country to its corresponding continent, enabling regional segmentation and macro-level comparisons.

Once imported into Tableau, the two tables were connected via **Data Blending** to support cross-dimensional filtering. You can access the Tableau-ready datasets [here](INSERISCI_LINK_DATASET_PULITO).

---

## Key Dashboard Visualizations

The dashboard guides the user from a global overview down to country-level distributions through five main components:

* **Interactive Controls:** Global filters allowing users to slice the analysis by **geographical region** and **year**.
* **Choropleth Map & Ranked Table:** A color-coded world map displaying national happiness scores with custom tooltips detailing all underlying socio-economic factors, paired with a dynamic table highlighting the **Top 10** and **Bottom 10** countries.
* **Trend Analysis:** A bar chart tracking happiness score trajectories over the five-year window (2015–2019) to spotlight countries with notable improvements or declines.
* **Distribution Analysis:** A box plot illustrating the statistical spread of happiness scores across regions, highlighting medians, quartiles, and outliers.
* **Happiness Level Categorization:** A pie chart segmenting countries into three distinct happiness tiers relative to the dataset's median score.

---

## Links & References

* [Tableau Public Dashboard](INSERISCI_LINK_TABLEAU_PUBLIC)
* [GitHub Repository](INSERISCI_LINK_REPO_GITHUB)
* *Project developed as part of the Data Analytics Master — Start2Impact University*