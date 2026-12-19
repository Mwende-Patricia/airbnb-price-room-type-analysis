
# Airbnb Pricing Across Room Types: A Within-City Statistical Analysis

A data analysis project investigating how Airbnb listing prices vary across room types in New York, Paris and Sydney.

The analysis uses statistical testing, exploratory data analysis and data visualization to examine pricing patterns, listing characteristics and the relationship between accommodation capacity and advertised prices.

## Table of Contents
- [Project Overview](#project-overview)
- [Data](#data)
- [Methods and Tools](#methods-and-tools)
- [Visualizations](#visualizations)
- [How to Reproduce](#how-to-reproduce)
- [Key Decisions and Assumptions](#key-decisions-and-assumptions)
- [Limitations](#limitations)

## Project Overview
**Research Question:** How does advertised Airbnb listing price vary across room types within individual cities?

This project explores:
- Price differences between room types within each city.
- The distribution of Airbnb listings across room types.
- The relationship between accommodation capacity and advertised price.
- Review scores and their relationship with listing characteristics.

The analysis focuses on within-city comparisons rather than direct price comparisons between cities.

## Data
Supplied by AnalystLab Africa: Listings.csv (279,712 rows), Reviews.csv (5,373,143 rows) and two data dictionaries.
Not included in this repo (size and distribution restrictions). Place the files in `data/raw/` to reproduce.

## Methods and Tools
Python, pandas, Polars, NumPy, SciPy, Matplotlib, Seaborn, Jupyter. Kruskal-Wallis and Dunn tests, Spearman correlation, effect sizes.

## Visualizations

### 1. Log Airbnb Prices by City
![Log Price by City](Figures/figures/01_log_price_by_city.png)

### 2. Price Distribution by Room Type – New York
![New York Price Distribution](Figures/figures/02_boxplot_NewYork.png)

### 3. Price Distribution by Room Type – Paris
![Paris Price Distribution](Figures/figures/02_boxplot_Paris.png)

### 4. Price Distribution by Room Type – Sydney
![Sydney Price Distribution](Figures/figures/02_boxplot_Sydney.png)

### 5. Room Type Distribution
![Room Type Counts](Figures/figures/03_room_type_counts.png)

### 6. Accommodation Capacity vs Price
![Capacity vs Price](Figures/figures/04_capacity_vs_price.png)

### 7. Review Scores
![Review Scores](Figures/figures/05_review_scores.png)

## How to reproduce
1. `pip install -r requirements.txt`
2. Put the four data files in `data/raw/`
3. Run the notebook top to bottom


## Key decisions and assumptions
- **Invalid prices:** 113 listings with a price of zero were excluded.
- **Currency:** Prices were analysed within each city because the dataset did not contain a currency field. No direct cross-city price comparisons were made.
- **Extreme prices:** Extreme values were retained in the primary analysis because they could not be verified as errors. A sensitivity check excluding the top 1% of prices in each city produced essentially unchanged statistical conclusions.
- **City selection:** Paris, New York and Sydney were selected because they had the three largest listing samples in the dataset and sufficient observations across all four room types to support within-city statistical comparisons.

## Limitations
Advertised prices, not revenue; no occupancy data; reviews show activity, not satisfaction; associations, not causation.

Author: Patricia Mwende Mutuku
