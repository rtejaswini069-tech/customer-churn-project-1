# customer-churn-project-1

# Train and Evaluate Baseline Models:

## 1. Project Overview

This task focuses on training and evaluating baseline Machine Learning models for the Customer Churn Prediction project.

The main objective is to establish baseline performance by comparing two classification models: Logistic Regression and Majority Classifier.

The dataset is divided into training and testing sets before preprocessing to avoid data leakage and ensure reliable model evaluation.

## 2. Objectives

- Split the dataset into training and testing sets before preprocessing.
- Perform preprocessing using the training data.
- Apply suitable encoding techniques to categorical variables.
- Train a Logistic Regression classification model.
- Train a Majority Classifier baseline model.
- Generate predictions using the test dataset.
- Compare the performance of both models.
- Evaluate the models using accuracy, precision, recall, and F1-score.

## 3. Tools and Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- One-Hot Encoding
- Logistic Regression
- Dummy Classifier
- GitHub

## 4. Project Workflow

### Step 1: Load the Dataset

Imported the Customer Churn dataset using Pandas and examined the available customer records and columns.

### Step 2: Separate Input and Target Variables

Separated the independent variables (customer information) and the dependent variable (Churn).

Removed unnecessary identifier columns such as Customer ID from the input features.

### Step 3: Split the Dataset Before Preprocessing

Divided the dataset into training and testing sets.

- Training data: 80%
- Testing data: 20%

The split was performed before preprocessing to prevent data leakage.

### Step 4: Data Preprocessing

Performed preprocessing using the training data.

Applied One-Hot Encoding to convert categorical variables into numerical values. Ensured that the encoder was fitted on training data and applied to testing data.

### Step 5: Train Logistic Regression Model

Created and trained a Logistic Regression classification model using the preprocessed training dataset.

### Step 6: Train Majority Classifier Baseline

Created a Majority Classifier using Scikit-learn's DummyClassifier with the most_frequent strategy.

This model predicts the most frequently occurring class in the training dataset and provides a simple baseline for comparison.

### Step 7: Generate Predictions

Generated predictions from both Logistic Regression and Majority Classifier using the test dataset.

### Step 8: Evaluate Model Performance

Evaluated both models using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score

### Step 9: Compare Baseline Models

Compared Logistic Regression performance against the Majority Classifier to understand whether the trained model performs better than a simple majority-class prediction.

## 5. Models Used

### A. Logistic Regression

Logistic Regression is a supervised Machine Learning classification algorithm used to predict whether a customer will churn or not.

### B. Majority Classifier

Majority Classifier is a simple baseline model that always predicts the most frequently occurring class in the training dataset.

It helps establish a reference performance for evaluating the Logistic Regression model.

## 6. Evaluation Metrics

| Metric | Description |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions. |
| Precision | Measures the correctness of positive churn predictions. |
| Recall | Measures how many actual churn customers are correctly identified. |
| F1-Score | Balances precision and recall. |

## 7. Expected Results

- Dataset should be split successfully before preprocessing.
- Preprocessing should be performed without data leakage.
- Logistic Regression model should train successfully.
- Majority Classifier should train successfully.
- Predictions should be generated for both models.
- Accuracy, Precision, Recall, and F1-Score should be displayed.
- Performance comparison between both models should be completed.

## 8. Assumptions

- The dataset contains customer-related information.
- The target variable is Churn.
- Customer ID is an identifier and is excluded from prediction features.
- Churn is treated as a classification problem.
- The majority baseline predicts the most frequent class in the training data.
- The same test dataset is used to evaluate both models.

## 9. Limitations

- Logistic Regression may not capture complex relationships between customer features.
- Majority Classifier does not learn customer-specific churn patterns.
- Imbalanced datasets may result in misleading accuracy scores.
- Model performance depends on dataset quality and preprocessing.
- Further model improvement may be required to achieve better churn prediction performance.

## 10. Conclusion

In this task, two baseline classification models, Logistic Regression and Majority Classifier, are trained and evaluated using the Customer Churn dataset.

The dataset is split before preprocessing to prevent data leakage.

Both models are evaluated using Accuracy, Precision, Recall, and F1-Score. Their performance is compared to understand whether Logistic Regression provides better predictive results than the simple majority baseline.

This task establishes a foundation for further Machine Learning model development and improvement.

## 11. Future Enhancements

- Experiment with additional classification algorithms.
- Improve model performance through feature engineering.
- Handle class imbalance where necessary.
- Perform hyperparameter tuning.
- Compare additional models using suitable evaluation metrics.

## 12. Author

Customer Churn Prediction 1

**Technologies:** Python, Pandas, NumPy, Scikit-learn, Jupyter Notebook.
