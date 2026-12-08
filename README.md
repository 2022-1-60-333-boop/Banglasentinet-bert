# Banglasentinet-bert
A Bangla NLP machine learning project for sentiment polarity and emotion classification using mBERT and BanglaBERT.

# BanglaSentiNet: Bangla Sentiment and Emotion Classification

## Project Overview

BanglaSentiNet is a Machine Learning project that focuses on Bangla text classification. The main goal is to identify the sentiment polarity and emotion expressed in Bangla comments using Transformer-based models.

This project compares two pretrained language models:
- Multilingual BERT (mBERT)
- BanglaBERT

## Project Objectives

The project has two main tasks:

**1. Sentiment Polarity Classification**

Classifies Bangla comments into five categories:
- Strongly Negative
- Weakly Negative
- Neutral
- Weakly Positive
- Strongly Positive

**2. Emotion Classification**

Classifies Bangla comments into seven categories:
- Anger
- Disgust
- Fear
- Happy
- Neutral
- Sadness
- Surprise

## Dataset

- Dataset: BanglaSentiNet
- Original records: 28,000
- Records after cleaning: 27,949
- Language: Bangla
- Train/Validation/Test split: 70% / 15% / 15%
- Random seed: 42

Dataset source: [BanglaSentiNet – Mendeley Data](https://data.mendeley.com/datasets/5xcn9tb97k/1)

## Models Used

1. Multilingual BERT (mBERT)
2. BanglaBERT

Both models are fine-tuned for sentiment polarity and emotion classification.

## Experimental Results

| Task | Model | Accuracy | Macro F1 |
|---|---|---:|---:|
| Polarity | mBERT | 65.11% | 63.23% |
| Polarity | BanglaBERT | 81.76% | 80.18% |
| Emotion | mBERT | 63.27% | 63.24% |
| Emotion | BanglaBERT | 80.30% | 79.79% |

BanglaBERT achieved better performance than mBERT in both classification tasks.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Kaggle GPU (Tesla T4)

## Project Workflow

1. Dataset loading
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Label encoding
5. Stratified train/validation/test splitting
6. Tokenization
7. Model fine-tuning
8. Model evaluation
9. Performance comparison
10. Error analysis

## Project Files

- `CSE475_Fall2026_Group_03.ipynb` – Complete machine learning notebook.
- `CSE475_Fall26_Group03.pdf` – Project report.
- `requirements.txt` – Required Python libraries.
- `results/` – Model evaluation visualizations.

## Kaggle Notebook

[View the complete project on Kaggle](https://www.kaggle.com/code/mdmuntasirahmed/cse475-fall2026-group-03)

## Author

**MD. Muntasir Ahmed Rifat**

Student ID: 2022-1-60-333

Course: CSE475 – Machine Learning

East West University

## Acknowledgement

This project was completed as part of the CSE475 Machine Learning course at East West University.
