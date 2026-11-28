# 🎬 Movie Recommendation System

A Machine Learning-based Movie Recommendation System that recommends movies similar to a user's selected movie using **Content-Based Filtering, Natural Language Processing (NLP), and Cosine Similarity**.

Built using Python, Scikit-learn, and Streamlit, this project transforms movie metadata into an interactive recommendation application.

---

## 📌 Project Overview

With thousands of movies available, discovering movies that match individual interests can be challenging.

This project addresses this problem by analyzing movie characteristics such as genres, keywords, cast, director, and plot overview to recommend similar movies.

Users can select a movie from the application and receive **5 movie recommendations** based on content similarity, along with their posters.

---

## ✨ Features

- 🎥 Interactive movie selection
- 🤖 Content-based movie recommendation
- 🎯 Top 5 similar movie recommendations
- 📝 Movie metadata preprocessing and feature engineering
- 🔎 NLP-based text processing and stemming
- 📊 Cosine similarity-based recommendation ranking
- 🖼️ Movie poster fetching using TMDB API
- 🌐 Interactive web application built with Streamlit

---

## 🖥️ Application Screenshots

### Homepage

![Movie Recommendation System Homepage](screenshots/homepage.png)

### Movie Recommendations

![Movie Recommendation Results](screenshots/recommendations.png)

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning and vectorization |
| NLTK | Natural Language Processing and stemming |
| CountVectorizer | Text feature extraction |
| Cosine Similarity | Similarity calculation |
| Streamlit | Interactive web application |
| Pickle | Saving and loading processed data and similarity matrix |
| TMDB API | Retrieving movie posters |
| Jupyter Notebook | Model development and experimentation |
| Git & GitHub | Version control |

---

## 🧠 Machine Learning Approach

### Content-Based Filtering

This project implements a **Content-Based Filtering** recommendation approach.

Instead of relying on user ratings or the preferences of other users, the system analyzes the characteristics of movies and recommends movies with similar content.

### Features Used

The recommendation model utilizes the following movie attributes:

- Genres
- Keywords
- Cast
- Director
- Movie overview

These attributes are combined into a single textual feature representation called `tags`.

---

## ⚙️ Project Workflow

```mermaid
flowchart TD
    A[TMDB Movie Dataset] --> B[Data Cleaning]
    B --> C[Feature Extraction]
    C --> D[Genres, Keywords, Cast, Director, Overview]
    D --> E[Combine Features into Tags]
    E --> F[Text Preprocessing]
    F --> G[Stemming]
    G --> H[CountVectorizer]
    H --> I[Feature Vectors]
    I --> J[Cosine Similarity]
    J --> K[Similarity Matrix]
    K --> L[Recommendation Engine]
    L --> M[Streamlit Application]
    M --> N[User Selects Movie]
    N --> O[Top 5 Similar Movies]
    O --> P[Display Movie Posters]
```

---

## 🔬 Methodology

### 1. Data Collection

Movie metadata and credits datasets are used to obtain information about movies, including genres, keywords, cast, crew, and movie overviews.

### 2. Data Preprocessing

- Handling missing values
- Removing unnecessary columns
- Extracting relevant movie information
- Processing genres and keywords
- Extracting cast members
- Identifying movie directors

### 3. Feature Engineering

Relevant movie attributes are combined into a single textual feature called `tags`.

This representation captures the important characteristics of each movie and is used as input for the recommendation model.

### 4. Text Preprocessing

Text data is processed to improve consistency and reduce unnecessary variations.

- Lowercasing
- Combining relevant text features
- Removing unnecessary text variations
- Stemming using Porter Stemmer

### 5. Text Vectorization

The textual movie features are converted into numerical vectors using **CountVectorizer** from Scikit-learn.

This enables the machine learning model to represent movie descriptions mathematically.

### 6. Similarity Calculation

Cosine Similarity is used to calculate the similarity between movie feature vectors.

The similarity scores are used to identify movies with similar characteristics.

### 7. Recommendation Generation

When a user selects a movie, the system:

1. Identifies the selected movie.
2. Retrieves its similarity scores.
3. Sorts movies according to similarity.
4. Selects the five most similar movies.
5. Displays the recommendations with movie posters.

---

## 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── data/
│   └── Dataset files
│
├── model/
│   └── Model download instructions
│
├── notebook/
│   └── Movie recommendation notebook
│
├── screenshots/
│   ├── homepage.png
│   └── recommendations.png
│
├── app.py
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

Follow the instructions below to run this project locally.

### Prerequisites

Make sure Python is installed on your system.

Verify your Python installation:

```bash
python --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/Moaaz0510/Movie-Recommendation-System.git
```

Navigate to the project directory:

```bash
cd Movie-Recommendation-System
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the Model Files

The trained model files are hosted externally because of their file sizes.

Download the following files:

- `movie_list.pkl`
- `similarity.pkl`

📥 **[Download Model Files from Google Drive](https://drive.google.com/drive/folders/1y7oZz_NNGUzZvF2HId6fpK2symqLdz9n?usp=sharing)**

After downloading, place both files inside the `model/` directory, following the file paths expected by `app.py`.

### 6. Configure TMDB API

The application uses the TMDB API to retrieve movie posters.

Configure your API credentials according to the requirements of `app.py`.

**Important:** Never upload private API credentials, passwords, or secret keys to GitHub.

### 7. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

Local URL:

```text
http://localhost:8501
```

---

## 📊 Dataset

This project uses the **TMDB 5000 Movie Dataset**.

The dataset contains movie information such as:

- Movie titles
- Genres
- Keywords
- Cast
- Crew
- Movie overviews
- Other movie metadata

Dataset source:

🔗 [TMDB 5000 Movie Dataset – Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

---

## 📦 Model Files

| File | Description |
|---|---|
| `movie_list.pkl` | Processed movie data used by the recommendation application |
| `similarity.pkl` | Precomputed similarity matrix used to identify similar movies |

The model files are hosted on Google Drive and are not included directly in the GitHub repository because of their file sizes.

---

## 📚 Key Machine Learning Concepts

- Content-Based Filtering
- Recommendation Systems
- Natural Language Processing (NLP)
- Data Cleaning and Preprocessing
- Feature Engineering
- Text Vectorization
- CountVectorizer
- Stemming
- Cosine Similarity
- Similarity-Based Ranking
- Python Application Development
- API Integration

---

## 🔮 Future Improvements

- Implement Collaborative Filtering
- Develop a Hybrid Recommendation System
- Incorporate movie ratings and popularity
- Improve recommendation quality
- Add user preference profiles
- Evaluate recommendation performance
- Enhance the user interface and user experience
- Deploy the application online

---

## 👨‍💻 Author

### Moaaz Ahmed

🎓 Master's Student in Advanced and Computational Mathematics (Data Science)  
📍 TU Chemnitz, Germany

Interested in Data Science, Machine Learning, Artificial Intelligence, and Data Analytics.

🔗 **GitHub Profile:** [Moaaz0510](https://github.com/Moaaz0510)

📂 **Project Repository:** [Movie Recommendation System](https://github.com/Moaaz0510/Movie-Recommendation-System)

---

