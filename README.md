# Crop Selection with Machine Learning

A machine learning project that helps farmers select the best crop to plant based on soil measurements.

## Overview

Using soil data (nitrogen, phosphorous, potassium, and pH levels), this project trains logistic regression models to predict the optimal crop for a given field. It also identifies which single soil metric is the most predictive.

## Dataset

`soil_measures.csv` contains soil readings for various fields:

- `N` — Nitrogen content ratio
- `P` — Phosphorous content ratio
- `K` — Potassium content ratio
- `ph` — pH value of the soil
- `crop` — target label (22 crop types)

## Results

Each feature was evaluated individually using a weighted F1-score:

| Feature | F1-Score |
|---------|----------|
| N | 0.091 |
| P | 0.148 |
| K | 0.239 |
| ph | 0.045 |

**Best single feature: `K` (Potassium)** with an F1-score of ~0.239.

## Requirements

```
pandas
scikit-learn
```

## Usage

```bash
pip install pandas scikit-learn
jupyter notebook notebook.ipynb
```
