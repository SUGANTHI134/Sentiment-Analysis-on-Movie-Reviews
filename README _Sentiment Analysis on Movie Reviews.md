![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Logistic%20Regression-green)
![Accuracy](https://img.shields.io/badge/Accuracy-88%25-brightgreen)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-orange)
![Status](https://img.shields.io/badge/Project-Complete-success)

# Sentiment Analysis on Movie Reviews

## Project Overview
This project performs sentiment analysis on movie reviews using machine learning and natural language processing techniques. The objective is to classify reviews as positive or negative based on textual content.

The model is trained on the IMDB Movie Reviews dataset using TF-IDF vectorization and Logistic Regression.

---

## Features
- Text preprocessing and cleaning
- TF-IDF feature extraction
- Logistic Regression classification model
- Accuracy and classification report evaluation
- Custom review sentiment prediction
- Model interpretability using SHAP

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- SHAP
- Jupyter Notebook

---

## Dataset
- Name: IMDB Movie Reviews Dataset
- Source: Kaggle
- Columns:
  - review: text of the movie review
  - sentiment: positive or negative

---

## Project Workflow

### 1. Data Loading
The dataset is loaded and explored to understand the data structure and sentiment distribution.

### 2. Text Preprocessing
The following steps are applied:
- Lowercasing text
- Removing HTML tags
- Removing punctuation and numbers
- Removing stopwords
- Tokenization and text reconstruction

### 3. Label Encoding
Sentiment labels are converted into numerical values:
- Positive = 1
- Negative = 0

### 4. Feature Extraction
TF-IDF Vectorizer is used to convert text data into numerical features with a maximum of 5000 features.

### 5. Train-Test Split
The dataset is split into training and testing sets to evaluate model performance.

### 6. Model Training
Logistic Regression is used as the classification model and trained on the TF-IDF features.

### 7. Model Evaluation
The model is evaluated using:
- Accuracy score
- Precision, Recall, and F1-score

The model achieves approximately 88 percent accuracy.

### 8. Sentiment Prediction
A prediction function allows users to input custom text and receive sentiment classification.

### 9. Model Explainability
SHAP is used to interpret model predictions and understand feature importance.

---

## Project Structure
Sentiment-Analysis-Movie-Reviews/
│
├── Sentiment Analysis on Movie Reviews.ipynb
├── IMDB Dataset.csv
├── README.md

---

## Installation

Clone the repository:
git clone https://github.com/your-username/sentiment-analysis-movie-reviews.git

Install dependencies:
pip install pandas numpy scikit-learn nltk matplotlib shap

Run the Jupyter Notebook step by step.

---

## Use Cases
- Movie review analysis
- Product review sentiment analysis
- Social media opinion mining
- NLP learning project

---

## Future Improvements
- Deep learning models such as LSTM or BERT
- Web app deployment using Streamlit
- Hyperparameter tuning
- Multi-class sentiment analysis

---

## Author
Vanmathi  
Statistics Graduate | Machine Learning Enthusiast

---

## Acknowledgements
- IMDB Dataset
- Scikit-learn Documentation
- SHAP Library
