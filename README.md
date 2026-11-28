# Review Sentiment Analysis

TF-IDF vs. Sentence-BERT on negated reviews.<br>
ARTI 404 Natural Language Processing · Group 1 · Dr. Mohammed Mosuily<br>

| Name | ID |
|---|---|
| Abdulrahman Saleh Alaamri (Leader) | 2240002427 |
| Abdullah Mohammad Alsubaie | 2240003511 |

[Open in Colab](https://colab.research.google.com/github/zunecs/review-sentiment/blob/main/review_sentiment.ipynb)

## Overview
Classifies a short English review as **Positive** or **Negative** and compares two methods, focusing on negation ("not good", "wasn't bad").

| Method | Test accuracy | Test macro F1 | Negated macro F1 |
|---|---|---|---|
| TF-IDF + Logistic Regression | 0.828 | 0.828 | 0.710 |
| Sentence-BERT + Logistic Regression | 0.886 | 0.886 | 0.724 |

Sentence-BERT is better overall (McNemar p = 0.007), but neither method is reliably better on negated reviews (p = 1.0).

## Run
1. Open the notebook in Google Colab (CPU runtime).
2. Click **Run all**.
3. Use the **Try it** section, or the web demo, to classify your own review.

## Structure
| Path | Content |
|---|---|
| `review_sentiment.ipynb` | Main notebook |
| `data/` | UCI Sentiment Labelled Sentences (Amazon, IMDb, Yelp) |
| `results/` | Scores, predictions, errors, figure |
| `requirements.txt` | Package versions |

## Data
Kotzias et al. (2015), [UCI Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences).

## Team
Abdulrahman Saleh Alaamri (2240002427) · Abdullah Mohammad Alsubaie (2240003511)
