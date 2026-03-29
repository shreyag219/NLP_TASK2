# Sentiment Analysis using NLP Pipeline & Machine Learning Models

## 📌 Project Overview
This project is a complete **Sentiment Analysis system** built using **Natural Language Processing (NLP)** and **Machine Learning**.  
The goal of this project is to classify text reviews into sentiment categories such as **Positive** and **Negative**.

The project follows a full NLP workflow:
**Raw Text → Preprocessing → Feature Engineering → Model Training → Evaluation → Comparison**

## 🎯 Objective
The main objective of this project is to:
- Understand how raw text data is cleaned and processed
- Convert text into numerical features
- Train multiple machine learning models
- Compare their performance using evaluation metrics
- Identify the best model for sentiment classification

## 📂 Dataset
- **Source:** Kaggle
- **Dataset Used:** IMDb Reviews Dataset
- **Type:** Text classification dataset
- **Classes:** Positive / Negative

## 🛠️ Technologies & Libraries Used
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn

## 🔍 Project Workflow

### 1. Data Understanding
- Loaded the dataset
- Explored dataset shape and columns
- Checked missing values
- Analyzed class distribution
- Viewed sample reviews

### 2. NLP Preprocessing
The following preprocessing steps were applied:
- Lowercasing
- Removing punctuation
- Removing stopwords
- Tokenization
- Lemmatization
- Removing URLs, numbers, and special characters

### 3. Feature Engineering
Text data was converted into numerical format using:
- **Bag of Words (BoW)**
- **TF-IDF**

### 4. Machine Learning Models Used
The following models were trained and tested:
- Logistic Regression
- Naive Bayes
- Decision Tree

### 5. Model Evaluation
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Classification Report
- Confusion Matrix

### 6. Comparison & Insights
- Compared model performance across different vectorization techniques
- Identified the best-performing model
- Analyzed trade-offs between models

## 📊 Evaluation Metrics
The following evaluation metrics were used to compare the models:

- **Accuracy** → Overall correctness of the model  
- **Precision** → Correct positive predictions out of all predicted positives  
- **Recall** → Correct positive predictions out of all actual positives  
- **F1 Score** → Harmonic mean of Precision and Recall  

## 🏆 Best Performing Model
After comparing all models, the best-performing combination was Logistic Regression + TF-IDF



## 💡 Key Findings
- NLP preprocessing improved text quality significantly
- TF-IDF usually performed better than Bag of Words
- Logistic Regression performed best for sentiment classification in most cases
- Naive Bayes was fast and effective
- Decision Tree was less effective for sparse text features


