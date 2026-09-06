# Choosing an embedding model

## The constraint that governs everything

**Index and query must use the same model.** Change it and you re-index the whole
corpus. Not a preference — different models produce incomparable spaces, and
search silently returns noise rather than failing.

`DimensionMismatchError` catches the case where dimensions differ. It cannot
catch two models with the same dimension, which fails silently. Assert the model
name at both call sites.

## Anthropic serves no embeddings endpoint

The most common surprise in the whole pipeline. Claude generates; it does not
embed. Pair it with OpenAI, Voyage or Cohere for step 3.

## Options

| Model                                    | Dimensions        | Notes                                          |
| ---------------------------------------- | ----------------- | ---------------------------------------------- |
| `fake` (this repo)                       | configurable      | Offline, deterministic, lexical only. Default. |
| `text-embedding-3-small`                 | 1536, shortenable | Cheap, strong general-purpose quality          |
| `text-embedding-3-large`                 | 3072, shortenable | Better, several times the cost and storage     |
| Voyage                                   | varies            | Strong; pairs naturally with Claude            |
| Cohere Embed                             | varies            | Good multilingual support                      |
| Self-hosted (e.g. sentence-transformers) | varies            | No per-call cost; you operate it               |

## Dimensions are adjustable

The OpenAI v3 models accept a `dimensions` parameter. Dropping 1536 to 512 cuts
storage and index memory by two thirds for a modest quality cost. **Measure it on
your corpus** with `npm run eval` before deciding — the cost varies by domain.

Note that pgvector's HNSW index has a dimension ceiling; check it before choosing
a very large model.

## Cost

Indexing is cheap. `text-embedding-3-small` is around $0.02 per million tokens, so
a 500-page handbook costs a few cents — once.

Querying is forever. You embed a query on every single request. **Cache query
embeddings**; repeated questions are common, and a hash-keyed cache removes both
the latency and the call.

## Normalisation

OpenAI returns unit-length vectors, so cosine similarity collapses to a dot
product — that is `cosineFast`. If your provider does not normalise, call
`unit()` once at write time rather than paying for the square roots on every
comparison.
