# Netflix Content Strategy — Exploratory Data Analysis

An exploratory data analysis of Netflix's global content catalog, framed as a real business assignment: *if you joined Netflix's Content Strategy Analytics team as a Junior Data Analyst, what would this dataset actually tell you?*

This project treats the [Netflix Movies and TV Shows dataset (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows) not as a tutorial dataset, but as raw catalog metadata that stakeholders — content acquisition, regional strategy, and executive leadership — would ask real questions about.

## Dataset

- **Source:** Netflix Titles dataset, Kaggle
- **Size:** 8,807 titles, 12 columns (`type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`)
- **Scope:** Catalog metadata only — this dataset does **not** contain viewership, ratings, or revenue data. Every finding below is about *what's on Netflix*, not *what people watch*.

## Questions Investigated

1. **Which countries contribute the most content to Netflix's catalog?**
2. **Has Netflix shifted its content mix from Movies toward TV Shows over time?**
3. **Do certain genres disproportionately dominate specific countries' catalogs?**

## Key Findings

### 1. Content is heavily concentrated in a handful of countries
The United States and India together account for the largest share of titles in the catalog, with the U.S. alone contributing roughly 3,600+ title-country associations after correcting for co-productions (see Methodology). Countries beyond the top ~10 contribute a long tail of relatively small catalogs.

### 2. Netflix's content mix has shifted toward TV Shows since 2018
TV Shows made up roughly **23% of new titles added in 2018**, rising to roughly **30% by 2021** — a real, if modest, structural shift toward TV Shows in Netflix's acquisition strategy over that period. (Earlier years, 2013–2017, were not fully analyzed for this trend and could extend the picture further back.)

### 3. Genre concentration varies significantly by country — with a caveat
Smaller-catalog countries often show a single genre making up a large share of their titles, but this can be an artifact of small sample size rather than a real pattern (e.g. a country with 2–4 total titles). After filtering to countries with a meaningful catalog size, genre concentration is a more reliable signal — though **"International Movies" dominates as the top genre for most non-U.S. countries**, which likely reflects it being a broad catalog tag (non-English / non-domestic) rather than a true content genre, and is noted as a limitation rather than a finding.

## Methodology Notes

A few data quality decisions shaped these results and are worth being explicit about:

- **Multi-value columns:** `country` and `listed_in` (genre) both contain comma-separated multi-value strings in a single cell (e.g. `"United States, India, France"`). These were split and exploded into one row per (title, country) or (title, genre) pair before counting. **This means country- and genre-level counts represent title-associations, not unique titles** — a co-production between two countries contributes to both countries' counts, so totals will exceed the original 8,807 titles.
- **Missing values:** Missing values were filled with `"Unknown"` as a placeholder category. This is a deliberate but imperfect choice — it's most defensible for `director`/`cast`, but debatable for `country`, where it briefly appeared as a top-10 "country" in early analysis and was excluded from country-level conclusions.
- **Date parsing:** `date_added` required explicit format parsing (`%B %d, %Y`) with `errors='coerce'` to handle the `"Unknown"` placeholder values gracefully rather than crashing.
- **Small-sample filtering:** For the genre-concentration analysis, countries with very few total titles were filtered out before ranking "dominant genre," since a 50% genre share means something very different for a country with 400 titles vs. 2.

## Tools

- **Python** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Environment** — Jupyter Notebook

## Repository Structure

```
netflix-eda/
├── README.md
├── netflix_titles.csv
├── notebook.ipynb
└── images/
    ├── top_countries.png
    ├── tv_show_trend.png
    └── genre_concentration.png
```

## How to Run

```bash
git clone https://github.com/PVSSP656/netflix-content-eda.git
cd netflix-content-eda
pip install pandas numpy matplotlib seaborn
jupyter notebook kaggle_dataset_cleaned.ipynb
```

## Limitations & Next Steps

- This dataset reflects catalog composition, not audience behavior — no conclusions about popularity or viewer preference can be drawn from it.
- The "International Movies" / "International TV Shows" genre tags likely conflate genre with regional origin and would benefit from being treated separately in future iterations.
- Trend analysis currently starts around 2018 due to sparse early data; extending and validating the 2013–2017 range would strengthen the timeline finding.

---

*This project was built as a self-directed learning exercise in exploratory data analysis and analytical reasoning, working through the data quality issues, index-management bugs, and business framing that come with real (imperfect) datasets — not a polished tutorial walkthrough.*
