# Epileptic-siezure-detection
Epileptic siezure detection using following machine learning algorithms: SVM, CNN and LSTM
# Epileptic Seizure Detection using Machine Learning

## Project Overview

This project focuses on Epileptic Seizure Detection using Machine Learning and Deep Learning techniques. It uses EEG (Electroencephalogram) signal data to classify brain activity into different categories.

Three different algorithms are implemented and evaluated:

- Support Vector Machine (SVM)
- Convolutional Neural Network (CNN)
- Long Short-Term Memory (LSTM)

The objective is to explore how different machine learning and deep learning models perform on EEG signal classification.

## Objectives

- Analyze EEG signal data for seizure detection.
- Perform data preprocessing and feature scaling.
- Implement SVM for classification.
- Implement CNN to extract relevant patterns from EEG signals.
- Implement LSTM to learn sequential patterns in EEG data.
- Evaluate model performance using classification metrics.

## Dataset

**Dataset:** Epileptic Seizure Recognition

The dataset contains EEG signal recordings represented through numerical features.

- Each EEG sample contains 178 input features.
- The target column `y` represents the classification label.
- The unnecessary `Unnamed` column is removed during preprocessing.
- The dataset is divided into training and testing sets using an 80:20 split.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

## Project Workflow

### 1. Data Preprocessing

- Load the EEG dataset using Pandas.
- Remove the unnecessary `Unnamed` column.
- Separate input features (`X`) and target labels (`y`).
- Split the dataset into training and testing sets.
- Apply StandardScaler for feature scaling.

### 2. Support Vector Machine (SVM)

SVM is used to classify EEG signals by finding an optimal decision boundary between different classes.

**Implementation details:**
- Kernel: RBF (Radial Basis Function)
- C = 1.0
- Gamma = scale

**Evaluation metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 3. Convolutional Neural Network (CNN)

CNN is implemented to identify important patterns and features from EEG signals.

**Architecture:**
- Conv1D layer (32 filters)
- MaxPooling1D
- Conv1D layer (64 filters)
- MaxPooling1D
- Flatten layer
- Dense layer (64 neurons)
- Dropout (0.3)
- Softmax output layer (5 classes)

**Training configuration:**
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 10
- Batch Size: 32

### 4. Long Short-Term Memory (LSTM)

LSTM is a type of Recurrent Neural Network (RNN) designed to learn sequential patterns in data.

**Architecture:**
- LSTM layer (64 units)
- Dropout (0.3)
- LSTM layer (32 units)
- Dense layer (32 neurons)
- Softmax output layer (5 classes)

**Training configuration:**
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 10
- Batch Size: 32

## Model Evaluation

The models are evaluated using the following metrics:

| Metric | Description |
|---|---|
| Accuracy | Overall percentage of correct predictions |
| Precision | Correct positive predictions out of all positive predictions |
| Recall | Ability to identify actual positive samples |
| F1-score | Harmonic mean of precision and recall |
| Confusion Matrix | Comparison of actual and predicted classes |

The CNN and LSTM models also report test loss and test accuracy.

## How to Run the Project

### Option 1: Google Colab

1. Open the notebook using the link below.
2. Upload the `Epileptic Seizure Recognition.csv` dataset to Google Colab.
3. Update the dataset path if required.
4. Run all cells sequentially.

[Open Project in Google Colab](https://colab.research.google.com/github/Rohan555G/Epileptic-siezure-detection/blob/main/ML_Project(Epileptic_siezure_detection).ipynb)

### Option 2: Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/Rohan555G/Epileptic-siezure-detection.git
```

**2. Navigate to the project directory**

```bash
cd Epileptic-siezure-detection
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow jupyter
```

**4. Run the notebook**

```bash
jupyter notebook
```

Open `ML_Project(Epileptic_siezure_detection).ipynb` and execute the cells.

## Repository Structure

```text
Epileptic-siezure-detection/
│
├── ML_Project(Epileptic_siezure_detection).ipynb
├── Epileptic Seizure Recognition.csv
└── README.md
```

