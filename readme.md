# Iris Flower Classification 🌸

**Author:** Bharat Bhushan  
**Internship:** Data Science Intern at CodeAlpha (Task 1)

## Project Overview
This repository contains the code and analysis for the Iris Flower Classification project. The objective is to build a robust machine learning model capable of classifying the species of an Iris flower (*Setosa, Versicolor, or Virginica*) based on its morphological measurements. 

## Dataset
The project utilizes the classic **Iris Dataset** (`Iris.csv`), which includes 150 records with the following four features:
*   Sepal Length (cm)
*   Sepal Width (cm)
*   Petal Length (cm)
*   Petal Width (cm)

## Methodology
The workflow follows a rigorous statistical and machine learning pipeline:
1.  **Data Ingestion & Preprocessing:** Loading the data and verifying structural integrity (no missing values).
2.  **Exploratory Data Analysis (EDA):** Visualizing class distributions to ensure a balanced dataset for unbiased model training.
3.  **Model Selection & Training:** Implementing a **Random Forest Classifier**. As an ensemble learning method, Random Forest was selected for its high accuracy and inherent resistance to overfitting compared to single decision trees. The data was split using a standard 80/20 train-test partition.
4.  **Evaluation & Feature Importance:** Assessing model accuracy on unseen test data and extracting mathematical feature importance to understand the drivers behind the classification.

## Key Insights
The model achieved high classification accuracy on the testing set. Furthermore, the feature importance analysis conclusively demonstrated that **petal length** and **petal width** are the primary drivers for determining the species, significantly outweighing sepal dimensions in predictive power.

## Technologies Used
*   **Language:** Python
*   **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
*   **Environment:** Jupyter Notebook

## Repository Structure
*   `CodeAlpha_Task1_Iris.ipynb`: The complete Jupyter Notebook containing the code, visualizations, and analytical commentary.
*   `Iris.csv`: The dataset used for training and evaluation.