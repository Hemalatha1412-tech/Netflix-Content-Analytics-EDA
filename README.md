# 🎬 Netflix Content Analytics — Exploratory Data Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-4c72b0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Author:** Hemalatha S &nbsp;|&nbsp; MCA · CMRIT Bengaluru &nbsp;|&nbsp; Class of 2026

</div>

---

## 📌 Project Overview

A comprehensive **Exploratory Data Analysis** on Netflix's global content library using the Kaggle Netflix dataset (`netflix_titles.csv`). This project uncovers strategic patterns in Netflix's content acquisition, genre preferences, country contributions, rating trends, and timing strategies through **10 in-depth analyses** and **10 professional visualizations**.

---

## 🎯 Key Findings

| # | Analysis | Finding |
|---|----------|---------|
| 1 | **Content Split** | ~70% Movies · ~30% TV Shows — Netflix is movie-dominant |
| 2 | **Growth Trend** | Fastest growth between 2016–2019; dipped in 2020 (COVID impact) |
| 3 | **Top Country** | United States produces the most Netflix content by far |
| 4 | **Top Genre** | International Movies & Dramas dominate the library |
| 5 | **Top Rating** | TV-MA is the most common — Netflix skews toward mature audiences |
| 6 | **Movie Duration** | Average Netflix movie runs ~100 minutes |
| 7 | **TV Show Pattern** | Majority of shows are single-season (limited series strategy) |
| 8 | **Peak Add Month** | Holiday months (Nov–Jan) see the highest content additions |
| 9 | **Correlation** | Movie type positively correlates with longer duration |
| 10 | **Content Lag** | Median ~1 year between release and Netflix addition |

---

## 🗂️ Dataset

| Property | Value |
|----------|-------|
| **Source** | [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **File** | `netflix_titles.csv` |
| **Records** | ~8,800 titles |
| **Time Span** | 2008 – 2021 |
| **Features** | 12 columns |

### 📋 Column Description

| Column | Description |
|--------|-------------|
| `show_id` | Unique ID for each title |
| `type` | Movie or TV Show |
| `title` | Name of the content |
| `director` | Director(s) |
| `cast` | Main cast members |
| `country` | Country of production |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating (TV-MA, PG, etc.) |
| `duration` | Duration in minutes / seasons |
| `listed_in` | Genre categories |
| `description` | Short synopsis |

---

## 📊 Analyses & Visualizations

### 1. 🍩 Movies vs TV Shows Distribution
- Donut chart + grouped bar chart showing the 70/30 content split

### 2. 📈 Content Added Over the Years
- Grouped bar chart (2010–2021) showing Netflix's aggressive growth and COVID-era dip

### 3. 🌍 Top Content-Producing Countries
- Horizontal bar chart — Top 12 countries, US dominance visualized

### 4. 🎭 Genre Distribution
- Top 15 genres (full library) + Genre split by Movie vs TV Show

### 5. ⭐ Content Rating Distribution
- Color-coded bar chart: Kids / Family / Teen / Mature ratings

### 6. ⏱️ Duration Analysis
- Movie duration histogram (with mean/median lines) + TV seasons bar chart

### 7. 📅 Monthly Addition Trends
- Grouped bar chart revealing Netflix's seasonal content strategy

### 8. 🎬 Top Directors & Actors
- Side-by-side horizontal bar charts — Top 10 each

### 9. 🔥 Correlation Heatmap
- Lower-triangle heatmap with 9 encoded features

### 10. 🕐 Release Year vs Year Added (Lag Analysis)
- Histogram + box plot comparing how "old" content is when Netflix acquires it

---

## 🛠️ Tech Stack

```
Python 3.10
├── pandas       — Data loading, cleaning, feature engineering
├── numpy        — Numerical operations
├── matplotlib   — Custom styled visualizations
└── seaborn      — Heatmaps and statistical plots
```

---

## 🚀 How to Run

### Step 1 — Clone the repository
```bash
git clone https://github.com/Hemalatha1412-tech/Netflix-Content-Analytics.git
cd Netflix-Content-Analytics
```

### Step 2 — Install dependencies
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 3 — Download the dataset
1. Go to [Kaggle Netflix Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
2. Download `netflix_titles.csv`
3. Place it in the project root folder

### Step 4 — Launch the notebook
```bash
jupyter notebook Netflix_Content_Analytics.ipynb
```

### Step 5 — Run all cells
Use **Kernel → Restart & Run All** to execute all 10 analyses.

---

## 📁 Project Structure

```
Netflix-Content-Analytics/
│
├── Netflix_Content_Analytics.ipynb   ← Main analysis notebook
├── netflix_titles.csv                ← Dataset (download from Kaggle)
├── README.md                         ← This file
│
└── plots/                            ← Generated visualizations
    ├── plot_01_type_distribution.png
    ├── plot_02_yearly_additions.png
    ├── plot_03_top_countries.png
    ├── plot_04_genre_distribution.png
    ├── plot_05_rating_distribution.png
    ├── plot_06_duration_analysis.png
    ├── plot_07_monthly_trends.png
    ├── plot_08_top_directors_actors.png
    ├── plot_09_correlation_heatmap.png
    └── plot_10_lag_analysis.png
```

---

## 🧹 Data Cleaning Steps

1. **Null handling** — `director`, `cast`, `country`, `rating` filled with `'Unknown'` / `'Not Rated'`
2. **Date parsing** — `date_added` converted to datetime; extracted `year_added`, `month_added`
3. **Duration parsing** — Extracted numeric values from `duration` column
4. **Feature engineering** — `primary_country`, `primary_genre`, `lag` (release → Netflix add), encoded categoricals

---

## 💡 Business Insights

- **Netflix is a movie platform first** — 70% of its library is movies, despite TV shows driving subscriptions
- **COVID-19 visibly impacted** content additions in 2020–2021
- **International expansion is real** — While the US leads, India, UK, and Japan are rapidly growing contributors
- **Mature content dominates** — TV-MA and R ratings make up the majority, signaling a clear adult-first strategy
- **Limited series are the TV strategy** — Most shows have only 1 season, pointing to a binge-and-done model
- **Content freshness matters** — Netflix typically adds content within 1–2 years of original release

---

## 👩‍💻 About the Author

**Hemalatha S**  
MCA Student · CMRIT Bengaluru · Class of 2026  
First Rank BCA Graduate · JSS College, Mysuru  

[![GitHub](https://img.shields.io/badge/GitHub-Hemalatha1412--tech-181717?style=flat&logo=github)](https://github.com/Hemalatha1412-tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/hemalatha-s)

---

<div align="center">
<sub>Built with 💜 as part of Data Science Portfolio · 2025</sub>
</div>
