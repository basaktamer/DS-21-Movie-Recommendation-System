---
title: Movie Recommender System
emoji: 🎬
colorFrom: blue
colorTo: indigo
sdk: streamlit
sdk_version: 1.42.0
app_file: app.py
pinned: false
license: mit
---

# Movie Recommender System 🎬
### Transitioning from Business Administration to Data Science

## 📌 Project Overview
This project is an end-to-end **Content-Based Recommender System** built as part of my Applied Data Science certification. The system suggests movies based on plot similarity using NLP techniques. It features a professional web interface deployed via **Streamlit** and **Hugging Face Spaces**.

## 🛠️ Technical Stack
* **Language:** Python 3.9+
* **Libraries:** Pandas, Scikit-learn (TF-IDF, Cosine Similarity), Pickle
* **UI/UX:** Streamlit
* **API:** TMDB (The Movie Database) for real-time poster fetching
* **Deployment:** Hugging Face Spaces

## 🔄 The Development Cycle
Following a structured workflow similar to my previous **Book Recommendation** and **Netflix** projects, the development was divided into four key stages:

1. **Data Selection:** Explicitly selected high-impact features (ID, Title, Overview, Genre, Popularity) to ensure a clean data dictionary.
2. **Text Preprocessing:** Handled missing values (dropping 3 incomplete rows) and normalized the `overview` text to prepare for vectorization.
3. **Similarity Modeling:** Implemented **TF-IDF Vectorization** to process 4,800+ movie descriptions and used **Cosine Similarity** to measure thematic distance.
4. **Deployment:** Exported the model using `pickle` and integrated it into a Streamlit application that fetches live posters via the TMDB API.

## 🚀 How to Run Locally
1. Clone this repository.
2. Create a virtual environment and install dependencies:
   ```bash
   pip install -r requirements.txt