# Netflix User Analysis

## Overview

This project analyzes Netflix user behavior using data analytics techniques. The objective is to understand viewing patterns, user engagement, and content popularity by processing user interaction data. Python was used for data cleaning and preprocessing, and Power BI was used to build an interactive analytical dashboard.

The project demonstrates how raw streaming platform data can be transformed into meaningful insights through structured preprocessing, data modeling, and visualization.

---

## Objectives

* Analyze Netflix user viewing behavior
* Identify popular genres and content trends
* Measure user engagement through metrics such as completion rate
* Understand demographic viewing patterns
* Build an interactive dashboard for exploratory analysis

---

## Dataset Description

The project uses three primary datasets:

### Users Dataset

Contains demographic information about platform users.

Columns include:

* user_id
* age
* gender
* country

### Movies Dataset

Contains metadata about movies and shows.

Columns include:

* movie_id
* title
* genre
* release_year
* duration

### Watch History Dataset

Contains user interaction data.

Columns include:

* user_id
* movie_id
* watch_time
* progress_percentage
* rating

These datasets are connected through **user_id** and **movie_id** to enable relational analysis.

---

## Data Preprocessing

Data preprocessing was performed using **Python (Pandas and NumPy)**.

Steps performed:

* Loading datasets using pandas
* Handling missing values
* Removing duplicate records
* Correcting data types
* Filtering invalid entries
* Exporting cleaned datasets

Cleaned datasets generated:

* `users_clean.csv`
* `movies_clean.csv`
* `watch_history_clean.csv`

Preprocessing improves data quality and ensures reliable analysis.

---

## Data Modeling

The cleaned datasets were imported into **Power BI** and connected through relationships.

Data Model Structure:

Fact Table

* watch_history_clean

Dimension Tables

* users_clean
* movies_clean

Relationships:

* users_clean[user_id] → watch_history_clean[user_id]
* movies_clean[movie_id] → watch_history_clean[movie_id]

This structure enables cross-table analysis for user behavior and content consumption.

---

## Key Metrics

### Completion Rate

Percentage of content that users watched almost completely.

Formula:

Completion Rate =
Completed Views / Total Views

Where completed views are records with **progress_percentage ≥ 90%**.

Other metrics include:

* Total watch count
* Average rating
* Genre popularity
* User demographic distribution

---

## Dashboard Components

The Power BI dashboard contains multiple visualizations including:

User Demographics

* Age distribution
* Gender distribution
* Country-wise users

Content Analysis

* Top genres
* Most watched movies
* Release year trends

User Engagement

* Completion rate
* Average watch progress
* Rating distribution

Interactive filters allow dynamic exploration of the data.

---

## Tools and Technologies

Python

* Pandas
* NumPy

Data Visualization

* Power BI

Development Environment

* Jupyter Notebook / VS Code

---

## Key Insights

* Certain genres receive significantly higher watch counts.
* Younger age groups tend to have higher viewing frequency.
* Completion rate varies across genres and content duration.
* Higher rated content generally shows stronger viewer engagement.

---

## Future Improvements

* Integration with real streaming platform datasets
* Machine learning based recommendation systems
* Predictive analytics for user viewing behavior
* Advanced user segmentation

---

## Project Workflow

Data Collection
→ Data Cleaning and Preprocessing (Python)
→ Data Modeling (Power BI)
→ DAX Measures and Metrics
→ Dashboard Visualization
→ Insight Generation

---

## Author

Yuga Nandhan
