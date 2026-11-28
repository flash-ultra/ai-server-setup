# Inkling-2-Mini — 26 B on one card, 1M context, images

[Thinking Machines Lab](https://huggingface.co/thinkingmachines/Inkling-2-Mini)'s small
model of the Inkling 2 family, released 2026-11-20 under Apache 2.0. It is the first
model on this machine that leaves a card free: 19 GB of weights on **one** RTX PRO 6000,
with the second card untouched at 0 MiB throughout every measurement below.

| | |
|---|---|
| Parameters | 26.4 B total, 3.4 B active — **5.4 B effective per token**, because the middle 12 of its 24 layers run three times |
| Architecture | decoder-only MoE, 8 of 128 experts, hybrid local/global attention, vision transformer for images |
| Numerics | mixed NVFP4 and MXFP8 in one checkpoint |
| Weights | 19 GB on disk, `thinkingmachines/Inkling-2-Mini` |
| Context served | **1,048,576** — the engine reports the full window on a single card |
| Modality | text and images. No audio: that belongs to the 975 B flagship, not to this one |
| Setup | [SGLang, stock image, one card](sglang/README.md) |

## Verdict

**It beats the 763 B model this machine serves, on half the hardware.** 219.9 output
tok/s against DeepSeek-V4.1-Flash's 136.5, decode 199.9 against 114–128, on one card
instead of two. The context window is three times larger. Images work.

Where it loses is latency and prefill. Every answer starts with reasoning that cannot be
switched off, so p50 is 1.34 s against DeepSeek's 1.19 s despite the higher token rate,
and prefill at 250k runs at 7,013 tok/s against 11,386 at 180k.

**On answers the two cannot be told apart.** Across all four `q1` benchmarks DeepSeek
leads, and in all four the lead is inside the two-sigma band for 200 samples — the
closest, HumanEval, is 1.8 points against a band of 2.0.

**The draft head is worth switching on**, and it is the single largest lever here:
+48 % on the single stream, +36 % on decode, −38 % on latency, for 7 GB of KV pool.

## The reasoning cannot be switched off

Probed, not assumed. Seven candidates against the same question, comparing
`reasoning_tokens` against an untouched baseline:

| Sent | reasoning_tokens | content |
|---|---|---|
| nothing (baseline) | 109 | `391` |
| `chat_template_kwargs {"thinking": false}` | 118 | `391` |
| `chat_template_kwargs {"enable_thinking": false}` | 88 | `391` |
| `reasoning_effort: "none"` | 106 | `391` |
| `reasoning_effort: "low"` | 89 | `391` |
| `reasoning_effort: 0.0` | 84 | `391` |
| `separate_reasoning: false` | 102 | reasoning merged into `content` |

The spread of 84 to 118 is sampling noise, not a switch — including for
`reasoning_effort: "none"`, which reads like one and is not. `separate_reasoning` changes
where the reasoning is written, not whether it happens.

This is the same finding as [MiniMax-M2.5](../minimax-m2-5/), and it has two
consequences for everything below: **there is one arm, not two**, and 77–78 % of every
answer's tokens are reasoning, so the answers-per-second columns are low by construction
and are not a defect of the engine.

## Scenarios

| Scenario | Status |
|---|---|
| [single-stream](sglang/scenarios/single-stream.md) | measured — **219.9 output tok/s** with the draft head, 149.0 without; decode 199.9 against 146.5 |
| [concurrent-load](sglang/scenarios/concurrent-load.md) | measured — levels 1 / 2 / 4 (deviation: the engine is capped at 4 slots on this card): **568.5 tok/s at C=4**, 875.5 on the mixed prompt set at C=32 where the queue takes over |
| [long-context](sglang/scenarios/long-context.md) | measured — 250,000 tokens, **TTFT 35.6 s at 7,013 tok/s prefill**, 3 of 3 needles |
| [quality](sglang/scenarios/quality.md) | measured — GSM8K 0.960, MMLU-Pro 0.845, **HumanEval 0.982**, IFEval 0.930. **No margin against the 763 B model this machine serves clears two sigma** |

Images were verified but not scored: a generated 64×64 blue PNG returns `Blue` at 4 image
tokens, `finish_reason: stop`. The vision benchmarks that would turn that into a number
were not run for the other models on this machine either, so there is nothing to compare
against.
