# Applied-Machine-Learning

This project implements an end-to-end applied machine learning workflow focused on text preprocessing, feature engineering, model development, and evaluation across multiple classification tasks. The notebook demonstrates how traditional ML techniques can be combined with modern NLP tools to build reliable and interpretable text classification systems.

---

## 🔍 Project Objectives
- Clean and preprocess raw text data  
- Extract meaningful features using both Bag-of-Words and TF-IDF  
- Train and evaluate multiple ML classification models  
- Optimize performance using grid search  
- Build a modular and reproducible ML pipeline

---

## 🧠 Key Components

### **1. Data Preprocessing**
- Text cleaning using SpaCy and clean-text  
- Tokenization, lemmatization, stopword removal  
- Converting text into numerical representations

### **2. Feature Engineering**
- CountVectorizer (Bag-of-Words)  
- TF-IDF (unigrams, bigrams, custom parameters)  
- Pipeline-based transformations

### **3. Model Development**
Models used:
- Logistic Regression  
- SGDClassifier  
- LinearSVC  

Techniques:
- GridSearchCV for hyperparameter tuning  
- Classification report, accuracy, confusion-based evaluation  
- Comparative analysis across different feature sets

### **4. Prototype Classifier**
- Paragraph-level clarity classifier  
- Automated label generation using text-length heuristics  

---

## 📦 Technologies & Libraries

- **Python**  
- **Pandas**, **NumPy**  
- **Matplotlib**  
- **Scikit-learn** (LogisticRegression, LinearSVC, SGDClassifier, TfidfVectorizer, CountVectorizer, GridSearchCV)  
- **SpaCy** (en_core_web_lg)  
- **clean-text**

---

## 📁 Files
- `Applied_Machine_Learning_Final.ipynb` – Full notebook containing the complete workflow  
- Preprocessing, modelling, evaluation, and custom utilities included inside the notebook

---

## 🚀 Summary
This project demonstrates a fully reproducible machine learning workflow combining NLP preprocessing and classical ML models. It’s suitable as a reference for applied ML pipelines, text classification tasks, or as a foundation for production-ready classification systems.
