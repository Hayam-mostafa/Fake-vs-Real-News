# 📰 Fake News Detection using Logistic Regression and PCA

---

## 📌 Overview

This project detects whether a news article is **real or fake** using **Natural Language Processing (NLP)** and **Machine Learning techniques**.

It uses **Logistic Regression** as the main classifier and applies **PCA (Principal Component Analysis)** for dimensionality reduction.
An interactive interface is built using **Gradio** for real-time predictions.

---

## 📊 Dataset

The dataset used is the **Fake News Dataset** from Kaggle:
[https://www.kaggle.com/datasets/monal007/traindata](https://www.kaggle.com/datasets/monal007/traindata)

It contains labeled news articles used for training and testing the model.

---

## 🧠 Technologies Used

* Python
* pandas, numpy
* nltk (text preprocessing)
* scikit-learn (ML models, TF-IDF, PCA)
* matplotlib (visualization)
* tqdm
* gradio (interactive UI)

---

## ⚙️ Workflow

### 1️⃣ Data Preprocessing

* Load dataset
* Clean text (remove punctuation and special characters)
* Remove stopwords
* Apply stemming

---

### 2️⃣ Feature Extraction

* Convert text into numerical representation using **TF-IDF Vectorizer**

---

### 3️⃣ Model Training

* Split dataset into training and testing sets (80% / 20%)
* Train **Logistic Regression model**
* Train again after applying **PCA**

---

### 4️⃣ Dimensionality Reduction

* Apply **PCA** to reduce feature space
* Compare model performance before and after PCA

---

### 5️⃣ Deployment

* Build an interactive **Gradio interface**
* Enable real-time fake news prediction

---

## 📈 Results

* Logistic Regression: ~98% accuracy
* Logistic Regression + PCA: ~97% accuracy

PCA slightly reduces accuracy but improves efficiency and reduces dimensionality.

---

## 🎯 Project Goal

The goal of this project is to demonstrate how **Machine Learning + NLP** can be used to classify fake news, and how **dimensionality reduction techniques (PCA)** affect model performance in terms of accuracy and efficiency.
