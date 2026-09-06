# Hybrid retrieval

## The weakness

Semantic search matches meaning, which is exactly what you want — until the query
contains an identifier.

> _"What is the pass mark for CSC 508?"_

Pure dense retrieval returns chunks about assessment policy in general and misses
the line naming the course, because "CSC 508" contributes almost nothing to a
sentence-level embedding. Keyword search finds it immediately.

|          | Finds                                 | Misses                                            |
| -------- | ------------------------------------- | ------------------------------------------------- |
| Keyword  | Codes, identifiers, rare proper nouns | Paraphrase, synonyms, other languages             |
| Semantic | Paraphrase, synonyms, cross-language  | Exact identifiers; returns _something_ regardless |
| Hybrid   | Both                                  | Two queries and a fusion rule                     |

## Reciprocal Rank Fusion

```
score(d) = Σ over rankings  1 / (K + rank(d) + 1)      K = 60
```

Cosine similarity and `ts_rank_cd` live on different scales that vary per query.
Positions are comparable; raw scores are not. A chunk both methods rank highly
accumulates from both lists and rises above anything found by only one.

Four lines, and usually the biggest quality win after chunking.

## The pattern

```js
const [dense, sparse] = await Promise.all([
  vectorSearch(qVec, { k: 20 }),
  keywordSearch(question, { k: 20 }),
]);
return rrf(dense, sparse).slice(0, 6);
```

Cast wide (20 each), fuse, cut narrow (6). Run them in parallel — hybrid costs
roughly the slower of the two, not the sum.

## Then refine

- **Deduplicate by document.** Cap how many chunks one document contributes.
- **MMR** for diversity. `lambda = 1` is pure relevance, `0` pure diversity,
  `0.7` a sensible start.
- **Rerank** with a cross-encoder if you can afford ~180 ms: retrieve 40 cheaply,
  rerank those, keep 6.

## Finding your own failure case

Every corpus has one. Ask a question containing a code, an acronym or a rare
proper noun:

```bash
STORE=json npm run query -- --hits "CSC 508 pass mark"
```

Compare with hybrid disabled. That difference is the argument for hybrid
retrieval, made on your own data.
