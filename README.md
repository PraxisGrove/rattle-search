# rattle-search

Pure-Rattle **Full-Text Positional Inverted Index** with **Okapi `BM25`** relevance ranking, exact `"quoted phrase"` positional adjacency matching, boolean `+must` / `-must_not` operators, and **Damerau-Levenshtein** typo-tolerant fuzzy query expansion.

## Features

- **Positional Postings & Okapi BM25 (`Bm25Index`)**: Configurable `(k1, b)` length-normalized TF-IDF scoring with document removal and live re-indexing.
- **Structured Query Syntax**: Combines free BM25 terms, required `+term`, excluded `-term`, and exact multi-word `"phrase"` matching.
- **Typo-Tolerant Fuzzy Search (`damerau_levenshtein`, `search_fuzzy`)**: Optimal string alignment distance (insertions, deletions, substitutions, and adjacent transpositions).

## License

Apache-2.0
