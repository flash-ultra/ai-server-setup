# Kev-9B — a decision model, not a chat model

[Kev](https://github.com/jaredpalmer/kev) reads one document (the "state") and a set of
typed questions about it, and returns a calibrated probability distribution over the
options in **one forward pass, generating no text**. Apache 2.0.

That makes every number on this page a different unit from the rest of this machine:
requests per second, questions per second and milliseconds, not tokens per second. The
figures here cannot be ranked against the chat models in the
[machine tables](../README.md#models-tested), and are not.

| | |
|---|---|
| Checkpoint | `jaredpalmer/kev-9b@v1.0` — rank-16 LoRA adapter plus a pointer head on `Qwen/Qwen3.5-9B-Base`, served in bf16 |
| Question types | `noul` (yes/no), `choice`, `score` |
| Card | **one**, the second stays free |
| VRAM | **27,537 MiB idle, 31,033 MiB under load** |
| State limit | 65,536 tokens; longer states are refused with HTTP 422 |
| API | `POST /v1/systemone` on port 8009, model name `kev-latest` |
| Setup | [native venv, release `kev-1.0`](native/README.md) |

## Verdict

**23 ms for a three-question request on an idle card, 104.9 requests per second at
64 clients.** Short states are dominated by the fixed cost of a request — the question
rows, the head, the batching step — so a 1,473-token case history costs only 4 ms more
single-stream than a 101-token ticket.

**Long states are prefill-bound and flat.** At 7,041 tokens the ladder does not move
from four clients on: 10.4–10.5 requests per second at every level, ~74,000 input tokens
per second, with more clients only lengthening the queue (p50 6.1 s at C=64).

**It leaves the machine's second card free.** 31 GB of a 95.6 GiB card at full load.

## Scenarios

| Scenario | Status |
|---|---|
| [concurrent-load](native/scenarios/concurrent-load.md) | measured — three state lengths, C = 1…64, 256 requests per level, zero errors |
