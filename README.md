# Soccer Player Performance & Valuation Analytics

An end-to-end machine learning project analyzing what drives professional soccer player market valuations. Built as an individual, semester-long project for a Machine Learning course at CU Boulder.

**Live site:** [https://karan-cheemalapati.github.io/Soccer-Analytics/](https://karan-cheemalapati.github.io/Soccer-Analytics/)

## Overview

This project explores player performance, physical attributes, and career data to understand how transfer market valuations are determined. It covers the full data science lifecycle: data collection from a dataset and a live API, cleaning, exploratory analysis, unsupervised learning, and supervised modeling, all published as a multi-page Quarto website.

## Methods

- **Unsupervised learning:** k-means and hierarchical clustering (cosine distance, silhouette scores, dendrograms) and Principal Component Analysis
- **Classification:** Naive Bayes and Decision Trees, evaluated with confusion matrices and accuracy
- **Regression:** regression modeling of market value
- **Ensemble methods:** AdaBoost, Gradient Boosting, and XGBoost

## Data Sources

- **[Football Data from Transfermarkt](https://www.kaggle.com/datasets/davidcariboo/player-scores)** (Kaggle): player profiles, career appearances, and market valuation history for 50,000+ professional players.
- **[football-data.org API](https://www.football-data.org/)**: live standings and match data for major European competitions.

## Tech Stack

- **Python** (pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn): data processing, modeling, and visualization
- **Jupyter Notebooks**: analysis and model development
- **Quarto**: multi-page website generation
- **GitHub Pages**: site hosting and deployment

## Project Structure

- `index.qmd`: Introduction
- `dataprep_eda.qmd`: Data collection, cleaning, and exploratory analysis
- `clustering.qmd`: Clustering analysis
- `pca.qmd`: Principal Component Analysis
- `naivebayes.qmd`: Naive Bayes classification
- `dectrees.qmd`: Decision Trees
- `regression.qmd`: Regression modeling
- `adaboost.qmd`: AdaBoost
- `gradientboost.qmd`: Gradient Boosting
- `xgboost.qmd`: XGBoost
- `conclusions.qmd`: Final conclusions
- `notebooks/`: Jupyter notebooks with the analysis and modeling code
- `images/`: Visualizations and data preview images
- `data/api_raw/`: Saved API pull outputs
- `_quarto.yml`: Site configuration and navigation

> **Note:** Raw and processed datasets are excluded from this repository via `.gitignore` due to file size. See the Data Sources section above and the DataPrep_EDA page on the live site for direct links.

## Running Locally

```bash
git clone https://github.com/karan-cheemalapati/Soccer-Analytics.git
cd Soccer-Analytics
pip install -r requirements.txt
quarto preview
```

The football-data.org API requires a free API key. Set it as an environment variable before running the data-gathering notebook.

## Author

Karan Cheemalapati, MS Data Science, University of Colorado Boulder
[GitHub](https://github.com/karan-cheemalapati) · [LinkedIn](https://www.linkedin.com/in/karan-cheemalapati)
