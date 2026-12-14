# Weather Prediction Using Decision Tree

## Project Overview

This project is part of my Machine Learning learning journey. I started by understanding probability and Bayes' Theorem, explored the Naive Bayes algorithm, and then moved towards Decision Trees.

In this project, I built a Machine Learning model using a Decision Tree Classifier to predict whether a person should play based on weather conditions.

The model learns patterns from weather-related features and makes predictions using the training data.

## Learning Journey

My learning journey followed these steps:

1. Understanding Probability
2. Learning Conditional Probability
3. Understanding Bayes' Theorem
4. Exploring the Naive Bayes Algorithm
5. Understanding Decision Trees
6. Building a Weather Prediction Model

## Dataset Description

The dataset contains weather-related information.

| Feature | Description |
|---|---|
| Outlook | Weather condition (Sunny, Rainy, Overcast) |
| Temperature | Temperature condition |
| Humidity | Humidity level |
| Windy | Whether it is windy |
| Play | Whether to play (Yes/No) |

**Target Variable:** `Play`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Import Libraries

Imported the required Python libraries for data handling and Machine Learning.

### 2. Load the Dataset

Loaded the Excel dataset using Pandas.

```python
import pandas as pd

df = pd.read_excel('/content/weather_forecast.xlsx')
```

### 3. Data Preprocessing

Converted categorical columns into numerical values using One-Hot Encoding.

```python
df = pd.get_dummies(
    df,
    columns=["Outlook", "Temperature", "Humidity", "Windy"],
    dtype='int'
)
```

### 4. Separate Features and Target

- X: Input features
- y: Target variable (`Play`)

```python
X = df.drop('Play', axis=1)
y = df['Play'].map({'Yes': 1, 'No': 0})
```

### 5. Split the Dataset

Split the dataset into training and testing sets.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=32
)
```

### 6. Build the Decision Tree Model

Trained the Decision Tree Classifier using the training data.

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier(random_state=32)
model.fit(X_train, y_train)
```

### 7. Make Predictions

```python
y_pred = model.predict(X_test)
```

### 8. Model Evaluation

Evaluated the model using:

- Accuracy Score
- Confusion Matrix
- Classification Report

```python
from sklearn.metrics import (
    accuracy_score,
    confusion_matrix,
    classification_report
)

print("Accuracy:", accuracy_score(y_test, y_pred))
print("Confusion Matrix:")
print(confusion_matrix(y_test, y_pred))
print("Classification Report:")
print(classification_report(y_test, y_pred))
```

## What I Learned

- How probability is used in Machine Learning.
- How Bayes' Theorem works.
- The basic concept of Naive Bayes.
- How Decision Trees make decisions.
- How to preprocess categorical data.
- How to split datasets into training and testing sets.
- How to train and evaluate a Machine Learning model.

## Key Takeaway

This project helped me understand how Machine Learning algorithms learn from data and make predictions.

My journey from Naive Bayes to Decision Trees gave me a better understanding of how different algorithms approach prediction problems.

**Learning Machine Learning one concept and one project at a time!**

## Future Improvements

- Test the model with more data.
- Visualize the Decision Tree.
- Compare Decision Tree with Naive Bayes.
- Try different model parameters.
- Improve model evaluation using cross-validation.

---

**Author:** Raja Mohan Reddy V.

**GitHub:** https://github.com/vraja10/Weather-Prediction-Decision-ml.git