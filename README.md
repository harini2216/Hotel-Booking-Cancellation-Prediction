# Hotel-Booking-Cancellation-Prediction
Machine Learning project to predict hotel booking cancellations

## Project Overview
This project uses Machine Learning to predict whether a hotel booking will be cancelled or not.

The Random Forest Classifier is used to analyze hotel booking information and predict cancellation outcomes.

## Objectives
- Analyze hotel booking data.
- Perform Exploratory Data Analysis (EDA).
- Visualize booking cancellation patterns.
- Preprocess data for Machine Learning.
- Build a Random Forest classification model.
- Evaluate model performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Algorithm
Random Forest Classifier

## Project Workflow
1. Data Collection
2. Data Loading
3. Data Cleaning and Validation
4. Exploratory Data Analysis
5. Data Preprocessing
6. Train-Test Split
7. Model Building
8. Model Training
9. Model Evaluation
10. Prediction

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC Score

## Results
Tested on 17,480 bookings (20% of the data, after removing duplicates).

- Accuracy: 84.6% (always predicting "not cancelled" would give about 72.5%)
- Precision (cancelled): 0.77
- Recall (cancelled): 0.62
- F1-score (cancelled): 0.69
- ROC-AUC: 0.91

Lead time was the most important feature in the Random Forest model.

## Conclusion
This project demonstrates how Machine Learning can be used to predict hotel booking cancellations and identify patterns in hotel reservation data.
