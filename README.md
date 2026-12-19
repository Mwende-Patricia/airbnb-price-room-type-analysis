# Airbnb Pricing Across Room Types: A Within-City Statistical Analysis

Data Science track, AnalystLab Africa Experience Lab Internship (Week 1).

## Purpose
How does advertised Airbnb listing price vary across room types within individual cities?
Supporting questions: [list yours].

## Data
Supplied by AnalystLab Africa: Listings.csv (279,712 rows), Reviews.csv (5,373,143 rows) and two data dictionaries.
Not included in this repo (size and distribution restrictions). Place the files in `data/raw/` to reproduce.

## Methods
Python, pandas, Polars, NumPy, SciPy, Matplotlib, Seaborn, Jupyter. Kruskal-Wallis and Dunn tests, Spearman correlation, effect sizes.

## How to reproduce
1. `pip install -r requirements.txt`
2. Put the four data files in `data/raw/`
3. Run the notebook top to bottom

## Key decisions and assumptions
- 113 listings with price = 0 excluded
- Prices analysed within each city only (no currency field)
- [extreme price rule], [chosen cities and why]

## Limitations
Advertised prices, not revenue; no occupancy data; reviews show activity, not satisfaction; associations, not causation. [add the rest]

Author: Patricia Mwende Mutuku
