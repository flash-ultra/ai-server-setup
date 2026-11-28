# Kev — decision models, not chat models

[Kev](https://github.com/jaredpalmer/kev) reads one document (the "state") and a set of
typed questions about it, and returns a calibrated probability distribution over the
options in **one forward pass, generating no text**. Apache 2.0.

Every number here is therefore a different unit from the rest of this machine: requests
per second, questions per second and milliseconds, not tokens per second. These figures
cannot be ranked against the chat models in the [machine tables](../README.md#models-tested),
and are not.

Two sizes measured, both on **one card**, same engine, same method:

| | Kev-9B | Kev-27B |
|---|---|---|
| Checkpoint | `jaredpalmer/kev-9b@v1.0` — rank-16 LoRA plus pointer head on `Qwen/Qwen3.5-9B-Base` | `jaredpalmer/kev-27b@v1.0` — full weights on Qwen3.8-27B |
| VRAM | 27,537 MiB idle, **31,033 MiB** under load | 74,045 MiB idle, **79,757 MiB** under load |
| Ready after | ~2 min | 2 min |
| Three-question request, idle card | **23 ms** | 68 ms |
| Requests/s at C=64, 101-token state | **104.9** | 33.0 |
| Requests/s on 7,041-token states | **10.5**, flat from C=4 | 5.3, flat from C=4 |
| Prefill ceiling | **~74,000** input tok/s | ~37,600 input tok/s |
| `transfer-v4` | accuracy 0.820, ECE 0.041 | **accuracy 0.851, ECE 0.040** |

Both serve states up to 65,536 tokens; longer ones are refused with HTTP 422.

## Verdict

**The 27B fits on one card of this machine, unsplit, with CUDA graphs on.** 79,757 MiB
of 97,887 at full load. That is the finding here: the multi-card route for this
checkpoint needs a loader patch and has to disable CUDA graphs, because they allocate on
a single device. None of that applies at 96 GB.

**It costs two thirds of the throughput on short states and half on long ones.** 68 ms
against 23 ms single-stream, 33 against 104.9 requests per second at 64 clients. On
7,041-token states, where both are prefill-bound and flat, the gap narrows to exactly
half: 5.3 against 10.5 requests per second, 37,600 against 74,000 input tokens per
second.

**The prefill ceiling halves for three times the parameters**, which says the 9B was not
purely compute-bound at its own ceiling.

**Calibration is what a decision model is for, and both sizes hold it equally.** ECE
0.041 against 0.040, confident errors 2.4 % against 2.3 %, over 764 records each. The
bigger model is not better at knowing when it is unsure.

**What it is better at is coverage.** At a 0.9 confidence threshold the 9B accepts
51.4 % of cases and the 27B 62.7 %, at 0.953 and 0.964 accuracy inside that band. And at
numeric `score` questions it is not close: MAE 0.098 against 0.410.

## Scenarios

| Scenario | Status |
|---|---|
| [concurrent-load](native/scenarios/concurrent-load.md) | measured for both sizes — three state lengths, C = 1…64, 256 requests per level, zero errors in 13,824 requests |
| [quality](native/scenarios/quality.md) | measured for both — the project's own frozen `transfer-v4` suite, 764 records each: **0.820 / 0.851 accuracy, ECE 0.041 / 0.040**, and the 27B covers 11 points more at a 0.9 threshold |
