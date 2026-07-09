![Netflix EDA Banner](images/banner.png)

# CodeAlpha_Netflix_EDA

Exploratory Data Analysis of Netflix's movies & TV shows catalog — completed as Task 2 of the CodeAlpha Data Analytics Internship.

![Python](https://img.shields.io/badge/Python-3.12-E50914?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-141414?style=flat-square&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-E50914?style=flat-square)

## Problem Statement

Rather than treating this as an open-ended "explore the dataset" exercise, the analysis is framed around five concrete questions about how Netflix's content library is structured and how it has evolved:

1. Has Netflix shifted its focus from Movies to TV Shows over time?
2. Which countries produce the most content, and how concentrated is that production?
3. What does the genre distribution look like, and does it differ between Movies and TV Shows?
4. What does the ratings distribution look like — and is it statistically different between Movies and TV Shows?
5. Is there a seasonal pattern to when content is added to the platform?

## Dataset

- **Source:** [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) (Shivam Bansal, Kaggle)
- **Size:** 7,787 titles, 12 columns (`type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`)
- **Coverage:** Titles available on Netflix as of 2019–2020

## Approach

- **Anomaly & quality checks:** duplicate detection, `release_year` range check, duration outlier detection, and inconsistent-category detection (e.g., `NR` vs `UR` ratings) — run *before* cleaning decisions are made.
- **Cleaning:** handled missing values in `director`, `cast`, `country` (filled as "Unknown" rather than dropped, to avoid discarding ~30% of rows), parsed `date_added` into a proper datetime, extracted `year_added`/`month_added`, split multi-value `country`/`listed_in` fields into primary categories, and separated `duration` into a numeric value + unit.
- **Analysis:** trend analysis over time, top-N breakdowns by country and genre, and a **chi-square test of independence** to formally verify whether content rating is associated with content type (rather than relying on visual inspection alone).
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

## Key Findings

| Question | Finding |
|---|---|
| Anomalies & data quality | No duplicate rows/titles. `release_year` spans 1925–2021. Movie durations have extreme outliers (1–312 min). `rating` has redundant `NR`/`UR` categories. |
| Movies vs TV Shows over time | Movies dominate the overall catalog (5,377 vs 2,410), but TV Shows' share of newly-added content has risen steadily year over year. |
| Top countries | The top 3 countries (US, India, UK) account for **60.6%** of all titles with a known country of origin — production is highly concentrated. |
| Genre distribution | International Movies and Dramas lead overall. Some genres are almost exclusively tied to one content type (e.g., Kids' TV, Documentaries). |
| Ratings by type | Confirmed statistically significant (χ² = 930.13, p ≈ 1.7e-190): TV Shows skew more toward mature ratings (TV-MA, TV-14) than Movies. |
| Seasonality | Additions are fairly steady year-round with a mild uptick in Q4 — no extreme seasonal concentration. |

## Visuals

<table>
<tr>
<td><img src="images/movies_vs_tvshows_over_time.png" width="400"/></td>
<td><img src="images/top10_countries.png" width="400"/></td>
</tr>
<tr>
<td><img src="images/genre_by_type.png" width="400"/></td>
<td><img src="images/ratings_distribution.png" width="400"/></td>
</tr>
</table>

All charts are saved in [`images/`](images/), including the two above plus top genres, the missing-value map, and monthly additions.

## Repository Structure

```
CodeAlpha_Netflix_EDA/
├── data/
│   └── netflix_titles.csv
├── notebook/
│   └── netflix_eda.ipynb
├── images/
│   └── (banner + 7 chart PNGs)
└── README.md
```

## Limitations

- `date_added` coverage thins toward the most recent years in the dataset, so the most recent year's figures are directional rather than exact.
- Country and genre are multi-label fields; this analysis uses the first-listed value as the primary category for aggregation, a simplification for readability.

---
*Part of the CodeAlpha Data Analytics Internship — Task 2: Exploratory Data Analysis*
