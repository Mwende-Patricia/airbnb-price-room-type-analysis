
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


## Key Findings

### 1. Room type is associated with advertised prices

Kruskal-Wallis tests found statistically significant differences in advertised prices across room types in all three cities (p < 0.001).

The effect was large in New York (ε² = 0.41) and Sydney (ε² = 0.43), but smaller in Paris (ε² = 0.08). Dunn post-hoc comparisons confirmed differences between most room-type pairs.

### 2. Accommodation capacity is positively associated with price

Spearman correlation results showed a positive association between accommodation capacity and advertised price across all three cities:

- New York: ρ = 0.55
- Paris: ρ = 0.53
- Sydney: ρ = 0.68

Listings accommodating more guests generally had higher advertised prices.

### 3. Bedrooms are positively associated with price

The number of bedrooms was also positively associated with advertised price:

- New York: ρ = 0.45
- Paris: ρ = 0.48
- Sydney: ρ = 0.65

The strongest association was observed in Sydney.

### 4. Review activity has a weak relationship with review scores

Review count had a weak negative association with listing review scores (ρ = -0.123, p < 0.001).

Although statistically significant, the relationship was small and does not establish that increased review activity leads to lower ratings.

### 5. Findings were robust to extreme prices

Removing the top 1% of advertised prices in each city did not materially change the results. The effect sizes remained approximately 0.42 in New York, 0.08 in Paris and 0.43 in Sydney.

This suggests that the observed room-type differences were not driven solely by extreme listings.

## Key decisions and assumptions
- **Invalid prices:** 113 listings with a price of zero were excluded.
- **Currency:** Prices were analysed within each city because the dataset did not contain a currency field. No direct cross-city price comparisons were made.
- **Extreme prices:** Extreme values were retained in the primary analysis because they could not be verified as errors. A sensitivity check excluding the top 1% of prices in each city produced essentially unchanged statistical conclusions.
- **City selection:** Paris, New York and Sydney were selected because they had the three largest listing samples in the dataset and sufficient observations across all four room types to support within-city statistical comparisons.

## Limitations
Advertised prices, not revenue; no occupancy data; reviews show activity, not satisfaction; associations, not causation.

## How to reproduce
1. `pip install -r requirements.txt`
2. Put the four data files in `data/raw/`
3. Run the notebook top to bottom

Author: Patricia Mwende Mutuku
