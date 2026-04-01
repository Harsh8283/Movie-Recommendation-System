# Movie-Recommendation-System
Movie Recommendation System This is a simple movie recommendation project built using Python and the TMDB 5000 Movies dataset. The system suggests movies that are similar in storyline based on their plot descriptions.
📌 Project Overview
We often get confused about what to watch next after finishing a good movie.
This project solves that problem by recommending movies which are close in theme and content to the one you liked.
It uses TF-IDF (Term Frequency – Inverse Document Frequency) to convert text into numbers and then finds similarity using cosine similarity.

⚙️ How It Works
The dataset (tmdb_5000_movies.csv) is loaded.
We keep only two important columns – movie title and overview.
The text data is transformed into vectors using TF-IDF.
Cosine similarity is applied to measure how close two movies are.
Based on your input movie, the system shows a list of recommended titles.

How to Run
Clone this repository or open the notebook in Google Colab.
Download the dataset from Kaggle:
TMDB 5000 Movies Dataset
Upload the CSV file into your runtime (Colab or Jupyter).
Run all cells in the notebook.
Enter the name of any movie, and the system will recommend similar movies.

Requirements
Make sure you have the following libraries installed:

(You can install them using pip install -r requirements.txt)

Example
If you enter "Avatar", the system might suggest other science-fiction or adventure films with similar storylines.

Future Scope
Adding more features like cast, genre, and director for better recommendations.
Building a web application interface for easy use.
Connecting with live APIs to fetch the latest movie data.

Credits
Dataset: TMDB 5000 Movies Dataset (Kaggle)
Developed as a learning project to understand recommendation systems.

Output
