# Scenario: quality — Kev-27B on the project's own suite

[the two-card machine](../../../README.md) · measured 2026-11-28, 13:38

## Method

Not protocol `q1`. `q1` scores generated answers on GSM8K, MMLU-Pro, HumanEval and
IFEval; this model generates nothing. The project ships frozen evaluation suites,
downloaded from a Hub mirror and checked against hashes, and `kev.benchmark` runs them
through the loaded model.

Suite `evals/v4/transfer-v4`, run against the 27B serving on one card in the
configuration measured in [concurrent-load](concurrent-load.md). Run through the venv
directly rather than `uv run`, which may re-sync and drop `flash-linear-attention`.

**764 records requested, 764 evaluated, 0 rejected, 0 truncated.** The calibration
metrics below are over the 656 of them that carry a probability to calibrate.

## Result

| Metric | Kev-27B |
|---|---|
| Accuracy | **0.851** |
| ECE | **0.040** |
| Brier | 0.218 |
| Mean confidence | 0.867 |
| Confident error rate | **2.3 %** |
| Coverage at ≥0.9 confidence | 62.7 % |
| Accuracy within that coverage | **0.964** |
| Coverage at ≤5 % error | 69.1 % |
| Coverage at ≤1 % error | 36.4 % |
| Score MAE | 0.098 |
| Ranked probability score | 0.022 |
| Latency, median / p95 | 78.6 ms / 87.9 ms |

## What the numbers mean for using it

**Accuracy alone would be the wrong column to read.** A decision model earns its place by
knowing when it is unsure, and that is the ECE: 0.040 means the stated confidence tracks
the real hit rate to within four points. A classifier with the same 0.851 accuracy and a
badly calibrated score is worth much less to anything that sets a threshold.

**At a 0.9 threshold it answers 62.7 % of cases and is right in 96.4 % of those.** That
is the shape of a deployment: two thirds handled automatically at under 4 % error, the
rest escalated. Pushing the bar to ≤1 % error leaves 36.4 % coverage.

**2.3 % confident errors** is the figure to watch in production — confidently wrong is
the failure mode that a threshold cannot catch.

Latency here is the benchmark's own single-question measurement, 78.6 ms median; the
three-question requests in [concurrent-load](concurrent-load.md) take 68 ms on an idle
card.
