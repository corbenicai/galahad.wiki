<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Prefix Sharing

**Many agents, one shared beginning, computed once.**

| | |
|---|---|
| **Status** | Works through the C API, and through the vLLM connector with [one setting](#through-the-vllm-connector) |
| **Saving** | **23.1x fewer prefill tokens** at 50 agents |
| **Minimum chunk** | **64 tokens**. Smaller values are refused. |

***

## In plain words

Agents that do the same job usually start from the same instructions: the same
handbook, the same rules, the same system prompt. Normally every agent reads all
of it before it starts.

With prefix sharing, they share that reading. The common beginning is computed
once. Each agent only pays for the part that is different: its own question.

The saving grows with the number of agents.

### Example

Fifty support agents all work from the same 2,000-word policy document. One of
them reads it. The other 49 start from the same understanding and go straight to
their own customer's question.

***

## The basics

**How it works**
1. Many requests often start with the same text: rules, a handbook, a system prompt.
2. Galahad saves that shared start once.
3. Every next request reuses it and only computes its own, different part.

**How to use it**
1. **With vLLM:** set `GALAHAD_PAYLOAD_ORDER=chunk` once, before first use.
2. **With the C API:** call `merlin_router_set_calibration` once at start-up, then save and look up in pieces of at least 64 tokens.
3. Check the counters to see how much was reused.

***

## What it saves

Measured on an NVIDIA A40:

| Agents | Prefill tokens | Saving |
|---|---:|---:|
| 4 | 8,392 → 2,248 | **3.7x** |
| 10 | 20,980 → 2,548 | **8.2x** |
| 50 | 104,900 → 4,548 | **23.1x** |
| 200 | 419,600 → 12,048 | **34.8x** |

**Wall clock at 50 agents: 39.09 s → 7.27 s (5.4x).** Mean time to first token:
706 ms → 57 ms.

Token saving and wall-clock saving are different numbers. Use the one that
matches your question.

**When it helps less:** if your agents share only a short beginning and then do
long, different tasks, the saving is small. For example, 256 shared tokens
before a 2,048-token task is a poor case.

***

## Correctness

Memory built from shared chunks is **bit identical** to computing everything
fresh. Each agent gets the same internal state and the same output as with a
full prefill.

***

## Only shared beginnings

**Only a shared *beginning* can be reused. A shared middle cannot.**

The same words at a different position give different internal state. Two
documents that share a paragraph in the middle share nothing that can be reused.
This is how the models work.

***

## Through the vLLM connector

Set one variable, **once, before first use**:

```bash
export GALAHAD_PAYLOAD_ORDER=chunk     # default: layer
```

| Value | Meaning |
|---|---|
| `layer` | default. Whole prompts are reused. |
| `chunk` | prefix sharing on. Requests that share a beginning reuse it, in steps of 64 tokens. |

Any other value is refused at start-up.

* **Sharing uses extra storage.** It pays off when many requests share a long
  beginning.
* **Do not change it on a running deployment.** After a change, the existing
  cache is not found and fills again from empty. Nothing is read incorrectly.

***

## Through the C API

**Step 1, once at start-up:** calibrate the router.

```c
merlin_router_set_calibration(prefill_ns_per_token,   /* your measured prefill time per token */
                              read_ns_per_byte,       /* your measured storage read time per byte */
                              kv_bytes_per_token,     /* your model's memory size per token */
                              0);                     /* 0 = built-in overhead */
```

**Without this call, nothing is reused.** Every prefix lookup is declined.

**Step 2, per request:**

```c
/* Is reuse worth it on this storage? (in tokens) */
int32_t min_tokens = merlin_min_useful_prefix(MERLIN_TRANSPORT_LOCAL);

/* Find the longest saved beginning */
merlin_prefix_result r = {0};
r.struct_size = sizeof r;
merlin_lookup_prefix(tokens, n_tokens, tenant_id, 64, MERLIN_TRANSPORT_LOCAL, &r);
/* r.tokens_cached tokens are ready; prefill only the rest */

/* Save this request's chunks so later requests can share them */
merlin_deposit_chain(tokens, n_tokens, tenant_id, 64, chunk_bytes, chunk_lens, n_chunks);
```

See [API Reference](API-Reference) for every argument, and for
`merlin_hash_prefix_chain`.

**Ask `merlin_min_useful_prefix` first.** Below that length, reuse costs more
than it saves. The number depends on your hardware.

### 64 tokens is a minimum, and it is enforced

```c
merlin_lookup_prefix(tokens, n, tenant_id, 32, MERLIN_TRANSPORT_LOCAL, &r);   /* MERLIN_ERR_INVALID_ARG */
```

A `chunk_size` below 64 (`MERLIN_MIN_CHUNK_TOKENS`) is **refused, not rounded
up**. Below 64 tokens, the result is no longer bit identical.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `MERLIN_ERR_INVALID_ARG` on a prefix call | `chunk_size` below 64 | use 64 or more |
| every prefix lookup is declined | the router is not calibrated | call `merlin_router_set_calibration` once at start-up |
| `merlin_min_useful_prefix` returns `INT32_MAX` | not calibrated, or reuse is slower than recomputing on this storage | calibrate; check your storage speed |
| `tokens_cached` is 0 and `declined_reason` is `MERLIN_GRAFT_DECLINED_BY_ROUTER` | the prefix is saved but too short to be worth reusing | expected; the request prefills |
| prefix lookups always miss | the prefix was never saved as a chain | C API: call `merlin_deposit_chain`. vLLM: set `GALAHAD_PAYLOAD_ORDER=chunk` |
| the saving is much smaller than the table | short shared beginning, long different tasks | expected for this workload |
| everything misses after changing `GALAHAD_PAYLOAD_ORDER` | expected after a change | the cache fills again; set it once, before first use |

***

## Related

* [API Reference](API-Reference)
* [Agent Connectors](Agent-Connectors)
* [vLLM Connector](vLLM-Connector)
* [Install](Install)
