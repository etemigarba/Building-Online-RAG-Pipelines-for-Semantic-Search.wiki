# The seven steps

| #   | Step     | Input → output           | File                             |
| --- | -------- | ------------------------ | -------------------------------- |
| 1   | Ingest   | raw sources → clean text | `lib/loaders.js`, `lib/clean.js` |
| 2   | Chunk    | documents → passages     | `lib/chunk.js`                   |
| 3   | Embed    | passages → vectors       | `lib/embed.js`                   |
| 4   | Store    | vectors → an index       | `lib/store.*.js`                 |
| 5   | Search   | question → top passages  | `lib/retrieve.js`                |
| 6   | Augment  | passages → one prompt    | `lib/prompt.js`                  |
| 7   | Generate | prompt → a cited answer  | `lib/generate.js`                |

## Offline and online

Steps 1–4 run **offline**, on a schedule, in `scripts/index.js`. Minutes are
acceptable.

Steps 5–7 run **online**, per request, in `server/handlers/ask.js`. The whole
budget is one or two seconds.

The vector store is the only thing they share. **If your request handler ever
chunks or embeds a document, the design is wrong.** That is the single most
common beginner mistake.

## The one thing both halves must agree on

The embedding model. Index-time and query-time vectors must come from the same
model, or search returns noise. Change the model and you re-index everything.

## Where quality is won and lost

| Step       | Effect on answer quality                                                         |
| ---------- | -------------------------------------------------------------------------------- |
| 1 Ingest   | Caps everything. Meaning thrown away here is unrecoverable.                      |
| 2 Chunk    | Largest single lever after ingestion.                                            |
| 3 Embed    | Matters, but less than chunking on most corpora.                                 |
| 4 Store    | Affects speed and scale, rarely quality — until approximate search loses recall. |
| 5 Search   | Second largest lever. Hybrid retrieval is usually the biggest win here.          |
| 6 Augment  | Small but cheap wins: ordering, budget, numbering.                               |
| 7 Generate | Least. Most "the model hallucinated" reports are retrieval failures.             |

Debug in this order. Fix retrieval before touching the prompt.
