# Scenario: quality — both sizes on the project's own suite

[the two-card machine](../../../README.md) · measured 2026-11-28, 13:38

## Method

Not protocol `q1`. `q1` scores generated answers on GSM8K, MMLU-Pro, HumanEval and
IFEval; this model generates nothing. The project ships frozen evaluation suites,
downloaded from a Hub mirror and checked against hashes, and `kev.benchmark` runs them
through the loaded model.

Suite `evals/v4/transfer-v4`, run against each size serving on one card in the
configuration measured in [concurrent-load](concurrent-load.md). Run through the venv
directly rather than `uv run`, which may re-sync and drop `flash-linear-attention`.

**764 records requested, 764 evaluated, 0 rejected, 0 truncated.** The calibration
metrics below are over the 656 of them that carry a probability to calibrate.

## Result

| Metric | Kev-9B | Kev-27B | difference |
|---|---|---|---|
| Accuracy | 0.820 | **0.851** | **+3.1** |
| ECE | 0.041 | 0.040 | level |
| Brier | 0.262 | **0.218** | −0.044 |
| Mean confidence | 0.828 | 0.867 | |
| Confident error rate | 2.4 % | 2.3 % | level |
| Coverage at ≥0.9 confidence | 51.4 % | **62.7 %** | **+11.3** |
| Accuracy within that coverage | 0.953 | **0.964** | +1.1 |
| Coverage at ≤5 % error | 52.0 % | **69.1 %** | +17.1 |
| Coverage at ≤1 % error | 32.5 % | **36.4 %** | +3.9 |
| Score MAE | 0.410 | **0.098** | **4.2× better** |
| Ranked probability score | 0.112 | **0.022** | **5× better** |
| Latency, median / p95 | **59.4** / 104.1 ms | 78.6 / **87.9** ms | |

Both runs: 764 records requested and evaluated, 0 rejected, 0 truncated.

## What the 27B buys

**Not calibration — both sizes are equally honest about themselves.** ECE 0.041 against
0.040, confident errors 2.4 % against 2.3 %. Whatever the bigger model is better at, it
is not knowing when it is unsure.

**Coverage, which is the number a deployment actually spends.** At a 0.9 confidence
threshold the 9B accepts 51.4 % of cases, the 27B 62.7 % — eleven more points handled
automatically, at a slightly better accuracy inside that band (0.964 against 0.953). At
a ≤5 % error bar the gap widens to seventeen points. Same honesty, more cases answered.

**Numeric scores, by a wide margin.** Score MAE 0.098 against 0.410 and a ranked
probability score five times better. The `score` question type is where the 9B is weak
and the 27B is not; yes/no and choice questions separate the two far less.

**The bill:** three times the latency per request and a third of the throughput
([concurrent-load](concurrent-load.md)), for +3.1 points of accuracy and +11.3 points of
coverage. Whether that trades well depends on what a deferred case costs against what a
slower answer costs — the two numbers this page cannot supply.

Latency here is the benchmark's own single-question measurement; the three-question
requests in [concurrent-load](concurrent-load.md) take 23 ms (9B) and 68 ms (27B) on an
idle card.
