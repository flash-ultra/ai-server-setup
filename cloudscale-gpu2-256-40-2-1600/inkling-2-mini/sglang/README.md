# SGLang, stock image, one card

No patch, no branch, no local build: the vendor image serves this model on an
RTX PRO 6000 as published. That is worth stating plainly, because the vLLM path for the
same checkpoint does not — see [What does not work](#what-does-not-work) below.

| | |
|---|---|
| Image | `lmsysorg/sglang:inkling-2-mini`, 55.9 GB, pulled 2026-11-28 |
| Weights | `thinkingmachines/Inkling-2-Mini`, 19 GB, `hf download` into `/mnt/scratch/models/` |
| Cards | **one** — `CUDA_VISIBLE_DEVICES=0`, TP 1, EP 1. The second card stays at 0 MiB |
| Attention | `fa4` |
| Context served | 1,048,576, reported by `/v1/models` as `max_model_len` |
| Start to ready | **2.5 min** with the draft head, ~4 min without |
| API | OpenAI-compatible on port 30000, model name `inkling-2-mini` |

## The two configurations

Both were measured. The right-hand one is what this machine would serve.

| | without draft | **with DSpark** |
|---|---|---|
| Extra flags | — | `--speculative-algorithm DSPARK --speculative-num-draft-tokens 8` |
| VRAM | 87,821 MiB | **80,841 MiB** |
| Output, single stream | 149.0 tok/s | **219.9 tok/s** |
| Decode at 1500 tokens | 146.5 / 146.6 | **199.9 / 197.6** |
| Latency p50 | 2.18 s | **1.34 s** |
| Output at C=4 | 425.1 tok/s | **568.5 tok/s** |
| Output at C=32, mixed prompts | 782.1 tok/s | **875.5 tok/s** |

**The draft head costs 7 GB of KV pool and returns 48 % on the single stream.** On a
card with 95.6 GiB and a model that needs 19 GB of it for weights, that is not a trade
worth thinking about twice.

Acceptance, read from the engine's own decode lines rather than inferred: `accept len`
moves between **2.05 and 3.55** of 8 drafted tokens, `accept rate` between **0.15 and
0.36**, varying with the content inside a single generation. The engine's own
`gen throughput` on those lines swings between 159 and 275 tok/s in step with it.

## Serving it

```bash
docker run --rm --name inkling-mini --gpus all -e CUDA_VISIBLE_DEVICES=0 \
  --network host --ipc host --shm-size 16g \
  -v /mnt/scratch/models/Inkling-2-Mini:/model:ro \
  -v /mnt/scratch/torch-cache:/root/.cache \
  lmsysorg/sglang:inkling-2-mini \
  python3 -m sglang.launch_server --model-path /model \
  --served-model-name inkling-2-mini --host 127.0.0.1 --port 30000 \
  --tp 1 --ep 1 --attention-backend fa4 \
  --reasoning-parser inkling --tool-call-parser inkling2 \
  --enable-multimodal --max-running-requests 4 \
  --speculative-algorithm DSPARK --speculative-num-draft-tokens 8
```

## Pinned values

**`--tp 1`, one card.** Tensor parallelism across two cards is reported to fail on SM120
for this image in [vLLM #69081](https://github.com/vllm-project/vllm/issues/69081), whose
thread traces it to `_C` and `_moe_C` shipping only sm_80/89/90/100 kernels; the
single-GPU path avoids those ops. Not tested here, because one card is enough and the
second is more useful free.

**`--max-running-requests 4`.** The SGLang cookbook caps this card at 4. Going above it
was not tried; the consequence of the cap is visible in
[concurrent-load](scenarios/concurrent-load.md), where levels past 4 measure a queue
rather than the engine.

**`--attention-backend fa4`.** The cookbook's value for this card. SGLang
[#53366](https://github.com/sgl-project/sglang/issues/53366) reports that a non-FA4
backend is accepted and then fails during prefill CUDA-graph capture, so this is not a
preference.

**`--reasoning-parser inkling`** separates reasoning from content. Without it the
reasoning lands in `content` and every throughput number counted from the visible text
would be wrong by a factor of four — the `usage` fields are counted here regardless, but
the answers would be unusable.

## What does not work

The vLLM path for this checkpoint, on this card, as of 2026-11-28. Two open issues, both
from people running the same hardware class:

- [#69081](https://github.com/vllm-project/vllm/issues/69081) — the `inkling-2-mini`
  vLLM image is built for `10.0+PTX 10.3+PTX`, so `reshape_and_cache_flash` has no sm_120
  SASS. One reporter has the non-draft path working on a single RTX PRO 6000; at TP=2 it
  fails without the draft as well.
- [#51405](https://github.com/vllm-project/vllm/issues/51405) — the original Inkling
  family on SM120, open since 2026-08-07: `AssertionError: Paged KV not supported on
  SM 12.0`.

Neither applies to SGLang, which is why the DSpark numbers above exist at all. This is
the measurement that contradicts the expectation: the draft head was supposed to be the
first thing to break on sm_120, and under this engine it is the largest single gain.
