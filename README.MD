# CSE241 IMDb Top 250 Project

This project collects and analyzes historical IMDb Top 250 movie data.
It builds a dataset of rankings, ratings, vote counts, movie
metadata, descriptions, and archived snapshot dates from 2005 to 2025.

https://github.com/user-attachments/assets/54b0bf68-e77b-4242-b689-a4bf1cd5a848


## What It Does

1. Retrieves archived IMDb Top 250 pages through Tor
2. Parses movie ranks, titles, ratings, vote counts, and IMDb IDs
3. Downloads archived title descriptions and ratings
4. Combines snapshots into CSV datasets
5. Joins descriptions with ranking and ratings data
6. Provides exploratory analysis in `imdb_stay_leave_risers_fallers.ipynb` and `imdb_genres_analysis.ipynb`

# Repository Content

We have few categories of files, such as for `parsing`, `processing`, `visualization`, and just `static data`.

### Scrapers
- `scraper.ipynb` - scrapes archived Top 250 pages
- `scrape_imdb_descriptions.ipynb` - scrapes IMDb descriptions
- `imdb_ratings_scraper.ipynb` - collects IMDb rating responses

### Scraped Data Parsing And Processing From HTML
- `parse_top250_html.py` - parses Top 250 HTML snapshots and creates merged ranking data
- `parse_imdb_ratings.ipynb` - parses and processes collected rating data
- `parse_imdb_descriptions.ipynb` - parses and processes collected movie descriptions
- `join_movie_descriptions.py` - joins descriptions into the merged datasets

### Scraped Data
- `2005_top_250/` through `2025_top_250/` - scraped Top 250 HTML
- `descriptions/` - movie description htmls
- `ratings/` - rating htmls

### Processed Data
- `imdb_top_250_merged.csv` - all ranking snapshots combined
- `imdb_ratings.csv` - movie-level ratings data
- `imdb_descriptions.csv` - movie-level description data
- `imdb_ratings_with_descriptions.csv` - ratings joined with descriptions
- `imdb_top_250_with_descriptions.csv` - rankings joined with descriptions

### Operational Data For Scraping
- `imdb_ids_with_titles.csv` - IMDb IDs mapped to movie titles
- `ratings_capture_dates.csv` - dates associated with captured ratings

### Analysis
- `data_overview.ipynb` - initial data overview and analysis
- `imdb_genres_analysis.ipynb` - genre-based analysis
- `imdb_stay_leave_risers_fallers.ipynb` - analysis of movies entering, leaving, rising, and falling in the rankings
- `Code_Racing_BarChart.ipynb` - racing bar chart visualization of ranking changes
- `posters/` - downloaded poster images for bar charts



## Group Project by:

AUA students Artem Akopian and Suren Poghosyan

The data gathered and the analysis are for educational purposes only. We are not responsible for abusive usage of this content.
