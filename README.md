# Email Spam Detection using NLP & Machine Learning

A Machine Learning-based email spam classification system built using Python and Scikit-Learn. The project automatically classifies messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques and a Multinomial Naive Bayes classifier.

## Features

* Text preprocessing and label encoding
* Bag-of-Words feature extraction using CountVectorizer
* Binary classification using Multinomial Naive Bayes
* Model evaluation using Accuracy, Precision, Recall, and Confusion Matrix
* Real-time prediction of unseen messages

## Tech Stack

* Python
* Pandas
* Scikit-Learn
* CountVectorizer
* Jupyter Notebook / Google Colab

## Dataset

* UCI SMS Spam Collection Dataset
* Total Messages: 5,574
* Spam Messages: 747
* Ham Messages: 4,827

## Machine Learning Pipeline

1. Data Loading and Exploration
2. Label Encoding
3. Text Preprocessing
4. Feature Extraction using Bag-of-Words
5. Train-Test Split
6. Model Training using Multinomial Naive Bayes
7. Performance Evaluation
8. Real-Time Prediction

## Results

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 98.57% |
| Precision | 97.8%  |
| Recall    | 96.5%  |

The model achieved high accuracy while maintaining a low false-positive rate, making it effective for spam detection tasks.

## Future Improvements

* TF-IDF Vectorization
* Word Embeddings (Word2Vec, GloVe)
* Deep Learning Models (LSTM)
* Transformer-based Models (BERT)
* Multi-language Spam Detection

## Author

**Niharika Saini**

* LinkedIn: https://www.linkedin.com/in/niharika-saini19/
* GitHub: https://github.com/NiharikaSaini19
