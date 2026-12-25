# Automated Essay Scoring Using NLP and Machine Learning

## Rhombix Technologies -- Machine Learning Internship

**Month 3 \| Task 1**

## Project Overview

This project implements an Automated Essay Scoring (AES) system using
Natural Language Processing (NLP) and Machine Learning. It analyzes
student-written essays and predicts scores using textual patterns and
writing characteristics.

## Objectives

-   Develop an automated essay scoring system using NLP.
-   Extract textual and numerical writing features.
-   Train a machine-learning model to predict essay scores.
-   Evaluate performance using QWK, MAE, and RMSE.
-   Predict scores for new essays.

## Dataset

**Dataset:** Automated Essay Scoring 2.0\
**Source:** [Hugging Face -- Automated Essay Scoring
2.0](https://huggingface.co/datasets/jatinmehra/Automated-Essay-Scoring-2.0)

The loaded dataset contains **17,307 essays** with these columns:

  Column        Description
  ------------- ----------------------------
  `essay_id`    Unique essay identifier
  `full_text`   Complete essay text
  `score`       Human-assigned essay score

## Technologies and Libraries

-   Python and Google Colab
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   Scikit-learn
-   Natural Language Processing (NLP)
-   TF-IDF Vectorization
-   Ridge Regression
-   Joblib

## Methodology

### 1. Data Exploration

-   Inspect dataset shape, missing values, duplicates, and score
    distribution.
-   Analyze essay lengths and descriptive statistics.

### 2. Data Preparation

-   Remove records with missing or empty essay text or scores.
-   Convert scores to integer values.
-   Split the data into stratified training and testing subsets.

### 3. Writing Feature Extraction

The system extracts: - Word count and sentence count - Average word
length - Vocabulary diversity - Average sentence length - Paragraph
count - Comma and punctuation counts - Uppercase character count -
Exclamation mark count

### 4. TF-IDF Feature Engineering

The model combines word-level TF-IDF, character-level TF-IDF, and
numerical writing features.

### 5. Model Training

Ridge Regression learns the relationship between essay features and
human-assigned scores.

### 6. Model Evaluation

-   **Quadratic Weighted Kappa (QWK):** Measures agreement between
    predicted and human-assigned scores.
-   **Mean Absolute Error (MAE):** Measures average absolute prediction
    error.
-   **Root Mean Squared Error (RMSE):** Measures the magnitude of
    prediction errors.

### 7. Essay Score Prediction

The trained pipeline accepts a new essay, extracts the same writing
features, and returns an estimated score.

## Project Workflow

1.  Load and explore the dataset.
2.  Prepare essay text and score labels.
3.  Extract numerical writing features.
4.  Generate TF-IDF representations.
5.  Train the Ridge Regression model.
6.  Evaluate model performance.
7.  Visualize actual and predicted scores.
8.  Predict scores for new essays.
9.  Save the trained model and evaluation results.

## Project Structure

``` text
Month_3_Automated_Essay_Scoring/
├── Automated_Essay_Scoring.ipynb
├── essay_scoring_outputs/
│   ├── automated_essay_scoring_model.pkl
│   └── model_evaluation_results.csv
├── README.md
└── requirements.txt
```

*Ensure the folder and filenames match the files generated in your final
project.*

## Installation

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## How to Run

1.  Clone or download the project repository.
2.  Open `Automated_Essay_Scoring.ipynb` in Google Colab or Jupyter
    Notebook.
3.  Upload `train.csv` when prompted.
4.  Run the notebook cells sequentially.
5.  Review the evaluation metrics and visualizations.
6.  Test the model using a new essay.

## Outputs

The notebook is designed to generate: - Essay score distribution chart -
Essay length distribution chart - Actual vs. predicted score plot -
Prediction error distribution - QWK, MAE, and RMSE evaluation metrics -
Saved trained model and evaluation-results CSV - Predicted score for a
sample essay

## Applications

-   Automated academic essay assessment
-   Educational assessment support
-   Writing analysis and student evaluation
-   NLP-based educational applications

## Limitations

The predicted score is an estimate based on patterns learned from the
training dataset. It should support, rather than replace, human
assessment. The model may not fully capture creativity, factual
accuracy, argument quality, or every aspect of writing.

## Internship Information

-   **Organization:** Rhombix Technologies
-   **Program:** Machine Learning Internship
-   **Month:** 3
-   **Task:** Task 1 -- Automated Essay Scoring
-   **Domain:** Machine Learning and Natural Language Processing

## Author

**Alishba Allah Ditta**\
GitHub: [alishbaallahditta99](https://github.com/alishbaallahditta99)

------------------------------------------------------------------------

*Developed as part of the Rhombix Technologies Machine Learning
Internship.*
