# CodeAlpha-Disease-Prediction-From-Medical-Data-Parkinson-Disease-
Machine Learning model for early Parkinson's Disease prediction using biomedical voice measurements and speech signal analysis.
# Parkinson's Disease Prediction using Machine Learning

## Project Overview

This project uses Machine Learning techniques to predict whether a person has Parkinson's Disease based on various biomedical voice measurements. Parkinson's Disease is a progressive neurological disorder that affects movement and speech. Since voice impairment is one of the early symptoms, voice-based features can be used for early detection.

The model analyzes multiple vocal frequency, amplitude variation, noise ratio, and nonlinear dynamic features extracted from speech recordings to classify individuals as either healthy or affected by Parkinson's Disease.

---

## Dataset Information

The dataset contains voice recordings of individuals along with several extracted speech signal features.

### Target Variable

| Variable | Description |
|----------|-------------|
| status | 1 = Parkinson's Disease, 0 = Healthy |

---

## Features Used

### Frequency-Based Features
- MDVP:Fo(Hz) – Average vocal fundamental frequency
- MDVP:Fhi(Hz) – Maximum vocal fundamental frequency
- MDVP:Flo(Hz) – Minimum vocal fundamental frequency

### Jitter Features (Frequency Variation)
- MDVP:Jitter(%)
- MDVP:Jitter(Abs)
- MDVP:RAP
- MDVP:PPQ
- Jitter:DDP

### Shimmer Features (Amplitude Variation)
- MDVP:Shimmer
- MDVP:Shimmer(dB)
- Shimmer:APQ3
- Shimmer:APQ5
- MDVP:APQ
- Shimmer:DDA

### Noise Measures
- NHR (Noise-to-Harmonic Ratio)
- HNR (Harmonic-to-Noise Ratio)

### Nonlinear Dynamic Measures
- RPDE
- DFA
- D2

### Frequency Variation Measures
- spread1
- spread2
- PPE

---

## Machine Learning Workflow

1. Data Collection
2. Data Preprocessing
   - Handling missing values
   - Feature scaling
   - Data cleaning
3. Exploratory Data Analysis (EDA)
4. Train-Test Split
5. Model Training
6. Model Evaluation
7. Disease Prediction

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
