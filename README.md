# Indonesian Political Discussion on YouTube: Data Collection & Text Preprocessing

18,592 YouTube comments on Indonesian political videos, collected with the YouTube Data API v3 and prepared for sentiment analysis.

## Pipeline

| Step | What it does |
|---|---|
| Collection (`scraping_data.ipynb`) | Pull comments, usernames, timestamps and like counts via `googleapiclient` |
| Cleaning (`analisis_sentimen.ipynb`) | Drop duplicates and empty rows, strip links and punctuation, lowercase |
| Normalisation | Dictionary of Indonesian slang to standard words (for example *gk*, *ga*, *nggak* to *tidak*) |
| Stopword removal | Sastrawi and NLTK Indonesian stopwords |
| Tokenisation | spaCy multilingual model |

Status: preprocessing complete; sentiment labelling and modelling are the next step.

## Stack

Python · YouTube Data API · Pandas · NLTK · Sastrawi · spaCy
