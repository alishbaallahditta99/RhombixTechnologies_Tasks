# Task 2: Twitter Sentiment Analysis

## Project Overview

This project focuses on developing a Twitter Sentiment Analysis system
using Natural Language Processing (NLP) and Machine Learning techniques.

The main objective is to analyze tweets and classify public opinions
into positive and negative sentiments. It also explores public sentiment
on specific topics and examines sentiment trends over time.

## Dataset

**Sentiment140 Dataset**

-   Source: [Kaggle -
    Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140)
-   Total records: 1.6 million tweets.
-   Label 0: Negative sentiment.
-   Label 4: Positive sentiment.
-   The dataset covers tweets collected between April and June 2009.

Note: The dataset does not contain a neutral sentiment class.

## Technologies and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   NLTK
-   TF-IDF
-   WordCloud
-   Hugging Face Transformers
-   PyTorch
-   Joblib

## Project Methodology

### 1. Data Loading

-   Load the Sentiment140 dataset.
-   Select relevant columns.
-   Create balanced samples for model training and analysis.

### 2. Text Preprocessing

-   Convert text to lowercase.
-   Remove URLs and user mentions.
-   Handle emojis and HTML entities.
-   Remove unnecessary punctuation and digits.
-   Remove stopwords while preserving negations.
-   Apply lemmatization.

### 3. Exploratory Data Analysis (EDA)

-   Analyze positive and negative sentiment distributions.
-   Visualize tweet lengths.
-   Generate word clouds.
-   Identify frequently used words in positive and negative tweets.

### 4. Feature Extraction

Apply TF-IDF (Term Frequency-Inverse Document Frequency) with unigram
and bigram features to convert text into numerical representations.

### 5. Model Development

Train and compare the following machine learning models:

-   Logistic Regression
-   Multinomial Naive Bayes
-   Linear Support Vector Machine (SVM)

### 6. Model Evaluation

Evaluate model performance using:

-   Accuracy
-   F1-score
-   Classification report
-   Confusion matrix

### 7. Topic-Based Sentiment Analysis

Analyze public sentiment for different topics using keyword-based
filtering and sentiment predictions.

### 8. Sentiment Trend Analysis

Explore sentiment patterns based on:

-   Daily sentiment trends.
-   Day-of-week sentiment.
-   Hourly sentiment patterns.

### 9. Advanced Models

The notebook also includes optional experiments with:

-   Twitter-RoBERTa pretrained sentiment model.
-   DistilBERT fine-tuning.

### 10. Model Saving and Prediction

Save the trained machine learning model using Joblib and use it to
predict sentiment for new tweets.

## Project Structure

``` text
Task2_Twitter_Sentiment_Analysis/
│
├── Twitter_Sentiment_Analysis.ipynb
├── README.md
│
├── images/
│   ├── eda_distribution.png
│   ├── eda_wordclouds.png
│   ├── eda_top_words.png
│   ├── topic_sentiment.png
│   └── sentiment_over_time.png
│
└── models/
    └── sentiment_model.joblib
```

Note: Images and model files are generated when the corresponding
notebook cells are executed. Include only files that you actually
generate.

## How to Run the Project

1.  Download the notebook from this repository.
2.  Open it using Google Colab or Jupyter Notebook.
3.  Download the Sentiment140 dataset from Kaggle.
4.  Upload the dataset CSV or ZIP file when requested.
5.  Install the required Python libraries.
6.  Execute the notebook cells sequentially.
7.  Review the visualizations, model evaluation, and sentiment
    predictions.

## Project Objectives

-   Understand public sentiment through Twitter data.
-   Apply Natural Language Processing techniques.
-   Develop and compare machine learning classification models.
-   Explore sentiment patterns across different topics.
-   Gain practical experience in text preprocessing and sentiment
    classification.

## Author

**Information Technology Graduate**

Interested in Artificial Intelligence, Machine Learning, Natural
Language Processing, and Data Analysis.

## Acknowledgment

This project was completed as part of an AI/ML internship task.
