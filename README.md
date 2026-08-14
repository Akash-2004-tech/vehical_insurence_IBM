# Vehicle Insurance Prediction using Neural Network

## 📌 Project Overview

This project uses a Machine Learning / Deep Learning model to predict whether a customer is likely to respond positively to a vehicle insurance offer.

The project uses a vehicle insurance dataset containing customer information and a binary target variable (`Response`).

The prediction is performed using a Neural Network built with TensorFlow/Keras.

## 🎯 Objective

The main objective of this project is to build a binary classification model that predicts:

- `0` → Customer is unlikely to respond
- `1` → Customer is likely to respond

## 📂 Dataset

The dataset used in this project is:

`vehicle_insurance_5000.csv`

It contains customer-related information such as:

- Gender
- Age
- Driving License
- Region Code
- Previously Insured
- Vehicle Age
- Vehicle Damage
- Annual Premium
- Policy Sales Channel
- Vintage
- Response

The target variable is:

`Response`

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow
- Keras
- Google Colab
- GitHub

## 🤖 Machine Learning Model

A Neural Network is used for binary classification.

The model is compiled using:

```python
model.compile(
    optimizer="adam",
    loss="binary_crossentropy",
    metrics=["accuracy"]
)
