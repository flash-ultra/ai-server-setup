# Scenario: quality — Inkling-2-Mini under `q1`

[the two-card machine](../../../README.md) · measured 2026-11-28, 12:22–13:18 (56 min)

## Method

Protocol [`q1`](../../../../benchmark/README.md#quality-protocol-q1-measured-with-inspect-ai):
Inspect AI against the served endpoint, 200 samples per benchmark (HumanEval 164),
`--max-connections 32`, `--max-tokens 50000`, `-M client_timeout=3600`.

**One arm.** The reasoning cannot be switched off
([probe](../../README.md#the-reasoning-cannot-be-switched-off)), so there is no
thinking-off column to measure.

Measured on the serving configuration: SGLang with the DSpark draft head, one card.
The engine's four-slot cap applies, so the 32 connections queue — that changes how long
the run takes, not what it answers.

## Abort reasons

Checked before any number here was used, because a figure from a truncated run is not a
figure:

| Benchmark | stop reasons | truncated |
|---|---|---|
| GSM8K | 200 × `stop` | 0 |
| IFEval | 200 × `stop` | 0 |
| HumanEval | 164 × `stop` | 0 |
| MMLU-Pro | 196 × `stop`, **4 × `max_tokens`** | **4** |

**MMLU-Pro's 0.845 is a floor, not a value.** Four of 200 answers ran into the
50,000-token cap and score as wrong; had they all been right the figure would be 0.865.
The other three are clean.

## Result

| Benchmark | Inkling-2-Mini |
|---|---|
| GSM8K | 0.960 ± 0.014 |
| MMLU-Pro | 0.845 ± 0.026 (floor) |
| HumanEval | 0.982 ± 0.010 |
| IFEval, final | 0.930 ± 0.022 |
| IFEval, prompt strict / loose | 0.915 ± 0.020 · 0.915 ± 0.020 |
| IFEval, inst strict / loose | 0.943 ± 0.013 · 0.947 ± 0.012 |

## Against the model this machine serves

[DeepSeek-V4.1-Flash at EXL3 3 bpw](../../../deepseek-v4-1-flash-1017/) runs on both
cards and is 763 B against 26 B. Standard error of a difference is
`sqrt(se1² + se2²)`; the band is twice that.

| Benchmark | Inkling-2-Mini · 1 card | DeepSeek-V4.1 · 2 cards | difference | 2σ band | clears? |
|---|---|---|---|---|---|
| GSM8K | 0.960 | 0.970 | −1.0 | 3.7 | no |
| MMLU-Pro | 0.845 | 0.880 | −3.5 | 6.9 | no |
| HumanEval | 0.982 | 1.000 | −1.8 | **2.0** | no, barely |
| IFEval final | 0.930 | 0.963 | −3.3 | 5.8 | no |

**Not one of the four margins clears its error bar.** DeepSeek leads in all four, and in
all four the lead is smaller than what 200 samples can produce by chance. At this sample
size the two models cannot be told apart on answer quality — a 26 B model on one card
against a 763 B model on two.

HumanEval is the one that nearly separates them: 1.8 points against a band of 2.0, and
only because DeepSeek's 1.000 carries no error of its own. Three failed problems out of
164 is the entire distance between them.

What the table does not say is how the two get there. Inkling spends 77 % of every
answer on reasoning it does not show, at 219.9 tok/s on one card; DeepSeek spends 75 %
at 136.5 on two. Same answers, different bill.
