# NewsTruthAI – Fake News Detection System

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-green)
![Flask](https://img.shields.io/badge/Framework-Flask-black)
![Accuracy](https://img.shields.io/badge/Reported_Accuracy-97.11%25-brightgreen)

## Project Overview

NewsTruthAI is a machine learning-based fake news
detection system designed to classify news articles
and headlines as real or fake using Natural Language
Processing (NLP).

The system utilizes character-level TF-IDF vectorization
and four classical machine learning algorithms to
achieve efficient text classification.

RidgeClassifier achieved the highest reported accuracy
of 97.11% and was selected for deployment through
a Flask-based web application.

## Project Objectives

- Detect potentially misleading news content.
- Develop an end-to-end NLP classification pipeline.
- Compare multiple machine learning algorithms.
- Identify the best-performing classification model.
- Provide a user-friendly web application.
- Integrate live news classification using an external API.
- Reduce computational requirements without relying on GPUs.

## Key Features

- Fake and real news classification
- Character-level TF-IDF vectorization
- Automated text preprocessing
- Multiple machine learning models
- Five-fold cross-validation
- Real-time text classification
- Live news API integration
- Lightweight CPU-based architecture
- Interactive Flask web application

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python 3.10 | Core programming language |
| Scikit-learn | Machine learning |
| Pandas | Data processing |
| NumPy | Numerical computation |
| TF-IDF | Text feature extraction |
| Flask | Backend web framework |
| HTML/Jinja2 | Web application interface |
| Matplotlib | Performance visualization |
| Seaborn | Statistical visualization |
| Pickle | Model serialization |
| NewsData.io API | Live news retrieval |

## Dataset

The project uses four custom news datasets:

| Dataset | Description |
|---------|-------------|
| random_dataset.csv | Mixed news dataset |
| manual_real_data.csv | Manually collected real news |
| manual_fake_data.csv | Manually written or collected fake news |
| new_real_news_data.csv | Additional real news for balancing |

### Classification Labels

- 0 = Fake News
- 1 = Real News

## Data Preprocessing

- Convert text to lowercase.
- Remove URLs, digits, emojis and HTML tags.
- Remove unnecessary special characters.
- Normalize excessive whitespace.
- Remove duplicate records.
- Encode classification labels.
- Apply dataset balancing when required.

## Feature Extraction

Character-level Term Frequency–Inverse Document
Frequency (TF-IDF) is used to convert textual
information into numerical feature vectors.

The system uses character n-grams ranging from
3 to 5 characters to capture writing patterns,
subword features and stylistic characteristics.

## Machine Learning Models

### RidgeClassifier

An L2-regularized linear classifier suitable for
high-dimensional text classification.

### LinearSVC

A linear support vector classifier designed for
efficient classification of textual data.

### Logistic Regression

A statistical machine learning algorithm used
for binary classification.

### SGDClassifier

A linear classifier optimized using stochastic
gradient descent with hinge loss.

## Model Performance

The models were evaluated using five-fold
cross-validation.

| Machine Learning Model | Reported Accuracy |
|------------------------|-------------------|
| RidgeClassifier | **97.11%** |
| LinearSVC | 96.60% |
| Logistic Regression | 95.42% |
| SGDClassifier | 95.24% |

Best Performing Model: **RidgeClassifier**

## System Architecture

```mermaid
flowchart TD
    A[News Dataset] --> B[Text Preprocessing]
    B --> C[Character-Level TF-IDF]
    C --> D[Machine Learning Models]
    D --> E[Model Evaluation]
    E --> F[RidgeClassifier]
    F --> G[Flask Web Application]
    H[User News Input] --> G
    I[NewsData.io API] --> G
    G --> J[Real or Fake Prediction]
```

## System Workflow

1. Collect real and fake news datasets.
2. Clean and preprocess textual information.
3. Extract character-level TF-IDF features.
4. Train four machine learning classifiers.
5. Evaluate models using cross-validation.
6. Select the best-performing model.
7. Serialize the trained model and vectorizer.
8. Integrate the model into a Flask application.
9. Classify user-entered news and live headlines.

## Model Evaluation

The project considers the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Five-Fold Cross-Validation

## Web Application

The Flask application provides two main functionalities:

### Manual News Classification

Users can enter news headlines or article text
and receive a real or fake classification.

### Live News Classification

The application retrieves current news headlines
through the NewsData.io API and generates
classification predictions for each headline.

## Model Deployment

The Flask backend loads the serialized model
and TF-IDF vectorizer:

- model.pkl
- tfidfvect.pkl

The application processes incoming text and
displays the predicted classification through
an HTML/Jinja2 interface.

## Hardware Requirements

- Processor: Intel i5 or equivalent
- Minimum RAM: 4 GB
- Recommended RAM: 8–16 GB
- GPU: Not required
- Operating System: Windows, Linux or macOS

## Project Outcome

NewsTruthAI demonstrates how classical machine
learning and Natural Language Processing can be
combined to develop a computationally efficient
fake news classification system.

The project achieved a reported cross-validation
accuracy of 97.11% using RidgeClassifier and
integrated the selected model into a Flask-based
web application.

## Limitations

The system generates predictions based on learned
textual patterns. It does not independently verify
factual claims against reliable evidence.

Predictions should not be treated as definitive
proof that a news article is real or fake.

## Future Enhancements

- Integration of BERT, DistilBERT and RoBERTa.
- Multilingual fake news detection.
- Larger and more diverse training datasets.
- Explainable AI using LIME and SHAP.
- Browser extension for news classification.
- Cloud-based application deployment.
- News credibility scoring.

## Project Documentation

[View Complete Project Report (PDF)](./Fake_News_Detection_Report.pdf)

## Original Project Repository

[NewsTruthAI – Original Group Repository](https://github.com/fnd754/NewsTruthAI)

## Academic Information

- Institution: Vellore Institute of Technology, Vellore
- School: School of Computer Science and Engineering
- Course: TARP (CSI3901)
- Domain: Machine Learning, NLP and Data Science

---

Leveraging Artificial Intelligence for Responsible
News Consumption and Misinformation Detection.
