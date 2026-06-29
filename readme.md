#  Fashion-MNIST Classification & Explainability

## Overview

This project implements multiple deep learning models for **Fashion-MNIST image classification** and applies **Explainable AI (xAI)** techniques to understand model predictions.

Implemented models:

* Multi-Layer Perceptron (MLP)
* Convolutional Neural Network (CNN)
* Transfer Learning (ResNet-18)

The project follows a modular design to improve reusability and experimentation.

---

## Features

* Fashion-MNIST preprocessing pipeline
* Training and evaluation framework
* Multiple deep learning architectures
* Explainability using SHAP and Grad-CAM
* Feature importance analysis
* Failure analysis and prediction interpretation

---

## Project Structure

```text
Preprocessor   → Data preparation
Trainer        → Training & evaluation
Model Builder  → Model creation
Explainability → SHAP / Grad-CAM
```

---

## Models & Results

| Model     | Accuracy |
| --------- | -------- |
| MLP       | 88.65%   |
| CNN       | 91.61%   |
| ResNet-18 | 93.7%    |

---

## Explainability

Applied explainability techniques:

* **Grad-CAM** → Visualizes important image regions
* **SHAP** → Measures pixel contribution to predictions

Examples include:

* Correct predictions
* Misclassified samples
* Feature importance analysis

---

## Visualizations

Included outputs:

* Confusion Matrix
* Sample Predictions
* SHAP Heatmaps
* Grad-CAM Heatmaps

---

## Technologies

* Python
* PyTorch
* NumPy
* Scikit-learn
* Matplotlib
* SHAP
* Torchvision

---

## Report

Detailed methodology, experiments, explainability analysis, and interpretation are available in the project report.
