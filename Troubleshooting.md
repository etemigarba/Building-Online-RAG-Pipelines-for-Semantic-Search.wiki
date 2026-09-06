# Troubleshooting

Diagnose in pipeline order. Print the retrieved chunks before touching the
prompt:

```bash
npm run query -- --hits "the question that went wrong"
```

| Symptom                                 | Likely cause                                    | Fix                                                |
| --------------------------------------- | ----------------------------------------------- | -------------------------------------------------- |
| Answers ignore an obvious document      | Index and query used different embedding models | `npm run index -- --full`                          |
| Every result vaguely on-topic           | Chunks too large                                | Reduce to 256–512, re-measure                      |
| Exact codes never found                 | Dense-only retrieval                            | Enable hybrid search                               |
| Model invents plausible details         | Retrieval returned nothing useful               | Raise the score floor; check the refusal path      |
| Answers truncated mid-sentence          | `max_tokens` too low                            | Raise it, or instruct a shorter answer             |
| Six near-identical results              | No diversity step                               | Lower MMR `lambda`; deduplicate by document        |
| First token takes seconds               | Not streaming, or a proxy buffering             | `curl -N`; set `no-transform`, disable compression |
| Costs rose after launch                 | No caching, unbounded context                   | Cache embeddings and answers; cap both             |
| Works locally, fails deployed           | Missing env var found at request time           | Validate at boot                                   |
| `DimensionMismatchError`                | `EMBED_DIMS` disagrees with stored vectors      | Full re-index                                      |
| `relation "chunks" does not exist`      | Migration not applied                           | `npm run migrate`                                  |
| `requires the optional "pg" dependency` | `pg` not installed                              | `npm install pg`                                   |
| Everything refused                      | Store is empty                                  | `npm run index:seed`                               |

## The offline defaults surprise people

`EMBED_PROVIDER=fake` clusters by shared vocabulary, not meaning. A question
phrased entirely in synonyms retrieves poorly. `LLM_PROVIDER=fake` is extractive:
it returns sentences from your documents, not prose. Neither is a bug.

## Reading a failing evaluation case

```
- csc508-passmark: expected one of data/csc508-course-outline.md,
  got data/graduation-requirements.md
```

That is a retrieval failure. Reproduce with `--hits` and work backwards: is the
answer in a chunk at all? Is the chunk too large? Did the tenant filter exclude
it?
