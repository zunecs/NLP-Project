# Review Sentiment Analysis: TF-IDF vs. Sentence-BERT on Negated Reviews
[Open in Colab](https://colab.research.google.com/github/zunecs/review-sentiment/blob/main/review_sentiment.ipynb) · Runtime: CPU

ARTI 404 – Natural Language Processing · Section 7MA2 · Group 1
Imam Abdulrahman Bin Faisal University (CCSIT) · First Semester 2026–2027

**Team:** Abdulrahman Saleh Alaamri (2240002427, Team Leader) · Abdullah Mohammad Alsubaie (2240003511)

## What it does
Classifies one short English review as **Positive** or **Negative**.
Compares TF-IDF + Logistic Regression with Sentence-BERT (all-MiniLM-L6-v2) + Logistic Regression,
with a focus on reviews that contain negation ("not good", "wasn't bad").

## How to run
1. Open `review_sentiment.ipynb` in **Google Colab** (or VS Code connected to a Colab kernel).
2. Click **Run all**. The notebook installs missing packages and downloads the dataset itself.
3. Use the **Try it** section to classify your own review.

Runtime: Google Colab, Python 3.13 (package versions in `requirements.txt` and printed in the Setup cell).

## Data
UCI Sentiment Labelled Sentences (Kotzias et al., 2015):
https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences

## Repository
- `review_sentiment.ipynb` – main notebook (Setup, Data, Method 1, Method 2, Results, Try it, Sources)
- `requirements.txt` – package versions
- `results/` – saved scores and predictions (created by the notebook)