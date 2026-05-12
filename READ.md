# NLP and Sequence Modeling Mini Project

## Overview

This project demonstrates basic Natural Language Processing (NLP) and sequence modeling techniques using Python.

The project includes:
- Text preprocessing
- Text vectorization
- Baseline machine learning model
- LSTM sequence model
- Attention and Transformer concepts

---

## Dataset

Dataset Used:
customer_support_text_classification.csv

The dataset contains customer support messages and sentiment labels.

---

## Tasks Performed

### Task 1: Dataset Understanding
- Number of records
- Target classes
- Sample text records
- Average text length
- Class distribution

### Task 2: Text Preprocessing
- Lowercasing
- Removing special characters
- Tokenization
- Stopword removal
- Padding sequences

### Task 3: Text Vectorization
Implemented:
- TF-IDF Vectorization
- Tokenizer-based sequences

### Task 4: Baseline Model
Implemented:
- Logistic Regression with TF-IDF

Evaluation Metrics:
- Accuracy
- Classification Report
- Confusion Matrix

### Task 5: Sequence Model
Implemented:
- LSTM Model

Architecture:
- Embedding Layer
- LSTM Layer
- Dense Output Layer

### Task 6: Attention and Transformer Reflection
Conceptual explanation of:
- RNN limitations
- LSTM memory
- Attention mechanism
- Transformers

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- NLTK

---

## How to Run

Install required libraries:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## Results

Results are stored inside the `results/` folder.