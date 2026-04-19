# 🎬 Movie Hit Prediction & EDA

A data science project that analyses 5000 movies from the TMDB dataset to uncover insights about what makes a movie successful — and predicts whether a movie will be a **Hit or Flop** using Machine Learning.

---

## Overview

This project performs a full exploratory data analysis (EDA) on the TMDB 5000 Movies dataset, followed by building a classification model to predict box office success. It was built as part of my Data Science specialization in B.E. Information Technology.

---

## Dataset

- **Source:** [TMDB 5000 Movie Dataset — Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)
- **Size:** 4,803 movies after cleaning
- **Features used:** Budget, Revenue, Popularity, Runtime, Genres, Release Year, Vote Average

---

## Key Findings

- Movies with a budget above $100M have a significantly higher chance of being profitable
- **Drama, Comedy, and Action** are the three most common genres in the dataset
- Average movie ratings have stayed consistently between 6.0 and 6.5 from 2000 to 2016
- There is a positive correlation between budget and revenue, but high budget alone does not guarantee a hit
- Only ~40% of movies in the dataset qualify as a "Hit" (revenue > 2x budget)

---

## Visualizations

| Chart | Description |
|-------|-------------|
| Bar Chart | Top 10 highest revenue movies |
| Histogram | Distribution of movie ratings |
| Scatter Plot | Budget vs Revenue relationship |
| Bar Chart | Most common movie genres |
| Line Chart | Average rating by release year (2000–2016) |

---

## ML Model — Hit or Flop Predictor

- **Algorithm:** Random Forest Classifier
- **Target:** HIT if revenue > budget × 2, else FLOP
- **Train/Test Split:** 80% / 20%
- **Accuracy:** ~68.52%
- **Top Features:** Popularity, Budget, Runtime

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data cleaning & manipulation |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Machine learning model |
| Google Colab | Development environment |

---

## How to Run

1. Clone this repository
   ```
   git clone https://github.com/HouseOfDeath/movie-hit-prediction.git
   ```
2. Open the `.ipynb` file in [Google Colab](https://colab.research.google.com) or Jupyter Notebook
3. Upload `tmdb_5000_movies.csv` to your Colab session
4. Run all cells in order

---

## Project Structure

```
movie-hit-prediction/
│
├── movie_hit_prediction.ipynb   # Main notebook with EDA + ML model
├── README.md                    # Project documentation
```

---

## Author

**HouseOfDeath**  
B.E. Information Technology | Data Science Specialization  
[GitHub Profile](https://github.com/HouseOfDeath)
