# 🎬 Netflix Dataset — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Viz-3F4F75?logo=plotly)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle)

## 📌 Overview

An end-to-end Exploratory Data Analysis of the [Netflix Movies and TV Shows dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows) from Kaggle, covering content added to the platform between **2008 and 2021**.

The goal is to uncover patterns in Netflix's content strategy — including how the library has grown, which genres dominate, which countries produce the most content, and how content ratings are distributed.

---

## 📊 Key Questions Explored

| # | Question |
|---|----------|
| 1 | What type of content is uploaded the most — Movies or TV Shows? |
| 2 | How many titles were added to Netflix each year? |
| 3 | How fresh is the content on the platform? |
| 4 | How many titles are added per month on average? |
| 5 | Which genres dominate Netflix? |
| 6 | Which countries produce the most content? |
| 7 | How long do movies usually last? |
| 8 | How many seasons do TV shows typically have? |
| 9 | What are the most common content ratings? |

---

## 🔍 Key Findings

- 📽️ **Movies make up ~70%** of Netflix's catalog, far outnumbering TV shows.
- 📈 Content additions **peaked in 2019** before declining slightly, likely due to COVID-19's impact on film production.
- 🌍 **The USA, India, and the UK** are the top 3 content-producing countries.
- 🇮🇳 India produces an overwhelming proportion of movies (92.1%), reflecting Bollywood's scale.
- 🇰🇷🇯🇵 South Korea and Japan have a notably higher share of TV shows.
- 🎭 **International content, Dramas, and Comedies** dominate both movies and TV shows.
- ⏱️ Most movies run between **80–120 minutes**.
- 📺 The vast majority of TV shows have **only 1 season**.
- 🔞 **Adult-oriented content** is the most common rating on Netflix.

---

## 🛠️ Tech Stack

- **Python 3**
- **Pandas** — data loading, cleaning, and transformation
- **Plotly Express** — interactive charts and visualizations
- **Jupyter Notebook** — development environment

---

## 📁 Project Structure

```
netflix-eda/
│
├── netflix-dataset-eda-plotly-express.ipynb   # Main analysis notebook
├── netflix_titles.csv                          # Dataset (from Kaggle)
└── README.md
```

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/aboudrari/netflix-eda.git
   cd netflix-eda
   ```

2. **Install dependencies**
   ```bash
   pip install pandas plotly notebook
   ```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) and place `netflix_titles.csv` in the project folder.

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook netflix-dataset-eda-plotly-express.ipynb
   ```

> ⚠️ **Note:** Update the file path in cell 5 to match your local machine:
> ```python
> df = pd.read_csv('netflix_titles.csv')
> ```

---

## 📚 Dataset

- **Source:** [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Records:** ~8,800 titles
- **Columns:** show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description

---

## 👤 Author

**Abdallah** — AI Engineering Student  
🔗 [GitHub](https://github.com/aboudrari)
