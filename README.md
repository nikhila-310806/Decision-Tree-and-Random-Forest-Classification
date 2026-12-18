# Decision-Tree-and-Random-Forest-Classification
Implementation and comparison of Decision Tree and Random Forest classification algorithms using the Breast Cancer Wisconsin dataset. Includes data exploration, train-test splitting, model training, accuracy evaluation, cross-validation, classification reports, confusion matrix, and feature importance analysis using Python and Scikit-learn.
# Decision Tree and Random Forest – Breast Cancer Classification

## Project Overview

This project implements and compares two Machine Learning classification algorithms: Decision Tree and Random Forest.

The models use the Breast Cancer Wisconsin dataset to classify tumors into two categories: Malignant and Benign.

The project is developed using Python, Pandas, Matplotlib, Seaborn, and Scikit-learn.

## Objective

To implement Decision Tree and Random Forest classification algorithms, evaluate their performance, and compare their accuracy using different evaluation techniques.

## Dataset

- **Dataset:** Breast Cancer Wisconsin Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Records:** 569
- **Input Features:** 30
- **Target Variable:** target
- **Classes:** Malignant and Benign

The dataset is loaded using `load_breast_cancer()` from Scikit-learn.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Work Performed

### 1. Dataset Loading and Exploration
- Loaded the Breast Cancer Wisconsin dataset.
- Converted the dataset into a Pandas DataFrame.
- Checked dataset shape and column names.
- Examined the first and last records.
- Used `info()` and `describe()` to understand the dataset.
- Checked missing values and duplicate records.
- Examined target class distribution.

### 2. Data Visualization
- Visualized the distribution of target values using a bar chart.
- Created a correlation heatmap to examine relationships between features.

### 3. Feature and Target Separation
- Separated the independent variables into `X`.
- Separated the target variable into `y`.

### 4. Train-Test Split
- Split the dataset into training and testing sets.
- Used 80% of the data for training and 20% for testing.
- Applied `random_state=42` and stratified splitting.

### 5. Decision Tree Classifier
- Created a Decision Tree Classifier.
- Trained the model using training data.
- Predicted values using test data.
- Calculated training and testing accuracy.
- Visualized the Decision Tree.
- Created another Decision Tree with a maximum depth of 3.
- Compared different tree depths: 2, 3, and 5.

### 6. Random Forest Classifier
- Created a Random Forest Classifier with 100 estimators.
- Trained the model using training data.
- Generated predictions on test data.
- Calculated Random Forest accuracy.

### 7. Model Accuracy Comparison
Compared Decision Tree and Random Forest using test accuracy.

| Model | Test Accuracy |
|---|---:|
| Decision Tree | 91.23% |
| Random Forest | 95.61% |

### 8. Feature Importance
- Extracted feature importance values from the Random Forest model.
- Sorted features according to their importance.
- Displayed the top 10 important features.
- Visualized the top 10 features using a horizontal bar chart.

### 9. Cross-Validation
- Applied 5-fold cross-validation.
- Calculated accuracy scores for both models.
- Compared their average cross-validation accuracy.

### 10. Classification Reports and Confusion Matrix
- Generated classification reports for both models.
- Examined precision, recall, and F1-score.
- Visualized the Random Forest confusion matrix.

## Model Performance Results

### Test Accuracy

- **Decision Tree:** 91.23%
- **Random Forest:** 95.61%

### Average 5-Fold Cross-Validation Accuracy

- **Decision Tree:** 91.73%
- **Random Forest:** 95.61%

Based on these recorded results, Random Forest achieved higher accuracy than the Decision Tree model.

## Project Structure

```text
Decision-Tree-and-Random-Forest-Classification/
│
├── Decision_Tree_and_Random_Forest1.ipynb
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open `Decision_Tree_and_Random_Forest1.ipynb` in Google Colab or Jupyter Notebook.
3. Run the notebook cells sequentially.
4. Observe the model predictions, accuracy scores, classification reports, and visualizations.

## Learning Outcomes

- Understood Decision Tree classification.
- Learned Random Forest classification.
- Practiced dataset exploration and visualization.
- Learned how to split data into training and testing sets.
- Evaluated classification models using accuracy.
- Understood 5-fold cross-validation.
- Learned how to identify important features.
- Compared the performance of two classification algorithms.

## Conclusion

This project demonstrates the implementation and comparison of Decision Tree and Random Forest classification algorithms using the Breast Cancer Wisconsin dataset.

Both models were evaluated using test accuracy and cross-validation. Random Forest achieved 95.61% test accuracy, while Decision Tree achieved 91.23% test accuracy.

**Note:** This project is for educational purposes only and is not intended for medical diagnosis.
