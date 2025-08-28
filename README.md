 IMDB Sentiment Analysis Preprocessing

This repository contains a Jupyter Notebook for preprocessing the IMDB Large Movie Review Dataset for sentiment analysis tasks. The preprocessing pipeline includes text cleaning, tokenization, stopword removal, lemmatization, and vocabulary analysis.
Features
- **Dataset Handling**: Downloads and extracts the IMDB dataset.
- **Text Cleaning**: Removes HTML tags, URLs, expands contractions, and normalizes text.
- **Tokenization & Normalization**: Uses NLTK for tokenization, stopword removal, and lemmatization with POS tagging.
- **Vocabulary Analysis**: Compares raw vs. processed vocabulary sizes and token frequencies.
- **Output**: Saves the processed dataset to a CSV file for downstream tasks.

 Requirements
- Python 3.7+
- Libraries: `nltk`, `contractions`, `tqdm`, `pandas`

