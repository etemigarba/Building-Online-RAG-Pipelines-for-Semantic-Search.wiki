# Choosing a vector store

## The five methods

Anything implementing these is a drop-in replacement:

```js
upsert(chunks, vectors) · search(queryVector, opts) · keywordSearch(query, opts)
deleteByDoc(docId) · count()
```

Define this interface early and changing vendors is an afternoon.

## Options

| Option            | Type                    | Best for                             | Trade-off                                         |
| ----------------- | ----------------------- | ------------------------------------ | ------------------------------------------------- |
| JSON file         | Code you wrote          | Learning; under ~5,000 chunks        | Linear scan; whole index in memory                |
| pgvector          | Postgres extension      | Teams already running Postgres       | One database for rows and vectors, joins included |
| Chroma            | Embedded or server      | Local prototypes, notebooks          | Simple; less proven at scale                      |
| FAISS             | A library, not a server | Offline batch similarity             | Very fast; you build persistence and filtering    |
| Qdrant / Weaviate | Dedicated service       | Vector-first workloads, rich filters | Another system to deploy, secure, back up         |
| Pinecone          | Managed cloud           | Shipping without operations          | No servers; per-vector cost, vendor lock-in       |

## This repository: file first, Postgres second

Writing brute-force search yourself takes twenty lines and removes all the
mystery. Then swap the implementation behind the same interface and keep every
test.

## When to leave the JSON store

When linear scanning stops being instant. On a few thousand chunks it is
imperceptible. The move is:

```bash
npm install pg
psql yourdb -c 'CREATE EXTENSION vector'
STORE=pgvector DATABASE_URL=... npm run migrate && npm run index
```

Nothing above `lib/store.js` changes.

## Two pgvector facts

`<=>` is cosine **distance**. Similarity is `1 - distance`.

`ORDER BY embedding <=> $1` uses the HNSW index.
`ORDER BY 1 - (embedding <=> $1) DESC` does not. Order by distance; select the
similarity for humans.

## HNSW or IVFFlat

HNSW, almost always, on a live corpus. IVFFlat only when memory is tight and the
corpus is static — and it must be built _after_ the data is loaded, or the
clusters are meaningless.

Recall is bought per query: raise `hnsw.ef_search` (default 40) or
`ivfflat.probes` (default 1). Measure recall against latency and pick a point;
do not accept the default without knowing what it costs you.
