# Loom Fault Classification Using Vibration Data

## Project Notebook

- Google Colab Notebook: link - https://colab.research.google.com/drive/1p_kOl1FAFX28wH-qeUkzxa-cgCsl5fQX?usp=sharing
  
## Project Overview
This project focuses on identifying possible loom machine faults using vibration audio recordings and Machine Learning.

The objective is to classify loom conditions into different categories based on extracted audio features.

## Dataset
The dataset contains vibration recordings collected from loom machines along with their corresponding technician labels.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Librosa
- Matplotlib
- Scikit-learn
- Random Forest Classifier

## Methodology
1. Loaded and explored the vibration dataset.
2. Standardized technician labels.
3. Extracted audio features such as RMS, Peak Amplitude, and Crest Factor.
4. Split the dataset into training and testing sets.
5. Trained a Random Forest Classifier.
6. Evaluated the model using accuracy and a confusion matrix.

## Model Evaluation
The model was evaluated using test accuracy and a confusion matrix.
 accuracy                           0.76        41

## Project Outcome
This project demonstrates how audio-based vibration features can be used with Machine Learning to identify potential loom faults and support predictive maintenance.

## Author
Shruti Sharma

B.Tech CSE (AI & ML)
