# Breast Cancer Prediction App

This is a Flask web application that predicts whether breast cancer is Benign or Malignant based on user input. It uses a Support Vector Classifier (SVC) trained on the sklearn Breast Cancer Wisconsin dataset. If the prediction indicates a Malignant tumor, the application estimates the cancer stage and provides a list of specialized oncology hospitals in various cities to assist users in finding medical care.

## Features
- **Machine Learning Prediction:** Uses an SVC model (linear kernel) to predict cancer type and probability.
- **Stage Estimation:** Estimates cancer stage based on the model's risk score.
- **Hospital Recommendations:** Suggests specialized cancer hospitals if the prediction is Malignant.
- **Interactive Maps:** Includes functionality to plot hospital locations using Folium (currently under development).

## Requirements
- Python 3.x
- Flask
- scikit-learn
- numpy
- pandas
- folium
- geopy

## Running the Application
1. Install the required dependencies:
   ```bash
   pip install Flask scikit-learn numpy pandas folium geopy
   ```
2. Start the Flask server:
   ```bash
   python app.py
   ```
3. Open your browser and navigate to `http://127.0.0.1:5000/`.
