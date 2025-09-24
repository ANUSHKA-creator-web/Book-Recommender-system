
# 📚 Book Recommender System

A **robust book recommendation system** using **popularity-based** and **collaborative filtering** approaches. Provides personalized suggestions by analyzing **user ratings** and **book metadata** from real-world datasets.

---

## 🔹 Features

* **Dataset Handling:** Loads and processes `books.csv`, `users.csv`, and `ratings.csv`.
* **Data Cleaning & Exploration:** Handles missing values, duplicates; summarizes statistics.
* **Popularity-Based Recommendations:**

  * Ranks books by **average rating** and **number of ratings**
  * Displays **book covers**, authors, and metadata
* **Collaborative Filtering Recommendations:**

  * Builds **user-book pivot table**
  * Computes **cosine similarity** for similar book suggestions
  * Recommends books based on **user preferences**
* **Utility Functions:** Quickly find similar items
* **Efficient Reuse:** Serializes key dataframes and similarity matrices with **pickle**

---

## ⚙️ Installation

```bash
git clone <repository_url>
pip install pandas numpy scikit-learn
```

**Requirements:**

* Jupyter Notebook (`.ipynb`)
* Pickle (standard library)
* Place `books.csv`, `ratings.csv`, `users.csv` at project root

---

## 🚀 Usage

1. Open `book-recommender-system.ipynb` in Jupyter Notebook
2. Perform stepwise tasks:

   * Data loading & cleaning
   * Popularity-based recommendations
   * Collaborative filtering recommendations
3. Example outputs:

   * Top N books by **popularity** or **average rating**
   * Recommend books **similar to a given title**
   * Explore **user demographics** and **book metadata**

---

## 🗂 Repository Structure

```
book-recommender-system.ipynb   # Main notebook
books.csv                      # Book dataset
ratings.csv                     # Ratings dataset
users.csv                       # Users dataset
popular.pkl, pt.pkl, books.pkl, similarity_scores.pkl  # Serialized files for reuse

