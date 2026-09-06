# Evaluation

If you cannot measure it, you are guessing.

```bash
npm run eval -- --verbose
```

## The four metrics

| Metric           | Question                                              | Threshold here |
| ---------------- | ----------------------------------------------------- | -------------- |
| recall@5         | Did retrieval return a passage containing the answer? | 0.80           |
| Citation rate    | What share of answers cite a source?                  | 0.90           |
| Refusal accuracy | On unanswerable questions, does it refuse?            | 0.75           |
| p95 latency      | The one request in twenty users complain about        | reported       |

**Fix recall first.** Everything downstream is capped by it.

## Include unanswerable questions

At least a quarter of your cases should be questions your corpus genuinely
cannot answer. The correct behaviour is a refusal, and refusal is only a feature
if it is measured. Nine of the 37 cases here are unanswerable.

## A result worth knowing

Calibrating the score floor on this corpus with the offline embedder:

|                         | min   | median | max   |
| ----------------------- | ----- | ------ | ----- |
| Answerable, top score   | 0.185 | 0.390  | 0.495 |
| Unanswerable, top score | 0.210 | 0.257  | 0.396 |

The distributions **overlap**. No threshold separates them: any floor high enough
to reject the unanswerable questions also rejects real ones.

So refusal cannot come from the guardrail. It comes from grounding — the system
prompt telling the model to refuse, and the harness checking that it did. The
score floor still earns its place by keeping obvious noise out of the prompt, but
it is not what makes the system honest.

Re-run this with real embeddings. The separation improves, and that improvement
is the argument for paying for them.

## Build your own

1. Thirty question-and-expected-source pairs from your corpus. An afternoon.
2. At least eight that the corpus cannot answer.
3. Change **one** thing. Re-run. Record both numbers.

## Run it in CI

The harness exits non-zero when a threshold is missed. A chunking change that
improves one question and quietly breaks nine is otherwise invisible until a
user reports it.
