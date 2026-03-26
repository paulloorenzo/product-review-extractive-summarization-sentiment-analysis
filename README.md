# Product Review Extractive Summarization and Sentiment Analysis

An NLP pipeline that extracts the most informative sentence from consumer electronics product reviews and classifies its sentiment using a lexicon-based approach with negation handling.

## Overview

This project implements a complete extractive summarization and sentiment analysis pipeline built from scratch using NLTK. Given a paragraph-length product review, the system identifies the single most representative sentence and determines whether its sentiment is **Positive**, **Negative**, or **Neutral**.

## Pipeline

```
Raw Review Text
      │
      ▼
┌─────────────────────┐
│ Sentence Tokenization│  ──▶  Split paragraph into sentences (NLTK sent_tokenize)
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Word Tokenization   │  ──▶  Lowercase + remove punctuation (NLTK word_tokenize)
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Stop Word Removal   │  ──▶  Filter out common English stop words
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│ Word Frequency Calc  │  ──▶  Normalized TF scores (max-frequency normalization)
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Sentence Scoring    │  ──▶  Sum of TF scores per sentence
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│ Extract Top Sentence │  ──▶  Highest-scoring sentence selected
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Sentiment Analysis  │  ──▶  Lexicon-based classifier with negation handling
└─────────────────────┘
```

## Dataset

- **100 consumer electronics product reviews** covering laptops, smartphones, webcams, gaming mice, mechanical keyboards, smartwatches, and more.
- Each review is a short paragraph (2–4 sentences) stored in a CSV with `review_id` and `text` columns.

## Key Results

| Metric | Value |
|--------|-------|
| Total Reviews Processed | 100 |
| Sentiment Consistency (top sentence vs. full paragraph) | 62% |
| Top-Sentence Sentiment Distribution | Neutral: 51, Negative: 28, Positive: 21 |
| Full-Text Sentiment Distribution | Positive: 48, Negative: 39, Neutral: 13 |

**Sentiment consistency** measures how often the extracted top sentence preserves the overall paragraph sentiment — serving as a proxy for extraction quality without ground-truth labels.

## Sentiment Classifier

The classifier uses a curated lexicon of positive and negative words with simple negation handling:

- **Positive lexicon**: 40 words (e.g., excellent, blazing, effortless, premium)
- **Negative lexicon**: 40 words (e.g., terrible, frustrating, defective, riddled)
- **Negation handling**: Words like *not*, *never*, *hardly*, *without* flip the polarity of the next sentiment token

## Tech Stack

- **Python 3.11**
- **NLTK** — tokenization, stop word removal
- **pandas** — data handling and analysis
- **collections.Counter** — word frequency computation

## Project Structure

```
├── NLP_Final_Project.ipynb   # Main notebook with full pipeline
├── product_reviews.csv       # Dataset (100 reviews)
└── README.md
```

## Getting Started

### Prerequisites

```bash
pip install pandas nltk
```

### Run

1. Clone this repository
2. Open `NLP_Final_Project.ipynb` in Jupyter Notebook or VS Code
3. Uncomment the NLTK download lines in the first cell (first run only):
   ```python
   nltk.download("punkt", quiet=True)
   nltk.download("punkt_tab", quiet=True)
   nltk.download("stopwords", quiet=True)
   ```
4. Run all cells

## Limitations

- Lexicon-based sentiment analysis is lightweight but limited — a trained model (e.g., Naive Bayes, transformer-based) would improve accuracy.
- The 62% consistency rate reflects that the most informative sentence does not always carry the dominant sentiment of the full review.
- No ground-truth sentiment labels in the dataset; evaluation relies on self-consistency.

## License

This project was developed as a final project for an NLP course at Mapúa University.
