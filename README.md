# 🎬 Netflix Movies & TV Shows Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-blue)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

# 📌 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** on the Netflix Movies and TV Shows dataset to understand the platform's content distribution, trends, ratings, countries, directors, and movie durations.

The notebook uses **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, **Plotly**, and **WordCloud** to clean, analyze, and visualize the data.

---

# 🎯 Objectives

- Explore the Netflix catalog
- Identify missing values
- Analyze Movies vs TV Shows
- Discover top producing countries
- Find the most frequent directors
- Study content ratings
- Analyze release year trends
- Explore movie duration
- Generate a Word Cloud from descriptions

---

# 📂 Dataset

The dataset contains information such as:

- Show ID
- Type (Movie / TV Show)
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly Express
- WordCloud

---

# 📚 Python Libraries

```python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px

from wordcloud import WordCloud
```

---

# 📥 Data Loading

```python
df = pd.read_csv("netflix_titles.csv")
```

---

# 🔍 Data Exploration

Initial exploration includes:

- Viewing first few rows
- Dataset dimensions
- Data types
- Statistical summary
- Missing values

Functions used:

```python
df.head()
df.info()
df.describe()
df.describe(include="all")
df.isnull().sum()
```

---

# 🧹 Missing Value Analysis

A missing value summary was created and visualized using a bar chart.

### Purpose

- Identify incomplete columns
- Understand data quality
- Plan future preprocessing

### Visualization

- Missing values bar chart

---

# 📊 Movies vs TV Shows

A count plot compares the number of Movies and TV Shows available on Netflix.

### Visualization

- Seaborn Countplot

### Insight

- Movies dominate the Netflix catalog.
- TV Shows represent a smaller portion of the platform.

---

# 🌍 Top Producing Countries

The notebook identifies countries contributing the most Netflix content.

### Visualization

Horizontal Bar Chart

### Insight

- A few countries contribute the majority of Netflix content.
- The United States appears as the largest contributor.

---

# 🥧 Content Distribution

A pie chart visualizes:

- Movies
- TV Shows

### Insight

The Netflix library is heavily skewed toward Movies.

---

# ⭐ Rating Distribution

Content ratings were analyzed using a count plot.

Examples include:

- TV-MA
- TV-14
- PG
- PG-13
- R

### Insight

- Mature audience ratings dominate.
- Family-oriented content exists but in smaller numbers.

---

# 🎬 Top Directors

The notebook identifies directors with the highest number of titles.

### Visualization

Horizontal Bar Chart

### Insight

- Only a handful of directors have multiple productions on Netflix.
- Many directors appear only once due to the diversity of content.

---

# 📈 Release Year Trend

Release years were plotted to understand Netflix's content growth.

### Visualization

- Line Plot
- Interactive Plotly Histogram

### Insight

- Content production increases significantly in recent years.
- The catalog expands rapidly before leveling off.

---

# ⏱ Movie Duration Analysis

Movie durations were extracted from the duration column and converted into numeric values.

Example:

```
90 min
120 min
150 min
```

Converted into:

```
90
120
150
```

### Visualization

Histogram

### Insight

- Most movies fall within the standard feature-length range.
- Extremely short and very long movies are relatively uncommon.

---

# ☁ Word Cloud Analysis

A Word Cloud was generated using all movie descriptions.

### Purpose

Identify commonly used words in Netflix descriptions.

### Insight

Frequently occurring themes include:

- Love
- Family
- Life
- Friends
- Adventure
- Mystery
- Crime
- Drama

This provides a quick understanding of common storytelling themes across the catalog.

---

# 📊 Visualizations Included

- Missing Values Bar Chart
- Movies vs TV Shows Countplot
- Top Countries Bar Chart
- Pie Chart of Content Types
- Rating Distribution Countplot
- Top Directors Chart
- Release Year Line Plot
- Interactive Plotly Histogram
- Movie Duration Histogram
- Description Word Cloud

---

# 🔑 Key Insights

## 1. Movies dominate the platform

Netflix contains considerably more Movies than TV Shows.

---

## 2. Missing values exist

Columns such as:

- Director
- Country
- Cast

contain a noticeable number of missing records.

---

## 3. Content is concentrated

A small number of countries contribute most Netflix titles, with the **United States** leading the catalog.

---

## 4. Mature audience content dominates

Ratings such as **TV-MA** and **TV-14** appear most frequently, indicating a strong focus on teen and adult audiences.

---

## 5. Recent years show rapid growth

Netflix significantly expanded its catalog during the last decade, reflecting increased investment in global content.

---

## 6. Standard movie lengths are most common

Most movies are approximately **80–120 minutes**, matching typical feature film durations.

---

## 7. Diverse director base

While a few directors contribute multiple titles, the dataset includes a broad range of unique filmmakers.

---

## 8. Common storytelling themes

The Word Cloud highlights recurring topics such as:

- Family
- Love
- Friendship
- Crime
- Mystery
- Adventure

showing the diversity of Netflix content.

---

# 🚀 Future Improvements

- Perform genre-wise analysis
- Analyze cast collaborations
- Build recommendation systems
- Predict content ratings using Machine Learning
- Create an interactive dashboard using Streamlit or Power BI
- Conduct sentiment analysis on descriptions

---

# 📁 Project Structure

```
Netflix-EDA/
│
├── movies.ipynb
├── netflix_titles.csv
├── README.md
└── images/
```

---

# 📌 Conclusion

This exploratory data analysis provides valuable insights into Netflix's content library. Through data cleaning, visualization, and statistical exploration, the project reveals patterns in content type, production countries, ratings, release trends, durations, and textual descriptions. These findings can serve as a foundation for recommendation systems, predictive analytics, and interactive business dashboards.

---

## ⭐ If you found this project helpful, consider giving it a star!
