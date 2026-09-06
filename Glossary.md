# Glossary

**ANN — approximate nearest neighbour.** Finding _almost_ the closest vectors,
very fast, by not examining most of the data. HNSW and IVFFlat are ANN indexes.

**BM25.** A keyword ranking function weighing term frequency against document
length and rarity. The sparse half of hybrid retrieval in the JSON store.

**Chunk.** A passage of a document, small enough to retrieve precisely and large
enough to stand alone.

**Context window.** How many tokens a model can read in one request. A budget,
not a bucket.

**Cosine similarity.** The cosine of the angle between two vectors: −1 opposite,
0 unrelated, 1 identical. Compares direction, not length.

**Cross-encoder.** A model that reads question and passage _together_ and scores
the pair. More accurate and more expensive than comparing two independently
computed embeddings.

**Dense retrieval.** Search by vector similarity. Finds meaning.

**Embedding.** A fixed-length array of numbers encoding what a piece of text
means. Texts about the same idea land near each other.

**Grounding.** Constraining a model to answer only from supplied text.

**Hallucination.** A fluent, plausible, wrong answer. In RAG systems, usually a
retrieval failure wearing a disguise.

**HNSW — Hierarchical Navigable Small World.** A layered graph ANN index. Build
knobs `m` and `ef_construction`; query knob `ef_search`.

**Hybrid retrieval.** Running dense and sparse search and fusing the rankings.

**Idempotent.** Running it twice produces the same result as running it once.
The property that makes a nightly indexer safe.

**MMR — Maximal Marginal Relevance.** Selection that balances relevance against
redundancy, so the top six are not six copies of one paragraph.

**Overlap.** Words repeated between neighbouring chunks so a sentence split in
half still makes sense on both sides.

**pgvector.** A PostgreSQL extension adding a vector type, distance operators and
ANN indexes.

**Prompt injection.** Instructions hidden in input that the model follows.
_Indirect_ injection arrives through your own indexed documents.

**RAG — retrieval-augmented generation.** Search your documents, paste the
results into the prompt, and have the model answer only from them.

**Recall@k.** Of the questions asked, what fraction had at least one correct
passage in the top _k_ results.

**Rerank.** Reordering retrieved results with a more accurate, more expensive
model.

**RRF — Reciprocal Rank Fusion.** Combining ranked lists by position rather than
score: `Σ 1 / (K + rank)`, with `K = 60`.

**Semantic search.** Matching by meaning rather than by literal string.

**Sparse retrieval.** Keyword search. Finds identifiers and exact terms.

**SSE — Server-Sent Events.** A one-way streaming format over HTTP. Frames are
separated by a blank line, which is why the client must keep the partial frame.

**Token.** The unit a model reads and is billed in. Roughly 0.75 words or four
characters of English.

**Vector store.** A database that finds nearest neighbours of a query vector.

**Upsert.** Insert, or update if the id already exists.
