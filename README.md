# Zomato EDA Analysis

Exploratory Data Analysis on 50,000+ Bangalore restaurants from the Zomato dataset — uncovering how cost, cuisine, location, and service options relate to customer ratings.

## Overview

This project analyzes the Zomato Bangalore restaurants dataset (51,717 records, 17 raw columns) to understand what drives customer ratings. The notebook covers data cleaning, feature engineering, and visual exploration of rating patterns across cost, location, cuisine diversity, and service options like online ordering and table booking.

## Dataset

- **Source:** Zomato Bangalore Restaurants dataset (Kaggle)
- **Size:** 51,717 rows × 17 columns
- **Key fields:** `rate`, `votes`, `location`, `rest_type`, `cuisines`, `approx_cost(for two people)`, `online_order`, `book_table`

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook (Google Colab) |

## Workflow

1. **Data Cleaning**
   - Parsed `rate` (e.g. `"4.1/5"`) into a numeric `rating` column, handling `"NEW"` and `"-"` values as missing
   - Cleaned `approx_cost(for two people)` by stripping commas and converting to numeric `cost_for_two`
   - Dropped rows with missing ratings for rating-based analysis (`df_rated`)

2. **Feature Engineering**
   - Derived `cuisine_count` (number of cuisines offered) and `primary_cuisine` (first listed cuisine) from the `cuisines` column

3. **Exploratory Data Analysis**
   - Distribution of ratings and cost-for-two across all restaurants
   - Rating comparison by `online_order` and `book_table` availability (boxplots + group means)
   - Cost vs. rating relationship (scatterplot + correlation)
   - Average rating by top 10 restaurant locations
   - Correlation heatmap across rating, votes, cost, and cuisine count

## Key Insights

- **Cost vs. Rating:** A weak positive correlation (**r ≈ 0.39**) between cost-for-two and rating — higher-priced restaurants tend to rate slightly better, but price alone doesn't drive quality.
- **Location matters:** Among the top 10 most common locations, **Koramangala 5th Block** had the highest average rating (**~4.01**), while **Bannerghatta Road** had the lowest (**~3.51**).
- **Service options:** Restaurants offering online ordering and table booking showed measurably different rating distributions compared to those that don't.
- **Rating distribution:** Restaurant ratings cluster around the 3.5–4.0 range, visualized with mean/median reference lines.

## Repository Structure

```
zomato-eda-analysis/
├── EDA_workshop.ipynb   # Main analysis notebook
└── README.md            # Project documentation
```

## Getting Started

```bash
git clone https://github.com/shashicharan203/zomato-eda-analysis.git
cd zomato-eda-analysis
pip install pandas numpy matplotlib seaborn
jupyter notebook EDA_workshop.ipynb
```

> Note: The notebook expects `zomato.csv` (from the Kaggle Zomato Bangalore Restaurants dataset) in the working directory.

## Author

**Kunku Shashi Charan**
B.Tech, Mathematics and Computing — NIT Durgapur
