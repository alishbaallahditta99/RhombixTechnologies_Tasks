# Fake News Detection System
**Rhombix Technologies — Machine Learning Internship, Month 4 — Task 1**

## Overview
Educational machine-learning text classifier predicting whether a news item resembles examples labelled `REAL` or `FAKE` in a labelled dataset. Compares Logistic Regression, Multinomial Naive Bayes and Random Forest using TF-IDF.

> **Important limitation:** This is not a fact-checking system. Predictions reflect patterns in training data and do not establish factual truth. Verify claims through reliable independent sources.

## Features
- Dataset loading from a public CSV with upload fallback
- Text cleaning and TF-IDF vectorisation
- Three classifiers and metric comparison
- Accuracy, precision, recall, F1-score, classification report and confusion matrix
- ROC-AUC/ROC curve where supported
- Saved model pipeline and metadata
- Gradio prediction interface
- Google Colab-first workflow

## Run
1. Open `notebooks/Fake_News_Detection_System.ipynb` in Google Colab.
2. Run cells in order.
3. The notebook downloads the default dataset; if unavailable, upload a labelled CSV.
4. Review actual metrics and test the Gradio interface.
5. Download generated model and evaluation artifacts.

## Dataset
Default source: https://raw.githubusercontent.com/GeorgeMcIntire/fake_real_news_dataset/master/fake_or_real_news.csv

Expected columns include a label (`FAKE`/`REAL`) and a text/article column; title/headline is optional. Check the dataset's original licence and terms before redistribution.

## Outputs
- `best_fake_news_model.joblib`
- `model_comparison.csv`
- `metadata.json`
- `class_distribution.png`
- `confusion_matrix.png`
- `roc_curve.png` (if available)

## Reproducibility
The split uses random seed 42 and stratified 80/20 train/test data. TF-IDF is fitted within each pipeline using training data only. The best F1 score on the test split is used to select the demo model; for rigorous research, select using validation/cross-validation and reserve an untouched final test set. Do not invent metrics; report only values produced by executing the notebook.

## Technologies
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Joblib, Gradio.

## Responsible use
Do not use predictions as sole evidence for reputational, legal, financial or other high-impact decisions. This is an educational baseline, not a news verification authority.
