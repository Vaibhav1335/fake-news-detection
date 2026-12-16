# Fake News Detection Using NLP

Data Science internship, Project 4.

Classifies English news articles into the dataset's fake and real categories using TF-IDF features.
Models: Logistic Regression and Multinomial Naive Bayes, compared with a baseline.

## Dataset
[Kaggle Fake and Real News Dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset).
The CSV files are not included here. Download them from Kaggle.

## How to run
**Google Colab:** upload the notebook, run all cells, and select `Fake.csv` and `True.csv` (or the dataset ZIP) when asked.

**Locally:** put both CSV files beside the notebook, then run:

    pip install -r requirements.txt
    jupyter notebook

## Outputs
Running the notebook creates `fake_news_model.joblib` and `fake_news_metrics.csv`.

## Limitations
This is an educational classifier, not a fact-checking system.
High scores may reflect differences in source, writing style, topic and time period.
