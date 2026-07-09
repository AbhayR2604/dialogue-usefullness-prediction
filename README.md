# Dialogue Usefulness Prediction Using Machine Learning

## Project Overview

This project predicts the usefulness of chatbot dialogues using anonymised conversation data. The aim is to analyse dialogue-level features and build machine learning models that estimate how useful a chatbot interaction was based on student-chatbot conversation patterns.

The analysis was completed using R and RMarkdown, with the final output provided as an HTML report. The project demonstrates feature engineering, text analysis, statistical testing, predictive modelling, and model evaluation.

## Objectives

The project focuses on the following analytical goals:

1. Engineer useful features from dialogue interaction data.
2. Compare dialogue characteristics across different usefulness score groups.
3. Use visualisation and statistical testing to examine feature differences.
4. Build a baseline predictive model using engineered features.
5. Improve model performance through feature selection and alternative modelling approaches.
6. Evaluate model performance using validation data.
7. Generate predicted usefulness scores for unseen dialogue records.

## Tools and Technologies

- R
- RMarkdown
- dplyr
- ggplot2
- stringr
- lubridate
- randomForest
- Feature engineering
- Text analytics
- Machine learning
- Model evaluation
- HTML reporting

## Key Analysis Areas

### 1. Feature Engineering

Dialogue-level features were created from utterance-level conversation data. These features capture aspects such as dialogue length, student participation, word count, question count, and time span.

### 2. Exploratory Analysis

The engineered features were compared across usefulness score groups to identify patterns that may help explain why some chatbot interactions were rated as more useful than others.

### 3. Statistical Testing

Statistical testing was used to examine whether selected dialogue features showed meaningful differences between low-usefulness and high-usefulness dialogue groups.

### 4. Predictive Modelling

Machine learning models were built to predict dialogue usefulness scores using engineered features. The modelling process included baseline model development and model improvement.

### 5. Model Evaluation

Model performance was evaluated using validation data and relevant regression evaluation metrics. The aim was to compare model performance and identify whether improvements were achieved.

### 6. Test Prediction Output

The final model was used to generate predicted usefulness scores for test dialogue records. The prediction output is included as a CSV file.

## Skills Demonstrated

- Data cleaning and preprocessing
- Feature engineering
- Text-based feature extraction
- Exploratory data analysis
- Statistical testing
- Machine learning in R
- Random forest regression
- Model evaluation
- Predictive modelling
- RMarkdown reporting

## Files in This Repository

```text
dialogue-usefulness-prediction/
│
├── README.md
├── dialogue_Usefulness.Rmd
├── dialogue_Usefulness.html
└── predicted_usefulness_scores.csv
