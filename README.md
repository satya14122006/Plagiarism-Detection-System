\# Plagiarism Detection System



A plagiarism detection system combining classical string-matching algorithms with similarity scoring and deep learning-based text classification.



\## Features

\- Designed a plagiarism detector that scanned 1K+ documents using the KMP and Boyer-Moore algorithms

\- Utilized trie and hash table structures to index over 1 million text tokens, reducing lookup time by 60%

\- Applied cosine similarity and the Jaccard index on n-gram models to detect overlap with 90%+ accuracy

\- Built RNN/LSTM/CNN-based classification for text similarity detection



\## Tech Stack

Python (NumPy, deep learning frameworks)



\## Files

\- `RNN\_LSTM\_CNN.py` — deep learning model (RNN/LSTM/CNN) for text classification

\- `make\_vector.py` — text vectorization / feature extraction

\- `classification.py` — classification pipeline and similarity scoring



\## Usage

```bash

python make\_vector.py

python classification.py

```



