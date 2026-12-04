# Our results (run of 4 December 2026)

These are the results reported in our project, from one full run of
`notebooks/steam_game_similarity.ipynb`.

**We noticed that re-running can give different results, possibly due to some python hashing. So instead we documented the results together in this file**


### Data preparation and filtering

| | Value |
|---|---|
| Users in raw data | 88,310 |
| Raw user–game interactions | 5,153,209 |
| Interactions after removing duplicates | 5,094,082 (70,912 users, 10,978 games) |
| Games with metadata | 9,192 of 10,978 |
| Interactions with ≥ 2 h playtime | 1,941,641 (38.1%) |
| Filtered dataset (≥ 2 h, games with ≥ 50 engaged players) | 1,871,351 interactions, 66,754 users, 2,402 games |

### MinHash and LSH (200 hash functions, 100 bands × 2 rows)

| | Value |
|---|---|
| Possible game pairs | 2,883,601 |
| Exhaustive exact Jaccard (all pairs) | 16.5 s |
| Pairs with Jaccard ≥ 0.10 / 0.15 / 0.20 | 71,297 / 33,372 / 16,066 |
| LSH candidate pairs | 134,606 (4.67% of all pairs) |
| LSH recall at Jaccard ≥ 0.10 / 0.15 / 0.20 | 81.43% / 95.38% / 99.32% |
| `datasketch` candidate pairs | 135,035 (4.68%) |
| `datasketch` recall at Jaccard ≥ 0.10 / 0.15 / 0.20 | 83.42% / 96.22% / 99.46% |
| MinHash mean absolute error, 100 random pairs (ours / `datasketch`) | 0.0064 / 0.0051 |
| Highest Jaccard similarity | 0.894 (*Outrage* – *Insincere*) |

### Similarity graph and Louvain communities

| | Value |
|---|---|
| Games / edges (top-10 neighbours) | 2,363 / 18,074 |
| Median degree | 13 |
| Largest connected component | 2,361 games |
| Louvain communities | 16 |
| Modularity | 0.684 |
| Largest community sizes | 656, 621, 429, 119, 116, 103, 92, 64, 64, 54 |

### Node2Vec embeddings and recommendation

| | Value |
|---|---|
| Embedded games / dimensions | 2,363 / 64 |
| Top-10 neighbour overlap with the graph (random baseline) | 58.12% (0.44%) |
| Test users (leave-one-out) | 1,000 of 55,091 eligible |
| Node2Vec Hit Rate@10 / @20, median rank | 27.1% / 38.2%, 42 |
| Popularity baseline Hit Rate@10 / @20, median rank | 24.9% / 33.0%, 64 |

## Environment

| | Version |
|---|---|
| Python | 3.13.15 |
| pandas | 3.0.5 |
| numpy | 2.5.2 |
| scipy | 1.18.1 |
| networkx | 3.6.1 |
| gensim | 4.4.0 |
| scikit-learn | 1.9.0 |
| datasketch | 2.0.0 |
| pyarrow | 25.0.1 |
| matplotlib | 3.11.1 |
| Machine | Apple M1 |
