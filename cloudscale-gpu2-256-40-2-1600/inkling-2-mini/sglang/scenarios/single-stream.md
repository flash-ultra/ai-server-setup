# Scenario: single stream — SGLang, one card

[the two-card machine](../../../README.md) · measured 2026-11-28, 11:57–12:20

## Method

Protocol `v1`, `single` scenario: `max_tokens` 512, one request at a time, 40 s,
3 warm-up requests discarded, counted through the `usage` fields. Decode measured
separately over a 1,500-token generation with the prefill subtracted, two runs.

Both arms of the table are the same container restarted with one flag changed. There is
no thinking-off arm: the reasoning cannot be switched off
([probe](../../README.md#the-reasoning-cannot-be-switched-off)).

## Result

| | without draft | **with DSpark** |
|---|---|---|
| Output | 149.0 tok/s | **219.9 tok/s** |
| Total, including reasoning | 731.3 tok/s | **1,108.8 tok/s** |
| Requests | 0.47 req/s | **0.72 req/s** |
| Latency p50 | 2.18 s | **1.34 s** |
| Tokens per answer | 314 (78 % reasoning) | 303 (77 % reasoning) |
| Decode at 1,500 tokens | 146.5 · 146.6 tok/s | **199.9 · 197.6 tok/s** |
| TTFT on the decode run | 0.05 · 0.04 s | 0.05 s |
| GPU utilisation | 100 % · 0 % | 100 % · 0 % |

**The draft head returns 48 % on output and 36 % on decode.** The two figures differ
because the `v1` window counts a whole answer including its prefill, while the decode
run subtracts it; the draft only helps the part that generates.

**Three quarters of every answer is reasoning, in both arms.** 314 tokens per answer of
which 78 % never reach the reader, and the ratio does not move when the draft head is
switched on — the draft changes how fast those tokens arrive, not how many there are.

**The second card is idle throughout.** `100 % · 0 %` is the full utilisation line: one
RTX PRO 6000 at full load, the other at nothing.

## Against the models on this machine

| Model | Cards | Output tok/s | Decode | p50 |
|---|---|---|---|---|
| **Inkling-2-Mini + DSpark** | **1** | **219.9** | **199.9** | 1.34 s |
| [DeepSeek-V4.1-Flash EXL3 3 bpw](../../../deepseek-v4-1-flash-1017/) | 2 | 136.5 | 114.2–128.4 | **1.19 s** |
| [MiMo-V2.6-Flash-RL](../../../mimo-v2-6-flash/) | 2 | 113.9–114.7 | 118.4–118.7 | 0.56 s |
| [MiniMax-M2.5-NVFP4](../../../minimax-m2-5/) | 2 | 122.4 | 116.6–116.7 | 1.96 s |
| [Qwen3.8-27B BF16](../../../qwen3-8-27b/) | 2 | 51.9 | 48.6–49.0 | 3.84 s |

A 26 B model on one card generates 1.6× what a 763 B model does on two. The latency
column is where it pays for that: every answer opens with reasoning, so MiMo answers in
a third of the time while generating half the tokens per second.
