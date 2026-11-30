---
layout: project
title: "Mapping Global Happiness with Tableau"
date: 2026-06-05
excerpt: "An interactive Tableau dashboard analyzing the evolution and disparities of perceived happiness across more than 150 countries from 2015 to 2019."
image: https://raw.githubusercontent.com/gcasarin/Tableau_Project-World-Happiness-Report/main/Resources/happiness_report_image.jpg
link: https://public.tableau.com/app/profile/gabriele.casarin/viz/WorldHappinessReport_17508864371150/Dashboard1
badges:
  - text: "Data Visualization"
    bg: "#A020F0"
    color: "#ffffff"
  - text: "Tableau"
    bg: "#f56b02"
    color: "#ffffff"
  - text: "Excel"
    bg: "#107C41"
    color: "#ffffff"
---

## Project Overview
This project delivers an interactive Business Intelligence dashboard built in Tableau that visualizes data from the **World Happiness Report** spanning from **2015 to 2019**.

Its primary goal is to analyze the evolution and disparities of perceived happiness across geographical regions and individual nations. This exploration serves as a foundational step to investigate the impact of key socio-economic drivers:
1. **Economic & Social Factors:** GDP per capita and social support networks.
2. **Health & Personal Freedom:** Healthy life expectancy and freedom to make life choices.
3. **Governance & Community:** Absence of corruption and generosity across populations.

♾️ **[Explore Dashboard Live on Tableau Public](https://public.tableau.com/app/profile/gabriele.casarin/viz/WorldHappinessReport_17508864371150/Dashboard1)**
{: .blue-infobox}

![Dashboard with fiters in action](https://github.com/gcasarin/Tableau_Project-World-Happiness-Report/blob/main/Resources/filters_in_action.gif)
---

## Tools & Techniques

| Category | Technology / Method |
| :--- | :--- |
| **BI & Visualization** | Tableau |
| **Data Preparation** | Microsoft Excel (Power Query) |
| **Data Modeling** | Data Blending (Multi-table integration) |
| **Core Techniques** | Calculated Fields, Parameters, Dynamic Filters, Dashboard Actions |

---

## Data Sources and Preparation

The **World Happiness Report** is an annual global survey published on the occasion of the *International Day of Happiness* (March 20), ranking more than 150 countries based on life quality evaluations collected by the **Gallup World Poll**.

Starting from the raw annual datasets (2015–2019), data cleaning and preparation were performed in **Excel using Power Query**, structuring the information into two dedicated tables:
- **World Happiness Report:** Contains all annual happiness scores, rankings, and contributing socio-economic metrics organized by country and year.
- **Countries & Continents:** A lookup table mapping each country to its corresponding continent, enabling macro-regional segmentation.

Once imported into Tableau, the two tables were connected via **Data Blending** to support cross-dimensional filtering across geographical hierarchies.

---

## Dashboard Visual Components & Analysis Results

The dashboard guides users from a global geographical overview down to country-level distributions through five interactive visual modules:

### Key Visual Components:
- **Interactive Controls:** Global filters allowing users to dynamically slice the analysis by **geographical region** and **year**.
- **Choropleth Map & Ranked Table:** A color-coded world map displaying national happiness scores, enriched with detailed tooltips showing all underlying socio-economic factors for each country. Below the map, a dynamic table highlights the **Top 10** and **Bottom 10** countries in terms of happiness.
- **Trend Analysis:** A bar chart illustrating happiness score trajectories over the five-year period (2015–2019), enabling users to spot countries with significant improvements or declines.
- **Distribution Analysis:** A box plot visualizing the statistical distribution of happiness scores across regions, highlighting medians, quartiles, and outliers.
- **Happiness Level Categorization:** A pie chart segmenting countries into three distinct happiness tiers based on the dataset's overall median score.

![Dashboard in action with country selection](https://github.com/gcasarin/Tableau_Project-World-Happiness-Report/blob/main/Resources/country_selection.gif)

---

## Conclusions

This Tableau project demonstrates how structured data preparation and intuitive visual analytics can turn multi-year global survey data into clear, actionable insights. By combining geographical mapping, historical trends, and statistical distribution analysis, the dashboard provides an accessible framework for policymakers, researchers, and anyone interested in understanding the dynamics of global well-being.

---

## Links & Resources

> <span style="font-size: 1.05rem; line-height: 1.8;">
> ▶️ **Tableau Public:** [View Live Dashboard](https://public.tableau.com/app/profile/gabriele.casarin/viz/WorldHappinessReport_17508864371150/Dashboard1)<br>
> 📌 **GitHub Repository:** [Project Source](https://github.com/gcasarin/Tableau_Project-World-Happiness-Report/tree/main)<br>
> 📂 **Datasets:** [Original Dataset](https://github.com/gcasarin/Tableau_Project-World-Happiness-Report/tree/main/Dataset/Raw%20Data) • [Tableau-Ready Dataset](https://github.com/gcasarin/Tableau_Project-World-Happiness-Report/tree/main/Dataset/Data%20Cleaned)<br>
> </span>
