# Movie Recommender System using KNN 

A Content-Based Movie Recommendation System built using Python. This project utilizes the **K-Nearest Neighbors (KNN)** algorithm with **Cosine Similarity** to suggest movies based on their metadata features such as genres, original language, and release year.

To improve the quality of recommendations, a custom **feature-weighting mechanism** has been implemented, prioritizing movie genres and release periods over other attributes.

---

## Features

* **Content-Based Filtering:** Recommends movies similar to a user-specified title using metadata.
* **Feature Engineering:** Extracts and scales release years using `StandardScaler` and handles categorical data with One-Hot Encoding (`pd.get_dummies`).
* **Weighted KNN:** Applies custom importance weights to different feature spaces:
    * **Genres:** Weight = `2.0` (Highest priority)
    * **Release Year:** Weight = `1.5`
    * **Original Language:** Weight = `1.0`
* **Cosine Similarity Metric:** Measures the angular distance between movie feature vectors rather than absolute distance, yielding much better recommendation alignment.

---

## Libraries

* **Language:** Python 
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (Specifically `NearestNeighbors` and `StandardScaler`)

---

## Dataset

The model expects a `movies.csv` dataset containing metadata. Unnecessary attributes (like budget, revenue, etc.) are dropped during preprocessing, leaving key columns:
* `title` (used as the lookup key)
* `genres`
* `original_language`
* `release_date` (converted to `release_year`)

* **Dataset Source:** You can download the dataset used in this project from [Kaggle](https://www.kaggle.com/datasets/harshshinde8/movies-csv).
---