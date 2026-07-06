# Movie Recommendation System


## Project Objective

The objective of this project is to recommend movies that are similar to the movie selected by the user.

The recommendation is based on movie content such as overview, genres, keywords, cast and director.

---

## Dataset

TMDB 5000 Movie Dataset
https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

Files Used

- tmdb_5000_movies.csv
- tmdb_5000_credits.csv

Total Movies : 4803

---

## Technologies Used

- Python
- Pandas
- Streamlit
- Scikit-Learn

---

## Features

- Select any movie
- Get Top 5 similar movies
- Uses TF-IDF
- Uses Cosine Similarity

---

## Project Files

- app.py
- recommendation_system.py
- tmdb_5000_movies.csv
- tmdb_5000_credits.csv
- requirements.txt

---

## How to Run

Install libraries

```bash
pip install -r requirements.txt
```

Run Streamlit

```bash
streamlit run app.py
```

---

## What I Learned

In this assignment I learned how recommendation systems work.

I understood how TF-IDF converts text into numbers and how cosine similarity compares two movies.

I also learned how to build a simple Streamlit application.

---

## Challenges

Initially I was confused about how to combine information from two datasets.

After merging the datasets and creating a single tags column, it became easier to generate recommendations.

---

## Conclusion

This project helped me understand the complete workflow of a content-based movie recommendation system.