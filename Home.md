##Text API - 
it seems to be a difference if we have
* a text corpus
* documents with text
* a temporal evolution of a text corpus
* various authors of the text
* meta information?

### statistics
statistics can and shoul be applied to a word level, sentence level, part of speech level or any other level?
* numWords
* WordList
* scentenceList
* frequency distribution
* zipf parameter
* pareto parameter
* power law coefficient
* Entropy (MLE)
* topics ?
* keywords (words that are typical for the text)
* Latent semantic indexing?
* tfidf?
* word cluster / document cluster?
* statistical measures like: modal, mean, median (if applicable at all...) percentile, histogram,
* is it possible to detect semantics with statistical measures only?
* [Semantic compression](https://en.wikipedia.org/wiki/Semantic_compression)

### similarity measures
* euclidean distance
* cosine distance
* kullback leibler divergence
* jaccard
* manhatten distance

### for processing
* remove stop words
* tokenization
* stemming?
* fix vocabulary
* detect sentences
* part of speeches
* bring to standard formats for further processing
* encoding?
* detect language?
* replace synonyms
* replace various grammatical forms
* annotate sentiment

### backends
* use trie structures for indexing and counting?