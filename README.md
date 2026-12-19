# Airbnb Pricing Across Room Types: A Within-City Statistical Analysis

## Purpose
How does advertised Airbnb listing price vary across room types within individual cities?

## Data
Supplied by AnalystLab Africa: Listings.csv (279,712 rows), Reviews.csv (5,373,143 rows) and two data dictionaries.
Not included in this repo (size and distribution restrictions). Place the files in `data/raw/` to reproduce.

## Methods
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
- 113 listings with price = 0 excluded
- Prices analysed within each city only (no currency field)
- [extreme price rule], [chosen cities and why]

## Limitations
Advertised prices, not revenue; no occupancy data; reviews show activity, not satisfaction; associations, not causation.

Author: Patricia Mwende Mutuku
