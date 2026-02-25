# Spiral Dataset Classification: ML vs Deep Learning

## 📌 Project Overview

This project demonstrates the difference between a traditional Machine Learning model and a Deep Learning model on a non-linear dataset (Spiral dataset).

We generate a synthetic spiral dataset and compare:

- Logistic Regression (Linear Model)
- Neural Network (Deep Learning Model)

The goal is to show why linear models fail on non-linear data and how deep learning solves it.

---

## 📊 Dataset: Spiral Dataset

The dataset consists of two intertwined spirals:

- Class 0 → First spiral
- Class 1 → Second spiral (flipped)

Each point is generated using polar coordinates:

- r = radius
- θ = angle

Noise is added to make the dataset more realistic.

This dataset is **non-linearly separable**, meaning it cannot be separated by a straight line.

---

## 📈 Visualization

The dataset is visualized using Matplotlib to clearly show the spiral pattern of the two classes.

---

## ⚙️ Models Used

### 1️⃣ Logistic Regression (Machine Learning)

- Linear decision boundary
- Cannot handle complex non-linear patterns well

Used from:
- `sklearn.linear_model`

---

### 2️⃣ Deep Learning Model (Neural Network)

Architecture:

- Dense (256 units, ReLU)
- Dense (256 units, ReLU)
- Dense (1 unit, Sigmoid)

Loss Function:
- Binary Crossentropy

Optimizer:
- Adam

Framework:
- TensorFlow / Keras

This model can learn non-linear decision boundaries.

---

## 🔬 Experiment Steps

1. Generate spiral dataset
2. Visualize the dataset
3. Split into training and testing sets (80% train, 20% test)
4. Train Logistic Regression model
5. Train Neural Network model
6. Compare training and test accuracy

---

## 📊 Expected Result

- Logistic Regression → Low accuracy (because data is non-linear)
- Neural Network → High accuracy (can learn curved boundaries)

This clearly shows:

> Deep Learning performs better on complex non-linear datasets.

---

## ▶️ How to Run

### 1. Install Required Libraries

```bash
pip install numpy matplotlib scikit-learn tensorflow torch