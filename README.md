# Applied Machine Learning — Text Classification

Coursework notebook from my MSc: an end-to-end text classification workflow, from raw text to tuned models.

## What's in it

**Preprocessing.** Cleaning with SpaCy and clean-text: tokenization, lemmatization, stopword removal.

**Features.** Bag-of-Words (CountVectorizer) and TF-IDF with unigrams and bigrams, wrapped in sklearn pipelines so every experiment is reproducible.

**Models.** Logistic Regression, SGDClassifier and LinearSVC, tuned with GridSearchCV and compared across feature sets using classification reports and confusion matrices.

**Prototype.** A paragraph-level clarity classifier with labels generated from text-length heuristics.

## Files

`Applied_Machine_Learning_Final.ipynb` — the full workflow in one notebook.

## Stack

Python — scikit-learn, SpaCy (en_core_web_lg), pandas, numpy, matplotlib, clean-text.
