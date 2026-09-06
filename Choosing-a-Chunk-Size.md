# Choosing a chunk size

The decision that affects answer quality more than the model you pick.

## The trade-off

Precision falls as chunks grow; completeness rises. A 40-page document embedded
whole produces a vector meaning "document" that matches nothing specific. A
20-word chunk matches precisely and answers nothing.

| Corpus shape                                    | Try                   |
| ----------------------------------------------- | --------------------- |
| FAQs, policy clauses, catalogues, glossaries    | 128–256 words         |
| Mixed general corpora                           | 256–512, start at 320 |
| Narrative, legal reasoning, lecture transcripts | 512–1024              |

The seed corpus in this repository is clause-shaped policy text, which is why
`npm run index:seed` uses 120.

## Overlap

10–20% of the chunk size. A hard cut can separate a question from its answer;
repeating the tail means either side retrieves usefully.

## The rule of thumb

A chunk should be the **smallest span of text that still answers a question on
its own.** If a reader would need the previous paragraph, the chunk is too small
or the overlap too thin.

## Do not guess — measure

```bash
for size in 64 128 320 1024; do
  rm -f data/.vector-store.json
  node scripts/index.js ./data --size $size >/dev/null
  echo -n "$size: "; npm run eval --silent | grep 'recall@5'
done
```

An afternoon of this settles an argument that otherwise runs for a term.

## Split along structure

Fixed-size splitting cuts mid-sentence. `splitRecursive` tries meaningful
boundaries first:

```
'\n## '  →  '\n\n'  →  '\n'  →  '. '  →  ' '  →  hard split
```

Prepend the document title and heading path to every chunk before embedding. One
line of code, reliably better retrieval.

## Count tokens properly eventually

Word counts are a fair proxy while learning — English averages roughly 0.75 words
per token. They drift badly on code, long identifiers, and Yoruba, Hausa and
Arabic. Use the provider's tokenizer before you rely on an exact budget.
