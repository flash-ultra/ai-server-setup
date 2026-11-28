# cloudscale.ch `GPU2-256-40-2-1600`

2× RTX PRO 6000 Blackwell Max-Q in a fully virtualised KVM guest. The successor to
[`GPU2-512-80-4-800`](../cloudscale-gpu2-512-80-4-800/README.md), with half the cards.
Everything below was measured on this machine.

| | |
|---|---|
| Provider | cloudscale.ch, flavour `GPU2-256-40-2-1600` |
| GPU | 2× NVIDIA RTX PRO 6000 Blackwell Max-Q, 96 GB each — `nvidia-smi` reports 97,887 MiB, i.e. **95.6 GiB usable per card**, 191.2 GiB combined |
| RAM | 251 GB |
| vCPU | 40 (virtualised) |
| Storage | 1.6 TB scratch (`/dev/sdb`) + 193 GB system |
| OS | Ubuntu 26.04 |
| Driver | 595.84, **open kernel modules**, compute capability 12.0 (sm120) |
| Interconnect | PCIe PHB, **no NVLink** |

## Models tested

Two tables, because one number cannot answer both questions. **How fast is the model**
is the first; **how much can the machine serve** is the second. They rank differently
and both are needed.

### Per stream — one request at a time

Prefill and decode are the two things the hardware actually does, and they rank
differently. Both are measured one request at a time: prefill at a 180,000-token prompt,
decode over a 1500-token generation with the prefill subtracted. The `v1` column is kept
beside them because it is what the protocol produces — and because the three columns
disagree in ways that are worth seeing.

| Model | Setup | Prefill tok/s at 180k | Decode tok/s at 1500 | `v1` window tok/s | Latency p50 |
|---|---|---|---|---|---|
| [Inkling-2-Mini](inkling-2-mini/) · **1 card** · images | SGLang + DSpark draft | 7,013 at 250k | **199.9** | **219.9** | 1.34 s |
| [DeepSeek-V4.1-Flash-1017](deepseek-v4-1-flash-1017/) · EXL3 3 bpw · images | vLLM + EXL3 plugin | **11,386** | 114.2–128.4 | **136.5** | 1.19 s |
| [DeepSeek-V4-Flash-0731](deepseek-v4-flash-0731/) | SGLang + SM120 patchset | **7,133** | 95.0–95.1 | 75.3–75.5 | **0.47 s** |
| [Qwen3.8-27B](qwen3-8-27b/) · BF16 · images | vLLM 0.28.0 | **4,207** | 48.6–49.0 | 51.9 on · 45.3 off | 3.84 s · 1.13 s |
| [MiMo-V2.6-Flash-RL](mimo-v2-6-flash/) · images | vLLM, vendor image | **3,070** | **118.4–118.7** | 113.9–114.7 | 0.56–0.57 s |
| [MiniMax-M2.5-NVFP4](minimax-m2-5/) | vLLM 0.28.0 | **2,580** | 116.6–116.7 | **122.4** | 1.96 s |
| [Qwen3.8-Flash-Next](qwen3-8-flash-next/) Q6_K_XL · images | llama.cpp, layer split | **1,343** | 82.1–83.6 | 86.6–88.5 | 2.01 s |

**Prefill and decode rank the models almost in reverse.**

| rank | by prefill | by decode |
|---|---|---|
| 1 | DeepSeek-V4.1 EXL3 · 11,386 | **Inkling-2-Mini · 199.9 · 1 card** |
| 2 | DeepSeek-0731 · 7,133 | MiMo · 118.4 |
| 3 | Qwen3.8-27B · 4,207 | MiniMax · 116.6 |
| 4 | MiMo · 3,070 | DeepSeek-V4.1 EXL3 · 114.2 |
| 5 | MiniMax · 2,580 | DeepSeek-0731 · 95.0 |
| 6 | Qwen3.8-Flash-Next · 1,343 | Qwen3.8-Flash-Next · 82.1 |
| 7 | | Qwen3.8-27B · 48.6 |

DeepSeek-0731 prefills 2.8× faster than MiniMax and decodes 0.8× as fast. Qwen3.8-27B is
third on prefill and last on decode.

**One row is near the top of both columns**, which until now nothing was:
DeepSeek-V4.1-Flash at EXL3 3 bpw leads prefill by 1.6× and sits third on decode, 3.6 %
behind the leader. It is also the only row here whose two decode runs disagree by more
than 0.5 % — 114.2 against 128.4, a 12 % spread caused by
[speculative decoding](deepseek-v4-1-flash-1017/vllm-exl3/scenarios/single-stream.md#decode-rate-measured-separately),
where how many drafted tokens survive depends on what is being written. **Which end matters is the workload**: long
documents, large agent contexts and RAG are prefill-bound; chat and long generated
answers are decode-bound. A single "tokens per second" figure hides this completely.

**Decode and the `v1` window are two different things, and the gap is the answer
length.** `v1` counts output tokens over a fixed 40 s window, so every answer drags one
prefill in with it; decode counts tokens after the first over `duration − TTFT`.
DeepSeek-0731 answers in 35 tokens and the two differ by **26 %** — 95.0 against 75.4.
MiMo answers in 67 and they differ by 4 %. The `v1` column is not a speed ranking.

**Two rows read higher in the `v1` column than in decode, which should be impossible.**
Window throughput carries prefill and must sit below the decode rate. The cause is in
MiniMax's own numbers: 258 tokens at a p50 of 1.96 s is about 132 tok/s, against 116.6
measured over 1500. **Decode slows as the KV cache grows inside one request** — some
12 % over that span here. A decode rate needs its generation length stated, the way a
throughput figure needs its concurrency, which is why the column header carries one.

**How much the length matters is itself model-specific.** Qwen3.8-27B loses 1.5 %
between a 200-token and a 1500-token generation where MiniMax loses 12 %, so the two
cannot be corrected by a common factor — they have to be measured at the same length,
which is what this column does. Qwen's own page also shows decode
[identical in both thinking arms](qwen3-8-27b/vllm/scenarios/single-stream.md#decode-rate-measured-separately)
at 0.2 % spread, where the `v1` column splits them 51.9 against 45.3.

**Prefill is clean**: same 180,000-token prompt, one request, TTFT measured directly.

**Dense at full precision is the slow end.** Qwen3.8-27B is 0.60× DeepSeek per token
despite a tenth of the parameters — it reads all 25.9 GiB of its per-card weights for
every token, where a mixture-of-experts reads a fraction. **Active** parameter count is
what this column tracks, not parameter count.

### Under load — concurrency 256

The top of the protocol ladder. Sorted by output tokens per second, which is what the
field reports; see the caveat below the table. Rates over the real run time
([why](../benchmark/README.md#the-window-overstates-slow-answers)).

| Model | Thinking | Output tok/s | Answers/s | Tok/answer | Latency p50 |
|---|---|---|---|---|---|
| [DeepSeek-V4-Flash-0731](deepseek-v4-flash-0731/) | **on** | **3,032** | 9.28 | 327 | 27.58 s |
| [MiMo-V2.6-Flash-RL](mimo-v2-6-flash/) | **on** | **3,030** | **44.60** | 68 | **5.74 s** |
| [MiniMax-M2.5-NVFP4](minimax-m2-5/) | on, not switchable | **1,350–1,423** | 4.39–4.46 | 302–324 | 57.34–58.28 s |
| [Qwen3.8-27B](qwen3-8-27b/) | **on** | **1,417** | 7.34 | 193 | 34.89 s |
| [DeepSeek-V4-Flash-0731](deepseek-v4-flash-0731/) | **off** | **1,158–1,166** | 32.10–32.20 | 35 | 7.96 s |
| [Qwen3.8-27B](qwen3-8-27b/) | **off** | **685** | 12.84 | 53 | 19.94 s |
| [Qwen3.8-Flash-Next](qwen3-8-flash-next/) Q6 | not established | **356** | 1.91 | 186 | 133.9 s |
| [DeepSeek-V4.1-Flash-1017](deepseek-v4-1-flash-1017/) EXL3 · **8 slots** | **on** | 399 | 2.42 | 165 | 105.62 s |

All rows 2 cards; llama.cpp by layer split, everything else tensor-parallel.
[Inkling-2-Mini](inkling-2-mini/) is absent because its engine is capped at four
slots on this card, so a concurrency-256 run would measure a queue; its ladder stops
at [C=4](inkling-2-mini/sglang/scenarios/concurrent-load.md).

**The last row is sorted out of position on purpose.** It ran at the pack's default
`--max-num-seqs 8` against vLLM's default of 256 and SGLang's dynamic pool, so past
concurrency 8 it measures a queue rather than a batch — GPU utilisation *falls* from
96–98 % at one request to 81–87 % at 256, which is the signature. Its place in this
table says what that configuration does, not what the model can do.

**The sort order is partly "who talks longest".** Tokens per answer spans 35 to 327 — a
factor of nine, driven by the thinking state. MiMo is level with the first row on tokens per second
and ahead of every other thinking-on row on answers per second by 4.8× or more, which is the
same fact read from the other side.
Pick the column that matches the workload: answers/s for many short requests, tok/s for
long generated text.

**Compare only within a thinking arm.** DeepSeek-0731 appears twice, measured the same
day: 2.6× apart on tokens per second and 3.5× apart on answers per second, in opposite
directions.

### Not in either table — Kev

[Kev](kev/) is a decision model: a document and typed questions in, a calibrated
probability distribution out of **one forward pass with no generated text**. There is no
tokens-per-second figure to put in the tables above, and putting its requests per second
in the answers-per-second column would compare two different things.

| one card, three questions per request | Kev-9B | Kev-27B |
|---|---|---|
| 101-token state | **23 ms** · **104.9 req/s** at C=64 | 68 ms · 33.0 req/s |
| 1,473-token state | 27 ms · 69.0 req/s · **101,626 input tok/s** | 76 ms · 22.4 req/s · 34,548 |
| 7,041-token state | 103 ms · **flat at 10.5 req/s**, ~74,000 input tok/s | 197 ms · flat at 5.3 · ~37,600 |
| VRAM under load | 31,033 MiB | **79,757 MiB** |
| `transfer-v4` | accuracy 0.820, ECE 0.041 | **accuracy 0.851, ECE 0.040** |

**The 27B runs unsplit on one card with CUDA graphs on.** Splitting this checkpoint
across cards needs a loader patch and has to disable the graphs, because they allocate on
a single device; at 96 GB none of that applies. Measured allocation is 79,757 MiB against
the project's own "about 66 GB with the batching buffers" — 14 GB more, which on an 80 GB
card would decide whether it runs at all.

The one number that does compare across the page: at 7,041 tokens of state it reads
~74,000 input tokens per second, against 11,386 tok/s of prefill for the fastest chat
model here. A model that only ever runs prefill, on a third of a card, does six times
the input throughput of one that has to generate afterwards.

**256 is the protocol ceiling, and only some models reach theirs before it.** MiMo was still
climbing at 256. Qwen3.8-27B with thinking on is flat from 128 on (7.35 → 7.34 answers/s),
and DeepSeek with thinking off holds 32–33 answers/s from 256 to 512 — the 22 % gain the
measured figures showed at 512 came from the measurement window.

## Quality

Throughput is the whole of the table above and says nothing about whether the answers
are right. Five models have been measured under protocol
[`q1`](../benchmark/README.md#quality-protocol-q1-measured-with-inspect-ai), against the
engine directly:

| Model | Arms | Result with thinking on |
|---|---|---|
| [DeepSeek-V4.1-Flash-1017](deepseek-v4-1-flash-1017/vllm-exl3/scenarios/quality.md) | **one** — on | 763 B MoE at 3 bpw — **first in three of five**, 164 of 164 on HumanEval |
| [Qwen3.8-27B](qwen3-8-27b/vllm/scenarios/quality.md) | both | 27 B dense BF16 — first in two, never worse than second |
| [DeepSeek-V4-Flash-0731](deepseek-v4-flash-0731/sglang/scenarios/quality.md) | both | 284 B MoE FP8 — third or fourth in four of five |
| [MiniMax-M2.5-NVFP4](minimax-m2-5/vllm/scenarios/quality.md) | **one** — no switch exists | 116 B MoE — last in three of five |
| [Inkling-2-Mini](inkling-2-mini/sglang/scenarios/quality.md) | **one** — no switch exists | 26 B MoE on **one card** — mid-field, and inside the error bar of the top row everywhere |

| Benchmark | DSV4.1 763 B | Qwen 27 B | DeepSeek 284 B | MiniMax 116 B | Inkling 26 B · 1 card |
|---|---|---|---|---|---|
| GSM8K | 0.970 | **0.990** | 0.970 | 0.985 | 0.960 |
| MMLU-Pro | **0.880** | 0.850 | 0.870 | 0.825 | 0.845 † |
| HumanEval | **1.000** | 0.982 | 0.963 | 0.970 | 0.982 |
| IFEval `prompt_strict` | **0.955** | 0.920 | 0.895 | 0.855 | 0.915 |
| IFEval `inst_strict` | **0.969** | 0.943 | 0.928 | 0.909 | 0.943 |

† four of 200 answers hit the 50,000-token cap and score as wrong, so the figure is a
floor; the other four benchmarks finished clean on every sample.

**Six pairwise margins clear two standard errors, and every one is instruction
following or code.** Five belong to the top row — DeepSeek-V4.1 over MiniMax by 10.0
points of IFEval `prompt_strict` against a band of 5.8, by 6.0 of `inst_strict` against
3.9 and by 3.0 of HumanEval against 2.6; over DeepSeek-0731 by 6.0 against 5.3 and 4.1
against 3.9. The sixth is Qwen over MiniMax on `prompt_strict`, 6.5 against 6.3. Nothing
in the knowledge or arithmetic columns separates any pair.

**Inkling adds twenty pairwise comparisons and not one of them clears.** A 26 B model on
one card is statistically indistinguishable from all four of the others, including the
763 B model this machine serves, on every benchmark in the table. The two that come
closest are Qwen over Inkling on GSM8K, 3.0 points against a band of 3.1, and Inkling
over MiniMax on `prompt_strict`, 6.0 against 6.4.

**The two extremes of parameter count cannot be told apart.** 763 B at three bits
against 27 B dense at BF16, five benchmarks, not one margin clearing its band in either
direction — the closest is HumanEval at +1.8 against 2.0. That is the third pairing here
to land there, across a 28× spread: **parameter count buys nothing measurable in answer
quality under `q1`.**

**What it costs is visible one table up** — among the three models measured before
today, [a factor of 2.4 in decode speed](#per-stream-one-request-at-a-time) between the
fastest and the slowest. The top row is the first here that does not pay it: first on
prefill and first on three quality columns at once, because quantisation rather than
parameter count is what it spends.

The side-by-side table lives in the
[first of those two files](qwen3-8-27b/vllm/scenarios/quality.md#against-deepseek-v4-flash-0731)
rather than here, so the numbers exist once.

**Two findings carry past the pair.** Thinking is worth far more on instruction
following than on anything else — +13.5 points of IFEval `prompt_strict` on Qwen, +8.5
on DeepSeek, against low single digits everywhere else — which is the column that
decides whether an agent run completes and the one no model card leads with. And **a
quality score is only as good as its abort reasons**: the same benchmark cell on the
same model scored 0.755 with a token cap of 8,192 and 0.850 at 50,000, purely because
38 of 200 answers were cut off and graded wrong. That is now
[pinned in the protocol](../benchmark/README.md#quality-protocol-q1-measured-with-inspect-ai).

**Four models now carry both a `v1` and a `q1` series, and the two protocols no longer
agree on anything.** Qwen3.8-27B is first on quality counted by direction and last on
decode; MiniMax is second on decode and last on quality; DeepSeek-V4.1 is first on
prefill and first on three quality columns. Only the last of those is near the top of
both, and it is the newest row. Neither table ranks anything on its own.

## Trials

Engines evaluated and not adopted live in [`trials/`](trials/). Nothing there is protocol
`v1`, and its numbers never enter the table above.

| Trial | Verdict |
|---|---|
| [FreeToken](trials/freetoken.md) | Not for production serving; viable as a second model on the otherwise idle card |

## Machine findings

### Two cards set a hard ceiling on model size

The binding constraint is weights, not KV cache. Measured per card against the
95.6 GiB the driver actually offers:

| Checkpoint | Weights per card | Fits |
|---|---|---|
| Qwen3.6-35B-A3B FP8 | 17.5 GiB | yes |
| MiniMax-M2.5 NVFP4 | 65.2 GiB | yes |
| DeepSeek-V4-Flash NVFP4 | 73.1 GiB | yes, at `--gpu-memory-utilization 0.93` |
| GLM-5.3-Flash GGUF IQ4_XS | 73.0 GiB | yes, llama.cpp only |
| Qwen3.5-122B-A10B FP8 | 59.3 GiB | yes |
| Qwen3.8-Flash-Next GGUF UD-Q5_K_XL | 73.7 GiB | yes, llama.cpp only |
| Qwen3.8-Flash-Next GGUF UD-Q6_K_XL | 78.8 GiB | yes, llama.cpp only |
| MiMo-V2.6-Flash-RL FP8 | 82.8 GiB | yes, at `--gpu-memory-utilization 0.98` and 196,608 context |
| GLM-5.3-Flash NVFP4 | 90.7 GiB | **no** — nothing left for KV |
| Qwen3.8-27B **BF16** | 25.9 GiB | yes — **and on a single card**, 51.8 GiB of 95.6 |
| Qwen3-Embedding-8B BF16 | 7.1 GiB | yes, [beside the row above](qwen3-embedding-8b/) |
| Qwen3-Embedding-4B BF16 | 3.7 GiB | yes, [beside a 320k chat model](qwen3-embedding-4b/) |
| Qwen3.5-397B-A17B NVFP4 | 117.0 GiB | **no** — exceeds both cards combined |
| Inkling-2-Mini NVFP4/MXFP8 | 19 GiB | yes — **on a single card**, [1M context and images](inkling-2-mini/) |
| Kev-9B bf16 adapter on Qwen3.5-9B | 30.3 GiB at full load | yes — **on a single card**, [a decision model](kev/) |
| Kev-27B bf16 on Qwen3.8-27B | 77.9 GiB at full load | yes — **on a single card**, unsplit, graphs on |

**The last three rows are the only ones that leave the machine half empty.** Everything
above them is sized to fill both cards; Inkling-2-Mini and both Kev sizes each run on one, with
the second untouched at 0 MiB throughout their measurements. The Kev figure is allocation
at full load rather than weights alone, which the rest of the column reports — its
adapter-plus-base layout does not separate cleanly into a weights number.

**One checkpoint does not belong in that table at all.**
[DeepSeek-V4.1-Flash at EXL3 3 bpw](deepseek-v4-1-flash-1017/) is 315 GiB on disk, which
by the table's convention would be 157 GiB per card and impossible. It runs, because
most of the pack never reaches the cards: the Engram tables and the coldest 5,296
experts stay in pinned host RAM and are read over PCIe, and the host side is what the
machine's 251 GiB of RAM is actually for — 230 GiB in operation. On the cards it
occupies 87,627 MiB including a 2 GiB KV reservation. **Disk size stops predicting
card residency once a checkpoint is built to stream**, and this is the first one here
that is.

The two GGUF rows are the checkpoint size divided by two cards, like every other row.
What llama.cpp actually places on the cards is
[34.6 GiB less](qwen3-8-flash-next/llama-cpp/README.md#weights-on-disk-are-346-gib-larger-than-weights-in-vram)
in both cases — so these rows are conservative, and the real headroom is larger.

**One row in that table fits on one card, and that is new here.** Qwen3.8-27B at BF16 is
51.8 GiB in total, so both cards together hold it twice over. Running it at TP=2 at
`--gpu-memory-utilization 0.82` leaves enough for [`Qwen3-Embedding-8B`](qwen3-embedding-8b/) at `0.14` on the
same two cards — 95,230 of 97,887 MiB per card in use, two services, no quantisation
anywhere. **Whether it would be better to put the 27 B on one card and something else on
the other is unmeasured**, and it is the open question with the largest consequence for
this machine's capacity.

**Nothing fits beside DeepSeek-V4-Flash.** It needs `--mem-fraction-static 0.93`; at
`0.85` it aborts with `ValueError: No available memory for the cache blocks` after
loading the weights, and `restart: unless-stopped` then puts the container into a restart
loop. That leaves about 7 GiB per card, and the smallest useful vision model needs 11.

**That is a property of this checkpoint, not of the machine.** Qwen3.8-Flash-Next at
UD-Q6_K_XL with six full-length slots leaves 10.6 and 15.7 GiB free, and at Q5 with one
slot it left roughly 31 and 36 GiB. Whether a second model fits depends entirely on which
first model is chosen — an earlier version of this page stated the DeepSeek case as a
general rule, which it is not.

**The tighter case is MiMo-V2.6-Flash**, which at `0.98` occupies 92,645 of 97,887 MiB
per card. It is also the case where the weights table understates the cost: at 82.8 GiB
per card the arithmetic suggests 12.8 GiB of headroom, and what is actually left for KV
is [3.9 GiB](mimo-v2-6-flash/vllm/README.md#pinned-values). The vision and audio encoders
plus CUDA graphs take the difference.

**How much of that difference is a default rather than a requirement is worth knowing.**
The same checkpoint served 49,152 tokens until
`VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS=0` was set, and 196,608 afterwards, at
[unchanged throughput](mimo-v2-6-flash/vllm/scenarios/concurrent-load.md). A headroom
figure read off a first boot is a property of the engine's defaults as much as of the
model.

### llama.cpp cannot split across these cards

`-sm row` fails at load:

```
llama_model_load: error loading model: device CUDA0 does not support split buffers
```

The obvious suspicion — that IQ-type quantisations lack split-buffer support while
K-quants have it — is **wrong**: `UD-Q3_K_XL` produces the identical message. It is the
CUDA backend on this card, not the file format. Only `-sm layer` loads, so the cards
work in turn rather than together, and GPU utilisation sits near half of what vLLM
reaches on the same hardware.

**Two unrelated models now measure the same ceiling.** GLM-5.3-Flash (45 layers, denser
activation) and Qwen3.8-Flash-Next (10 of 512 experts, micro-block sparse attention) both
pin in the **forties** under llama.cpp at every concurrency level from 1 to 256 —
39–47 % across everything measured here, and 55–61 % during prefill, which is the only
phase that escapes it. It is the engine, not the architecture, and not the configuration
either: the range holds across two quantisations and slot counts of 1, 4 and 6.

Consequence for planning: any model that only runs under llama.cpp on this machine pays
**in latency and in token throughput**. Measured at concurrency 256 against
DeepSeek-V4-Flash-0731 under SGLang on the same cards, rates over the real run time:

| | llama.cpp · Qwen3.8-Flash-Next | SGLang · DSv4-0731 |
|---|---|---|
| Output tok/s | 356 | **1,158** |
| Answers/s | 1.91 | **32.16** |
| Tokens per answer | 186 | 35 |
| Latency p50 | 133.9 s | **7.96 s** |

The factor of 17 in latency is the larger cost, and it comes with 3.3× fewer output tokens
per second. The factor of 17 in answers per second is partly answer length — the two setups
do not produce comparable replies. An earlier version of this page put llama.cpp ahead on
tokens per second; that came from the measured columns, which at a 134 s median count
answers that finished long after the 40 s window and overstate this row 3.9×.

**That images only run under llama.cpp here was true when it was written and is not any
more.** Qwen3.8-27B, MiMo-V2.6-Flash and DeepSeek-V4.1-Flash all serve images under
vLLM on these cards. The llama.cpp penalty below stands; it is no longer the price of
vision.

```
prefill, tokens per second        0                              10500

llama.cpp  GLM-5.3-Flash    530   █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
vLLM       MiniMax-M2.5  10 516   ██████████████████████████████████████


generation at long context        0                                 75

llama.cpp  GLM-5.3-Flash     22   ███████████░░░░░░░░░░░░░░░░░░░░░░░░░░░
vLLM       MiniMax-M2.5   63–74   ████████████████████████████████████░░
```

Two different models, so this is not a model comparison — it is what the engine costs on
this hardware. Both ran on the same two cards with the same driver. The GPU utilisation
tells the same story from the other side: llama.cpp with `-sm layer` leaves one card idle
much of the time, vLLM holds both at 100 % even on a single request.

### SGLang binds its NCCL sockets to the public interface by default

With `--tp-size 2` the two `sglang::scheduler` processes open **14 listening sockets on
the host's primary network interface** — seven per tensor-parallel rank, on ephemeral
ports. They are NCCL bootstrap sockets. Nothing in the documented configuration asks for
this; it is what NCCL's interface heuristic picks when left alone.

On this machine they were never reachable: ufw runs default-deny on incoming with only
`22/tcp` allowed, and the `DOCKER-USER` chain is empty while both published container
ports bind to `127.0.0.1`. The exposure was therefore latent, not actual — but it rested
entirely on the firewall staying correct.

**`NCCL_SOCKET_IFNAME=lo` moves all fourteen to loopback, and costs nothing measurable:**

| | default | `NCCL_SOCKET_IFNAME=lo` |
|---|---|---|
| Listeners on the public interface | 14 | **0** |
| Listeners on `127.x` | 22 | 36 |
| Single stream | 75.3–75.5 tok/s | **75.8 tok/s** |
| Latency p50 | 0.47 s | 0.48 s |
| Time to `/health` 200 | 196 s | 181 s |

The throughput figure sits inside the 0.3 % spread of two earlier runs, so inter-GPU
communication is unaffected — NCCL uses the socket for bootstrap only, and the transfers
go over PCIe P2P.

**`--dist-init-addr 127.0.0.1:29500` does not do this on its own.** Measured: the count
stayed at 14. It pins the rendezvous, not what the ranks bind afterwards. Worth setting
anyway so the property does not depend on a single environment variable, but it is not
the fix.

### Standard vLLM works here — the sm120 failure was model-specific

`vllm/vllm-openai:v0.28.0` runs unpatched on these cards. The
[DeepSeek-V4 sm120 blocker](../cloudscale-gpu2-512-80-4-800/README.md) came from that
model's hardwired MHC kernels reaching DeepGEMM, not from vLLM or the GPU. Checked
against the registry before committing to a build:

```
Qwen3_5MoeForConditionalGeneration -> True
MiniMaxM2ForCausalLM              -> True
Qwen4ExpForConditionalGeneration  -> False   (Qwen3.8-Flash-Next, released 2026-08-27)
Glm5NextForConditionalGeneration  -> False   (GLM-5.3-Flash, released 2026-08-27)
```

A registry check costs 30 seconds and no GPU. Do it before downloading 150 GB.

**It answers whether the model loads, not which class loads it, and not whether the
kernels build.** MiMo-V2.6-Flash is the counterexample on both counts: its declared
`MiMoV2ForCausalLM` resolves in the registry to a text-only class, and the engine
[loads the multimodal one instead](mimo-v2-6-flash/vllm/README.md#the-checkpoint-declares-a-text-architecture-and-gets-loaded-as-a-multimodal-one);
and the vendor image the model card names, built against CUDA 12.9, aborts here with
`#error "DeepGEMM SM120 kernels require CUDA 13.0 or newer"`. Because those kernels are
compiled at launch, that failure arrives minutes into startup rather than at pull time —
which is the part a registry check cannot warn you about.
