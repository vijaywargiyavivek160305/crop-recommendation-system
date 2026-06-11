# Crop Recommendation System

**Precision Agriculture using Machine Learning**

Suggests the optimal crop based on soil nutrients and real-time regional climate data.  
Built with Python, Scikit-learn, Pandas, Open-Meteo API, and ISRIC SoilGrids.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [ML Models](#ml-models)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [API Integrations](#api-integrations)
- [Results](#results)
- [Future Extensions](#future-extensions)

---

## Overview

This project builds an end-to-end machine learning pipeline that recommends the most suitable crop for a given location based on:

- **Soil nutrients** — Nitrogen (N), Phosphorus (P), Potassium (K), and pH
- **Climate conditions** — Temperature, Humidity, and Rainfall

It integrates real-time weather and soil APIs, ranks the top-N crops by confidence score, and generates a detailed 8-step growth roadmap for the recommended crop.

---

## Features

- **Exploratory Data Analysis** — crop distribution, correlation heatmaps, feature distributions
- **Multi-model Training and Comparison** — 5 classifiers benchmarked with cross-validation
- **Real-time Weather Fetching** — via [Open-Meteo API](https://open-meteo.com/) (free, no key needed)
- **Soil Data Fetching** — via [ISRIC SoilGrids API](https://rest.isric.org/) (free, no key needed)
- **Crop Ranking Engine** — returns Top-N crops with confidence scores
- **Growth Roadmap Generator** — 8-step agronomic guide per recommended crop
- **Full Pipeline Demo** — enter GPS coordinates and get crop recommendations end-to-end

---

## Dataset

A synthetic dataset modelled after the [UCI Crop Recommendation Dataset](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset):

| Property | Value |
|---|---|
| Samples | 2,200 |
| Crops | 22 |
| Features | 7 |
| Label | Crop name |

**Features:**

| Feature | Description | Unit |
|---|---|---|
| `N` | Nitrogen content in soil | kg/ha |
| `P` | Phosphorus content in soil | kg/ha |
| `K` | Potassium content in soil | kg/ha |
| `temperature` | Ambient temperature | °C |
| `humidity` | Relative humidity | % |
| `ph` | Soil pH value | — |
| `rainfall` | Monthly rainfall estimate | mm |

**Crops covered:** Rice, Maize, Chickpea, Kidney Beans, Pigeon Peas, Moth Beans, Mung Bean, Black Gram, Lentil, Pomegranate, Banana, Mango, Grapes, Watermelon, Muskmelon, Apple, Orange, Papaya, Coconut, Cotton, Jute, Coffee

---

## ML Models

Five classifiers are trained and compared:

| Model | Notes |
|---|---|
| Decision Tree | Fast baseline |
| **Random Forest** | Best performer (>= 99% on synthetic data) |
| Gradient Boosting | Strong ensemble alternative |
| SVM (RBF kernel) | Uses scaled features |
| K-Nearest Neighbors | Uses scaled features |

The best model is selected automatically based on 5-fold cross-validation and saved to disk via `joblib`.

---

## Project Structure

```
crop-recommendation-system/
│
├── Crop_Recommendation_System.ipynb   # Main notebook
│
├── crop_model.pkl                     # Saved best model
├── scaler.pkl                         # Saved StandardScaler
├── label_encoder.pkl                  # Saved LabelEncoder
│
├── eda_overview.png                   # Crop distribution + correlation heatmap
├── feature_distributions.png         # Feature distributions for top 6 crops
├── model_evaluation.png              # Accuracy comparison + confusion matrix
├── feature_importance.png            # Random Forest feature importances
└── recommendations.png               # Top crop recommendations bar chart
```

---

## Usage

### Manual prediction

```python
from recommend import recommend_crop

recommendations = recommend_crop(
    N=90, P=42, K=43,
    temperature=26.5,
    humidity=82.0,
    ph=6.8,
    rainfall=110.0,
    top_n=5
)
print(recommendations)
```

### Full pipeline (GPS coordinates to recommendation)

```python
full_pipeline(lat=23.18, lon=75.79, city="Ujjain, MP", N=85, P=45, K=50)
```

This fetches live weather and soil data, runs the model, and prints the top crops along with a growth roadmap.

---

## API Integrations

| API | Purpose | Key Required |
|---|---|---|
| [Open-Meteo](https://open-meteo.com/) | Real-time temperature, humidity, rainfall | No |
| [ISRIC SoilGrids](https://rest.isric.org/) | Soil nitrogen and pH | No |

Both APIs fall back to sensible regional defaults if unavailable.

---

## Results

- **Best Model:** Random Forest
- **Test Accuracy:** >= 99% (on synthetic data)
- **Output:** Ranked crop list with confidence scores + 8-step agronomic roadmap

Sample output for Ujjain, Madhya Pradesh:

```
Rank  Crop        Confidence
   1  cotton         94.2%
   2  maize           3.1%
   3  rice            1.4%
   ...
```

---

## Future Extensions

- Integrate higher-resolution weather APIs (OpenWeatherMap, NASA POWER)
- Add commodity price forecasting for market-aware recommendations
- Build a [Streamlit](https://streamlit.io/) or Flask web app for farmers
- Add NDVI satellite imagery features via Google Earth Engine
- Train on real ground-truth soil samples for production accuracy

---

## Tech Stack

- Python 3.8+
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook


