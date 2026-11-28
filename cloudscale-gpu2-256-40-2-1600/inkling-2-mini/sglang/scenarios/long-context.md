# Scenario: long context — SGLang, one card

[the two-card machine](../../../README.md) · measured 2026-11-28, 12:04

## Method

Protocol `v1`, `longctx` scenario at `--target-tokens 250000`. The prompt is built by
calibration to 20.00 tokens per sentence, 12,500 sentences, 1.75 MB, with three needles
placed at 10 %, 50 % and 90 % of its length. Measured without the draft head.

The engine reports `max_model_len` 1,048,576 on one card. 250,000 is what was measured,
not what it offers.

## Result

| Metric | Value |
|---|---|
| Prefill (TTFT) | 35.6 s |
| Prefill throughput | 7,013 tok/s |
| Total duration | 41.3 s |
| GPU utilisation | 100 % · 0 % |
| Needles recovered | **3 of 3** — `XR-4471`, `QT-8829`, `ZB-1503` |

**A quarter-million tokens on one card, all three needles.** The window the engine
advertises is four times that again, on 19 GB of weights and whatever is left of a
95.6 GiB card after them.

## Against the models on this machine

| Model | Cards | Depth measured | Prefill tok/s | Needles |
|---|---|---|---|---|
| [DeepSeek-V4.1-Flash EXL3](../../../deepseek-v4-1-flash-1017/) | 2 | 960,000 | 9,123 | 3 of 3 |
| | | 180,000 | **11,386** | 3 of 3 |
| **Inkling-2-Mini** | **1** | 250,000 | 7,013 | 3 of 3 |
| [Qwen3.8-27B BF16](../../../qwen3-8-27b/) | 2 | 240,000 | 4,207 at 180k | 3 of 3 |

DeepSeek prefills 1.6× faster and has been carried four times deeper, on twice the
hardware. Against the dense 27 B on two cards, Inkling on one card prefills 1.7× faster
and reaches further.
