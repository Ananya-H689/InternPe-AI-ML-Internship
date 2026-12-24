# Breast Cancer Classification using Deep Learning

## Project Overview

This project focuses on classifying breast tumors as **Benign** or **Malignant** using a Deep Learning model built with TensorFlow and Keras.

The model is trained on the Breast Cancer Wisconsin Dataset and learns patterns from various medical features to accurately classify tumors. The project demonstrates the complete Deep Learning workflow, including data preprocessing, feature scaling, neural network design, training, evaluation, visualization, and prediction.

---

# Dataset

**Dataset:** Breast Cancer Wisconsin Dataset (Scikit-Learn)

### Features

The dataset contains 30 numerical features describing characteristics of breast cell nuclei, including:

- Mean Radius
- Mean Texture
- Mean Perimeter
- Mean Area
- Mean Smoothness
- Mean Compactness
- Mean Concavity
- Mean Symmetry
- Fractal Dimension
- And several additional derived features.

### Target

- 0 → Malignant Tumor
- 1 → Benign Tumor

---

# Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- TensorFlow
- Keras

---

# Deep Learning Workflow

## 1. Data Collection

- Loaded the Breast Cancer dataset from Scikit-Learn
- Explored dataset contents
- Converted the dataset into a Pandas DataFrame

---

## 2. Data Exploration

Performed exploratory analysis by:

- Displaying dataset information
- Checking missing values
- Viewing statistical summaries
- Analyzing target class distribution
- Comparing feature averages for both classes

---

## 3. Data Preprocessing

Prepared the data before training.

### Steps Performed

- Feature and Target Separation
- Train-Test Split
- Standardization using StandardScaler

Feature scaling improves neural network performance and speeds up convergence.

---

## 4. Building the Artificial Neural Network

The Deep Learning model was built using TensorFlow and Keras.

Model Architecture:

- Flatten Input Layer
- Dense Hidden Layer (20 neurons, ReLU activation)
- Output Layer (2 neurons, Sigmoid activation)

The model was compiled using:

- Adam Optimizer
- Sparse Categorical Crossentropy Loss
- Accuracy Metric

---

## 5. Model Training

The Artificial Neural Network was trained for multiple epochs using the training dataset.

During training:

- Training Accuracy was monitored
- Validation Accuracy was monitored
- Training Loss was monitored
- Validation Loss was monitored

---

## 6. Model Evaluation

The trained model was evaluated using the testing dataset.

Performance evaluation included:

- Test Accuracy
- Prediction Probabilities
- Class Prediction using Argmax

---

## 7. Prediction System

A predictive system was developed to classify new patient data.

The workflow includes:

- Accepting patient measurements
- Standardizing input features
- Predicting tumor class
- Displaying whether the tumor is Benign or Malignant

---

# Project Screenshots

## Accuracy Graph

![Accuracy Graph](accuracy_graph.png)

---

## Loss Graph

![Loss Graph](loss_graph.png)

---

## Prediction Output

![Prediction Output](prediction_output.png)

---

# Repository Structure

```text
Task-04-Breast-Cancer-Classification/
│
├── Breast_Cancer_Classification_Ananya_Hebbar.ipynb
├── README.md
├── breast_cancer_data.csv
├── accuracy_graph.png
├── loss_graph.png
├── prediction_output.png
└── breast_cancer_model.keras
```

---

# Results

✅ Successfully loaded and explored the Breast Cancer dataset

✅ Performed data preprocessing and feature standardization

✅ Built an Artificial Neural Network using TensorFlow and Keras

✅ Trained the model using the training dataset

✅ Visualized Training Accuracy and Loss

✅ Evaluated the model on unseen testing data

✅ Classified tumors as Benign or Malignant

✅ Developed a predictive system for new patient data

---

# Future Improvements

- Train deeper neural network architectures
- Apply Hyperparameter Tuning
- Perform Cross Validation
- Deploy the model as a web application using Streamlit or Flask
- Integrate real-time prediction for healthcare applications

---

# Author

**Ananya Hebbar**

AI/ML Intern – InternPe
