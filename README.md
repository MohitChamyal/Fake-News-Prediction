# Fake News Detection Using Machine Learning

A machine learning project that classifies news articles as fake or real using Python and scikit-learn. This project implements two classification algorithms on Kaggle datasets to achieve accurate fake news detection.

## Project Overview

This project uses Machine Learning techniques to detect fake news articles. It processes text data from news articles and classifies them as either **Fake (0)** or **Real (1)** using trained machine learning models.

## Features

- **Binary Classification**: Distinguishes between fake and real news articles
- **Multiple Algorithms**: Implements Logistic Regression and Decision Tree classifiers
- **Text Processing**: Uses TF-IDF vectorization for feature extraction
- **Data Preprocessing**: Comprehensive data cleaning and preparation pipeline
- **Model Evaluation**: Performance metrics and classification reports
- **Model Persistence**: Saves trained models for future use

## Dataset

The project uses two CSV datasets from Kaggle:

- **`Fake.csv`**: Contains approximately 23,481 fake news articles
- **`True.csv`**: Contains approximately 21,417 real news articles from Reuters

### Dataset Structure:
- **title**: News article headline
- **text**: Full article content
- **subject**: News category (News, worldnews, Middle-east, etc.)
- **date**: Publication date
- **class**: Label (0 for fake, 1 for real news)


## Model Performance

The implementation includes two machine learning algorithms:

| Model | Type | Strengths |
|-------|------|-----------|
| **Logistic Regression** | Linear Classifier | Fast training, interpretable, good baseline |
| **Decision Tree** | Tree-based Classifier | Handles non-linear patterns, easy to understand |

### Expected Performance:
- **Training Accuracy**: 90-95%
- **Test Accuracy**: 88-94%
- **Balanced Predictions**: Equal performance on both fake and real news




