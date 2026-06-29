# IRIS FLOWER CLASSIFICATION PROJECT

*Intern Details

Intern Name : BOGGULA SRINIDHI

Intern ID : CA/DF1/176445

College Name : Malla Reddy Engineering College for Women

Duration : 1st July 2026 - 30th July 2026

Project Name : Iris Flower Classification using Machine Learning


1. Introduction

Machine Learning is a field of Artificial Intelligence that enables systems to learn patterns from data and make intelligent predictions. Classification is one of the most common supervised learning techniques used to categorize data into predefined classes.

In this project, the Iris Flower Dataset obtained from Kaggle is used to classify iris flowers into three species: Iris-setosa, Iris-versicolor, and Iris-virginica. The classification is performed using the Random Forest Classifier algorithm available in Scikit-learn. The project demonstrates the complete machine learning workflow including data preprocessing, model training, testing, evaluation, and prediction.

2. Objective

The main objectives of this project are:

* Understand the fundamentals of machine learning classification.
* Analyze the Iris Flower Dataset.
* Perform data preprocessing and feature selection.
* Train a classification model using Scikit-learn.
* Predict flower species based on flower measurements.
* Evaluate model performance using accuracy metrics.
* Gain hands-on experience with machine learning model development.

3. Dataset Description

The dataset used in this project was downloaded from Kaggle:

Dataset Name: Iris.csv Dataset

Dataset Source:
https://www.kaggle.com/datasets/saurabh00007/iriscsv

* Dataset Attributes

| Attribute     | Description                       |
| ------------- | --------------------------------- |
| Id            | Unique identifier for each record |
| SepalLengthCm | Length of sepal in centimeters    |
| SepalWidthCm  | Width of sepal in centimeters     |
| PetalLengthCm | Length of petal in centimeters    |
| PetalWidthCm  | Width of petal in centimeters     |
| Species       | Iris flower species               |

**Target Classes

* Iris-setosa
* Iris-versicolor
* Iris-virginica

**Dataset Statistics

* Total Records: 150
* Total Features: 4 (excluding Id and Species)
* Number of Classes: 3
* Dataset Type: Structured CSV Dataset

The dataset contains measurements of iris flowers that are used to predict the species of each flower.


4. Tools and Technologies Used

| Tool                     | Purpose                             |
| ------------------------ | ----------------------------------- |
| Python                   | Programming Language                |
| Pandas                   | Data Manipulation and Analysis      |
| NumPy                    | Numerical Computation               |
| Scikit-learn             | Machine Learning Model Development  |
| Random Forest Classifier | Classification Algorithm            |
| Matplotlib               | Data Visualization                  |
| VS Code                  | Development Environment             |
| GitHub                   | Version Control and Project Hosting |


5. Data Preprocessing

The following preprocessing steps were performed:

* Imported the Iris CSV dataset into Python.
* Examined dataset structure and column information.
* Removed the Id column as it does not contribute to classification.
* Selected feature variables and target variable.
* Checked for missing values and inconsistencies.
* Split the dataset into training and testing sets using an 80:20 ratio.
* Prepared the data for machine learning model training.


6. Exploratory Data Analysis

6.1 Dataset Overview

The Iris dataset consists of flower measurements belonging to three different species.

Observation

* Dataset contains 150 flower samples.
* Each sample contains four measurement features.
* Dataset is balanced across the three species.

6.2 Species Distribution Analysis

The frequency of each flower species was analyzed.

Observation

* Iris-setosa: 50 samples
* Iris-versicolor: 50 samples
* Iris-virginica: 50 samples

The dataset is evenly distributed among all classes.

6.3 Feature Analysis

The relationship between sepal and petal measurements was studied.

Observation

* Petal measurements provide strong separation between species.
* Sepal measurements also contribute to classification accuracy.
* Distinct feature patterns exist among the three species.

6.4 Missing Value Analysis

The dataset was examined for missing values.

Observation

* No missing values were found.
* Dataset was clean and ready for model training.

6.5 Dataset Summary

Overall dataset characteristics were reviewed.

 Observation

* High-quality dataset.
* Balanced class distribution.
* Suitable for supervised classification tasks.


7. Model Development

*Algorithm Used

Random Forest Classifier

 Model Building Steps

1. Loaded the dataset using Pandas.
2. Defined feature variables:

   * SepalLengthCm
   * SepalWidthCm
   * PetalLengthCm
   * PetalWidthCm
3. Defined target variable:

   * Species
4. Split data into training and testing datasets.
5. Trained the Random Forest model.
6. Generated predictions on testing data.
7. Evaluated model performance.


8. Evaluation Metrics

The following metrics were used:

* Accuracy Score
* Classification Report
* Confusion Matrix

 Results Obtained

Accuracy: 100%

Confusion Matrix:

[[10 0 0]
[0 9 0]
[0 0 11]]

The model correctly classified all testing samples.

9. Data Visualization

The following visualizations can be generated:

* Species Distribution Bar Chart
* Sepal Length Distribution Histogram
* Petal Length Distribution Histogram
* Pair Plot of Features
* Correlation Heatmap
* Feature Importance Plot

These visualizations help understand feature relationships and class separation.


10. Results

The project successfully:

* Loaded and processed the Iris dataset from Kaggle.
* Trained a Random Forest classification model.
* Classified iris flowers into three species.
* Achieved 100% prediction accuracy on the testing dataset.
* Generated evaluation metrics including classification report and confusion matrix.


11. Conclusion

The Iris Flower Classification project successfully demonstrated the application of machine learning techniques for classification tasks. Using the Kaggle Iris dataset and the Random Forest Classifier, the model accurately predicted flower species based on sepal and petal measurements. The project provided practical experience in data preprocessing, model training, evaluation, and interpretation of machine learning results.

12. Future Scope

* Compare Random Forest with Decision Tree, KNN, and SVM algorithms.
* Build an interactive web application for flower species prediction.
* Deploy the model using Flask or Streamlit.
* Integrate real-time user input for predictions.
* Explore advanced machine learning and deep learning approaches.


12. References

1. Kaggle Iris Dataset:
   https://www.kaggle.com/datasets/saurabh00007/iriscsv

2. Python Documentation

3. Pandas Documentation

4. NumPy Documentation

5. Scikit-learn Documentation

6. Matplotlib Documentation

7. Machine Learning Classification Resources



13. Output of the Project

    <img width="1637" height="920" alt="image" src="https://github.com/user-attachments/assets/04cc9447-ed34-4d1d-89e0-35aceae4e477" />




