# movie-audience-segmentation
A Machine Learning-based Movie Audience Segmentation web application using K-Means Clustering to group movies based on IMDb ratings, Rotten Tomatoes ratings, and IMDb votes. Built with Python, Scikit-learn, React, and Vite, featuring interactive dashboards, data visualization, and audience segment prediction.
# 🎬 Movie Audience Segmentation

## 📌 Project Overview

Movie Audience Segmentation is a Machine Learning-based web application that groups movies into different audience segments based on their ratings and popularity.

The project uses the **K-Means Clustering algorithm** to analyze movie data using IMDb ratings, Rotten Tomatoes ratings, and IMDb vote counts.

It provides an interactive dashboard to explore movie data, visualize audience segments, compare ratings, and predict the audience segment of a new movie.

## 🎯 Objectives

- To analyze movie ratings and audience popularity.
- To group movies into different segments using Machine Learning.
- To understand audience reception of movies.
- To visualize movie data through interactive charts.
- To predict the audience segment of a movie using its ratings.

## 🛠️ Technologies Used

**Frontend:**
- React.js
- JavaScript
- Tailwind CSS
- Recharts
- Vite

**Machine Learning:**
- Python
- Pandas
- Scikit-learn
- K-Means Clustering
- StandardScaler

**Dataset:**
- IMDb ratings
- Rotten Tomatoes ratings
- IMDb vote counts

## ⚙️ Features

1. **Dashboard:** Displays total movies, average IMDb ratings, average Rotten Tomatoes ratings, and audience segments.

2. **Dataset:** Displays movie information, basic statistical analysis, and a searchable dataset. Users can also download the CSV file.

3. **Audience Segmentation:** Groups movies into four clusters using the K-Means algorithm and displays the results through visual charts.

4. **Prediction:** Allows users to enter IMDb rating, Rotten Tomatoes rating, and IMDb votes to predict the movie's audience segment.

5. **Analysis:** Provides comparisons of average ratings, cluster sizes, and audience segment statistics.

## 🧠 Machine Learning Algorithm

This project uses **K-Means Clustering**, an unsupervised machine learning algorithm.

The model uses three important features:

- IMDb Rating (0–10)
- Rotten Tomatoes Rating (0–100)
- IMDb Votes

### Working Process

1. Load the movie ratings dataset.
2. Select the required features.
3. Apply StandardScaler for feature scaling.
4. Train the K-Means clustering model.
5. Divide movies into four clusters.
6. Evaluate clustering using the Silhouette Score.
7. Export the trained model information into JSON.
8. Use the exported model for predictions in the React application.

## 📂 Project Structure

```text
movie-audience-segmentation/
│
├── ml/
│   ├── movie_ratings.csv
│   └── train.py
│
├── public/
│   └── movie_ratings.csv
│
├── src/
│   ├── ml/
│   │   ├── model.js
│   │   └── model.json
│   │
│   ├── pages/
│   │   ├── Dashboard.jsx
│   │   ├── Dataset.jsx
│   │   ├── Segmentation.jsx
│   │   ├── Prediction.jsx
│   │   └── Analysis.jsx
│   │
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd movie-audience-segmentation
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Run the Application

```bash
npm run dev
```

### Step 5: Open in Browser

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## 🐍 Train the Machine Learning Model

To train the K-Means model again, install the required Python libraries:

```bash
pip install pandas scikit-learn
```

Run:

```bash
python ml/train.py
```

The trained model information will be exported to:

```text
src/ml/model.json
```

## 📊 Expected Output

The application provides:

- Interactive movie dashboard.
- Movie dataset with search functionality.
- Four audience segments.
- Cluster visualization.
- Movie audience segment prediction.
- Statistical analysis and comparison charts.

## 💡 Applications

- Movie rating analysis.
- Audience preference analysis.
- Movie popularity analysis.
- Understanding critical and audience reception.
- Data-driven movie insights.

## 🔮 Future Enhancements

- Add more movie features such as genre, release year, and language.
- Improve prediction using additional machine learning algorithms.
- Add user login and personalized recommendations.
- Integrate a live movie database API.
- Build a movie recommendation system.

## 👩‍💻 Author

**Meghana A**

BCA Student

## 📜 License

This project is created for educational and academic purposes.
