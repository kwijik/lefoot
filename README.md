# ⚽️ GOALS PREDICTION v.1


## 🎯 Project Goal
The objective of this project is to develop a statistical model to predict the number of goals scored by each team and the final  outcome (Win/Draw/Loss).

## 🛠️ Methodology
The model is based on the **Poisson Regression**. 

## 📊 Results

The model was trained on data from the 2024-2025 season and validated on the first 21 unseen matches of the new 2025-2026 season.

| Metric                  | Default Model | This Algo |
| ----------------------- |:--------------:|:--------------------:|
| **Mean Poisson Deviance** |      1.272     |       **1.153** |
| **Mean Absolute Error (MAE)** |      N/A       |       **0.927** |
| **Outcome Accuracy** |      33.3%* |       **52.38%** |

_*Baseline accuracy based on random guessing between three outcomes._

