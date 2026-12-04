# Spotify-Song-Clustering
Performed Exploratory Data Analysis and K-Means Clustering on Spotify song data to create song cohorts based on audio features, using PCA for dimensionality reduction and visualization.


# Creating Cohorts of Songs – Spotify Song Clustering

## Project Overview

This project focuses on analyzing Spotify song data and creating groups (cohorts) of similar songs using Exploratory Data Analysis (EDA) and Unsupervised Machine Learning techniques.

Spotify aims to improve its music recommendation system by grouping songs with similar audio characteristics and features. By identifying patterns among songs, the project helps understand how different musical attributes influence song similarity and grouping.

The dataset contains information retrieved from Spotify's API for albums by The Rolling Stones available on Spotify. Each song has a unique ID.

## Business Problem

In today's digital world, customers expect personalized recommendations based on their preferences. Music streaming platforms like Spotify need to continuously improve their recommendation systems to maintain user engagement.

The objective is to analyze song characteristics and group similar songs into meaningful clusters, helping Spotify provide more relevant music recommendations.

## Project Objectives

- Perform Exploratory Data Analysis (EDA) to understand song characteristics.
- Analyze different audio features and their distributions.
- Identify relationships between various musical attributes.
- Apply clustering techniques to group similar songs.
- Create meaningful song cohorts based on audio characteristics.
- Visualize and interpret the generated clusters.
- Understand the factors influencing song similarity.

## Tools and Technologies

- **Programming Language:** Python
- **Libraries:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Clustering Algorithm:** K-Means Clustering
- **Dimensionality Reduction:** Principal Component Analysis (PCA)
- **Environment:** Jupyter Notebook
- **Domain:** Music Analytics and Recommendation Systems

## Dataset Description

The dataset contains Spotify API information about albums and songs by The Rolling Stones.

Each song has a unique identifier and multiple audio-related attributes that help describe its musical characteristics.

Important audio features may include:

- **Danceability:** Indicates how suitable a track is for dancing.
- **Energy:** Represents the intensity and activity of a song.
- **Loudness:** Measures the overall loudness of a track.
- **Speechiness:** Indicates the presence of spoken words.
- **Acousticness:** Measures the likelihood of a track being acoustic.
- **Instrumentalness:** Estimates whether a track contains vocals.
- **Liveness:** Indicates the presence of an audience in a recording.
- **Valence:** Represents the musical positivity conveyed by a track.
- **Tempo:** Measures the speed of a song in beats per minute.
- **Duration:** Represents the length of a track.

## Analysis Performed

### 1. Data Cleaning and Preprocessing
- Loaded Spotify song data using Pandas.
- Examined dataset dimensions and data types.
- Checked for missing and duplicate values.
- Identified unique song IDs.
- Prepared numerical audio features for analysis.
- Applied feature scaling where required.

### 2. Exploratory Data Analysis (EDA)
- Analyzed the distribution of different audio features.
- Examined relationships between musical attributes.
- Identified patterns in song characteristics.
- Used descriptive statistics to understand the dataset.
- Explored correlations between audio features.

### 3. Data Visualization
- Created histograms to understand feature distributions.
- Used boxplots to examine outliers.
- Developed correlation heatmaps.
- Visualized relationships between different audio features.
- Used scatter plots to explore song similarities.

### 4. Song Clustering
- Selected relevant numerical audio features.
- Applied feature scaling before clustering.
- Used K-Means Clustering to group similar songs.
- Determined suitable cluster numbers using clustering evaluation techniques.
- Assigned cluster labels to individual songs.
- Analyzed the characteristics of each song cohort.

### 5. Dimensionality Reduction
- Applied Principal Component Analysis (PCA).
- Reduced high-dimensional audio features into fewer dimensions.
- Visualized song clusters in a lower-dimensional space.
- Examined similarities and differences between song groups.

### 6. Cluster Interpretation
- Compared audio characteristics across clusters.
- Identified common musical patterns within each cohort.
- Analyzed differences between generated song groups.
- Interpreted clusters based on their audio features.

## Machine Learning Concepts Used

| Concept | Application |
|---|---|
| Data Preprocessing | Cleaning and preparing song data |
| Exploratory Data Analysis | Understanding audio feature patterns |
| Feature Scaling | Normalizing numerical attributes |
| K-Means Clustering | Grouping similar songs |
| PCA | Dimensionality reduction |
| Data Visualization | Understanding cluster distributions |
| Unsupervised Learning | Discovering song groups without predefined labels |

## Key Outcomes

- Identified patterns in Spotify song audio features.
- Grouped similar songs into meaningful cohorts.
- Explored relationships between musical characteristics.
- Visualized song clusters using PCA.
- Developed insights into how audio features influence song similarity.
- Demonstrated the application of unsupervised learning in music analytics.

## Business Applications

The findings from this project can help music streaming platforms:

- Improve personalized music recommendations.
- Suggest songs with similar audio characteristics.
- Enhance playlist creation.
- Understand music preferences and patterns.
- Improve customer engagement.
- Develop more effective recommendation systems.

## Conclusion

This project demonstrates how Exploratory Data Analysis and Unsupervised Machine Learning can be applied to music analytics. By analyzing Spotify audio features and applying clustering techniques, similar songs can be grouped into meaningful cohorts.

These song cohorts can serve as a foundation for developing personalized music recommendations, improving playlist generation, and enhancing the overall user experience on music streaming platforms.

## Author

**Project:** Creating Cohorts of Songs – Spotify Song Clustering  
**Domain:** Data Analytics and Machine Learning  
**Technology:** Python
