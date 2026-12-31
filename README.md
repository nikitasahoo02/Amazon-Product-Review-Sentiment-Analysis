# Amazon Review Sentiment Analysis

## Project Overview
This project focuses on analysing Amazon customer reviews and classifying them into two sentiment categories: **Positive** and **Negative**.

A Machine Learning model is developed using Natural Language Processing (NLP) techniques to understand review text and predict its sentiment.

## Objectives
- Analyse customer review data.
- Preprocess and clean textual data.
- Convert text into numerical features using TF-IDF.
- Train a Logistic Regression classification model.
- Evaluate the model's performance.
- Predict the sentiment of custom reviews.

## Dataset Description
The dataset contains Amazon customer reviews divided into training and testing sets.

| Dataset | Number of Records |
|---|---:|
| Training data | 5,000 |
| Testing data | 1,000 |

**Columns:**
- `review_text` – Contains the customer review.
- `label` – Represents the sentiment (Positive or Negative).

## Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn
- Natural Language Processing (NLP)

## Methodology
1. **Data Loading:** Imported the training and testing datasets.
2. **Data Exploration:** Checked dataset dimensions, missing values, duplicate records and sentiment distribution.
3. **Text Preprocessing:** Cleaned and prepared review text for analysis.
4. **Feature Extraction:** Applied TF-IDF Vectorization to convert text into numerical features.
5. **Model Training:** Trained a Logistic Regression model using the processed review data.
6. **Model Evaluation:** Evaluated the model using accuracy, precision, recall and F1-score.
7. **Custom Predictions:** Tested the trained model with sample customer reviews.

## Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 90.1% |
| Positive F1-Score | 0.9172 |

## Project Outputs
The following outputs are included in the `Project Output` folder:
- Confusion Matrix
- Model Performance and Classification Report
- Custom Sentiment Predictions

## How to Run the Project
1. Open the notebook using Google Colab.
2. Upload or load the required training and testing datasets.
3. Execute the notebook cells in sequence.
4. View the model evaluation results.
5. Enter custom reviews to test sentiment predictions.

## Conclusion
This project demonstrates how Natural Language Processing and Machine Learning can be used to analyse customer opinions from textual reviews. The Logistic Regression model achieved 90.1% test accuracy in classifying customer reviews into positive and negative sentiments.
