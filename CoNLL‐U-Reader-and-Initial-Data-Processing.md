The objective of this stage was to develop a Python reader for processing the Hindi-HDTB dataset and inspect the structure of the training data.

Implementation

I implemented a CoNLL-U reader to process the dataset sentence by sentence. The reader separates token annotations using tab delimiters and stores relevant information, including token ID, surface form, lemma, UPOS, morphological features, syntactic head and dependency relation.

The implementation also skips comment lines and excludes multiword-token and empty-node IDs from the initial token-level processing.

Initial Results

After loading the training dataset, I obtained the following statistics:

Total sentences: 13,306

Total tokens: 281,057

Unique surface word forms: 16,879

I also inspected individual sentences to verify that the reader correctly extracted token information and preserved sentence boundaries.


This stage established the initial data-processing pipeline for the project. Understanding the CoNLL-U annotations and reading the dataset provided the information for extracting nominal tokens and their associated postpositions.