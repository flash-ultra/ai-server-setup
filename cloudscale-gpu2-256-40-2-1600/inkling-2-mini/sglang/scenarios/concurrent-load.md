# Scenario: concurrent load — SGLang, one card

[the two-card machine](../../../README.md) · measured 2026-11-28, 11:58–12:20

## Method

Protocol `v1`, `concurrent` scenario: `max_tokens` 512, 40 s per level, 3 warm-up
requests discarded, counted through the `usage` fields, pinned prompt.

**Deviation: levels 1, 2, 4 instead of the pinned 1/8/16/32/64/128/256.** The SGLang
cookbook caps `--max-running-requests` at 4 for this card, so every level above 4
measures the queue in front of the engine and not the engine. The mixed-prompt rows at
C=32 are the protocol's own addition and are reported as what they are: a queue.

Card 0 of this machine was serving a different model under load during part of this
series. Separate card, shared host.

## Result, without the draft head

| Concurrent | Answers/s | Output tok/s | Total tok/s | p50 | p95 | GPU |
|---|---|---|---|---|---|---|
| 1 | 0.47 | 143.8 | 726.2 | 2.05 s | 2.47 s | 100 % · 0 % |
| 2 | 0.82 | 254.7 | 1,266.2 | 2.46 s | 3.39 s | 100 % · 0 % |
| 4 | 1.43 | 425.1 | 2,172.1 | 2.96 s | 3.84 s | 100 % · 0 % |

Mixed prompt set at C=32, past the cap:

| Traffic | Answers/s | Output tok/s | Total tok/s | p50 | p95 |
|---|---|---|---|---|---|
| uniform | 2.12 | 638.4 | 3,243.6 | 22.52 s | 23.95 s |
| mixed | 1.55 | 782.1 | 1,974.5 | 38.13 s | 40.10 s |

## Result, with DSpark

| Concurrent | Answers/s | Output tok/s | Total tok/s | p50 | p95 | GPU |
|---|---|---|---|---|---|---|
| 1 | 0.78 | 221.4 | 1,171.5 | 1.24 s | 1.78 s | 100 % · 0 % |
| 2 | 1.12 | 346.1 | 1,725.4 | 1.77 s | 2.40 s | 100 % · 0 % |
| 4 | 1.85 | **568.5** | 2,836.7 | 2.13 s | 3.33 s | 100 % · 0 % |

| Traffic | Answers/s | Output tok/s | Total tok/s | p50 | p95 |
|---|---|---|---|---|---|
| uniform | 2.60 | 783.9 | 3,971.5 | 16.90 s | 19.03 s |
| mixed | 1.73 | **875.5** | 2,173.6 | 33.15 s | 35.67 s |

**Scaling to the cap is close to linear.** Without the draft, 143.8 → 425.1 tok/s is
2.96× for 4× the clients; with it, 221.4 → 568.5 is 2.57×. The draft head wins less
under load than alone, which is what speculative decoding does when the batch already
keeps the card busy.

**Past four clients the latency is the queue.** 875.5 output tok/s at C=32 looks like
the best throughput on the page, and it comes with a p50 of 33 s. The engine is serving
four requests and 28 are waiting. Anyone reading the throughput column alone would size
this wrong.

**The draft head still helps a queue**, by 12 % on the mixed set — less than the 48 % it
gives a single stream, but the queue shortens with it.
