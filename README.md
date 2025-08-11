# Fake News Detection using Logistic Regression and PCA

## Overview
This project detects whether news is real or fake using Natural Language Processing (NLP) techniques and Logistic Regression. PCA is applied for dimensionality reduction. A simple interactive interface is built with Gradio.

## Dataset
This project uses the **Fake News Dataset** provided by (https://www.kaggle.com/datasets/monal007/traindata).  
It contains labeled news articles for training and testing the model.  
Download it directly from Kaggle to run the project successfully.

## Technologies Used
- Python  
- pandas, numpy  
- nltk  
- scikit-learn  
- matplotlib  
- tqdm  
- gradio  
- Dataset: Kaggle Fake News Dataset  

## Steps
1. Load and preprocess the dataset (clean text, remove stopwords, apply stemming).  
2. Extract features using TF-IDF.  
3. Split the dataset into training and testing sets (80% / 20%).  
4. Train Logistic Regression before and after applying PCA.  
5. Compare results and deploy an interactive interface.

## Results
- Logistic Regression: ~98% accuracy on test data  
- Logistic Regression + PCA: ~97% accuracy on test data  
