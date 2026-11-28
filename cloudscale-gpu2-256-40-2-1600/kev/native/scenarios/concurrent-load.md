# Scenario: concurrent load — Kev-9B and Kev-27B, one card

[the two-card machine](../../../README.md) · measured 2026-11-28, 13:04–13:07

## Method

Not protocol `v1`. `v1` counts output tokens per second, and this model generates no
output tokens — a `v1` run against it would produce a number that looks like a
measurement and is not.

Three questions per request: a three-way `choice`, a `noul` and a three-level `score`
over a support-ticket state. **C = 1, 4, 8, 16, 32, 64 clients, 256 requests per level**
after three warm-up requests, driven over HTTP from the same host. Latency is measured
client-side; the `server ms` column is the figure the server reports for itself, so the
difference between them is HTTP and scheduling.

Three state lengths: a 101-token ticket, a 1,473-token case history and a 7,041-token
one. Input tokens per second are read from `usage.input_tokens`.

The 9B's first pass ran while the other card of this machine served a different model
under full load. **That cost nothing**, checked by repeating the 7,041-token ladder — the
one where it would show up — on an otherwise idle machine: 9.6 / 10.4 / 10.4 / 10.5 /
10.5 / 10.5 requests per second against 9.7 / 10.5 / 10.5 / 10.5 / 10.5 / 10.4, every
level inside 1.5 %. The tables below are the first pass; the repeat is in
`results/kev9b-gpu1-quiet/`. The 27B ladders ran on an idle machine throughout.

## Kev-9B — 101-token state

| C | req/s | questions/s | p50 | p95 | server | input tok/s | errors |
|---|---|---|---|---|---|---|---|
| 1 | **43.2** | 129.6 | **23 ms** | 23 ms | 21 ms | 4,363 | 0 |
| 4 | 53.0 | 159.1 | 70 ms | 119 ms | 44 ms | 5,356 | 0 |
| 8 | 66.2 | 198.5 | 106 ms | 180 ms | 84 ms | 6,682 | 0 |
| 16 | 77.8 | 233.5 | 184 ms | 240 ms | 146 ms | 7,862 | 0 |
| 32 | 82.7 | 248.1 | 331 ms | 687 ms | 245 ms | 8,353 | 0 |
| 64 | **104.9** | **314.7** | 611 ms | 640 ms | 297 ms | 10,594 | 0 |

## Kev-9B — 1,473-token state

| C | req/s | questions/s | p50 | p95 | server | input tok/s | errors |
|---|---|---|---|---|---|---|---|
| 1 | **36.7** | 110.2 | **27 ms** | 27 ms | 23 ms | 54,130 | 0 |
| 4 | 46.1 | 138.4 | 82 ms | 122 ms | 51 ms | 67,960 | 0 |
| 8 | 55.1 | 165.4 | 140 ms | 218 ms | 103 ms | 81,217 | 0 |
| 16 | 54.6 | 163.8 | 257 ms | 444 ms | 171 ms | 80,408 | 0 |
| 32 | 66.6 | 199.7 | 478 ms | 510 ms | 264 ms | 98,072 | 0 |
| 64 | **69.0** | 207.0 | 921 ms | 967 ms | 653 ms | **101,626** | 0 |

## Kev-9B — 7,041-token state

| C | req/s | questions/s | p50 | p95 | server | input tok/s | errors |
|---|---|---|---|---|---|---|---|
| 1 | **9.7** | 29.0 | **103 ms** | 105 ms | 93 ms | 67,974 | 0 |
| 4 | 10.5 | 31.4 | 382 ms | 385 ms | 236 ms | 73,674 | 0 |
| 8 | 10.5 | 31.6 | 758 ms | 768 ms | 582 ms | 74,171 | 0 |
| 16 | 10.5 | 31.5 | 1,522 ms | 1,531 ms | 941 ms | 73,946 | 0 |
| 32 | 10.5 | 31.6 | 3,039 ms | 3,160 ms | 1,591 ms | 74,105 | 0 |
| 64 | 10.4 | 31.1 | 6,090 ms | 6,545 ms | 4,151 ms | 72,916 | 0 |

## Kev-27B — the same three ladders

| C | 101 tokens req/s · p50 | 1,473 tokens req/s · p50 | 7,041 tokens req/s · p50 |
|---|---|---|---|
| 1 | **14.5** · 68 ms | **13.1** · 76 ms | **5.1** · 197 ms |
| 4 | 17.7 · 223 ms | 15.9 · 247 ms | 5.3 · 751 ms |
| 8 | 23.9 · 319 ms | 18.6 · 421 ms | 5.3 · 1,497 ms |
| 16 | 27.7 · 563 ms | 21.7 · 692 ms | 5.3 · 2,991 ms |
| 32 | 31.2 · 980 ms | 23.5 · 1,360 ms | 5.3 · 5,985 ms |
| 64 | **33.0** · 1,925 ms | 22.4 · 2,773 ms | 5.3 · 12,020 ms |
| input tok/s at the ceiling | 3,337 | **34,548** | 37,642 |

Zero errors in 4,608 requests here too.

## 9B against 27B on the same card

| | Kev-9B | Kev-27B | 27B / 9B |
|---|---|---|---|
| 101 tokens, C=1 | 43.2 req/s · 23 ms | 14.5 · 68 ms | 0.34× |
| 101 tokens, C=64 | 104.9 | 33.0 | 0.31× |
| 1,473 tokens, C=1 | 36.7 · 27 ms | 13.1 · 76 ms | 0.36× |
| 1,473 tokens, C=64 | 69.0 | 22.4 | 0.32× |
| 7,041 tokens, C=1 | 9.7 · 103 ms | 5.1 · 197 ms | 0.53× |
| 7,041 tokens, flat | 10.5 | 5.3 | 0.50× |
| prefill ceiling | ~74,000 in tok/s | ~37,600 | 0.51× |
| VRAM under load | 31,033 MiB | 79,757 MiB | 2.6× |

**Three times the parameters costs a third of the request throughput on short states and
half of it on long ones.** The gap is not constant: it is widest where the fixed cost per
request dominates and narrowest where both models are simply reading tokens.

**The prefill ceiling halves for a model three times the size.** 74,000 against 37,600
input tokens per second. A dense model three times larger should prefill at a third, not
a half — the 9B was not purely compute-bound at its own ceiling.

## What the ladders say

**The fixed cost per request dominates up to about a thousand tokens of state.** 23 ms
for 101 tokens against 27 ms for 1,473 — fourteen times the input for four more
milliseconds. What a request costs at that size is the question rows, the head and the
batching step, not reading the document.

**Past a few thousand tokens it is prefill, and prefill is flat.** The 7,041-token
ladder sits at 10.4–10.5 requests per second from C=4 to C=64 and never moves. Every
extra client is queue: p50 goes from 382 ms to 6,090 ms while throughput stays put. The
ceiling is ~74,000 input tokens per second.

**The middle ladder has the highest input throughput**, 101,626 tokens per second at
C=64, because at 1,473 tokens the card is still batching many states rather than
grinding one. Peak input throughput and peak request throughput are not the same
workload.

**Zero errors in 4,608 requests** across all three ladders.
