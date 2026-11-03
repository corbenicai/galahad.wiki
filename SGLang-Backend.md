# SGLang Backend

**A durable disk tier underneath SGLang's RadixAttention.**

| | |
|---|---|
| **Status** | ✅ **Works, verified live** — two ways to run it: on its own, or on top of a backend you already run |
| **Verified** | 29 September 2026, SGLang 0.5.20, A10G, Qwen3 8B, installed fresh as on the [Install](install.md#3-with-sglang) page: after SGLang's own cache was emptied, **1,792 of 1,824 prompt tokens** came from Galahad; 27 September 2026, RTX A6000, Gemma 4 31B: **152,832 tokens** served from Galahad |
| **Needs** | SGLang and the Galahad Python package ([Install](install.md#3-with-sglang)). Free on a homelab (up to 4 consumer GPUs); no licence |

***

## In plain words

SGLang already reuses prompt memory very well **while it is running**. Its
RadixAttention keeps the common beginnings of prompts in GPU memory and shares
them across requests.

What it does not do is survive a restart. When the server stops, that memory is
gone.

This sits **underneath** SGLang as the slower, durable layer it can fall back
to. SGLang keeps doing what it is good at; this catches what it evicts, and
keeps it across restarts.

⭐ **It never replaces RadixAttention.** It is the tier below it.

### The everyday example

A coding assistant restarts after a deploy. SGLang's own cache starts empty. The
first request for a file the team was working on all morning finds it here
instead of recomputing it.

***

## Using it

The full steps are in [Install](install.md#3-with-sglang). In short:

```bash
export GALAHAD_CACHE_DIR=/var/galahad
export GALAHAD_STORE_PASSPHRASE='a long passphrase'   # the store key (or GALAHAD_STORE_KEY_FILE)
export GALAHAD_ORG='your-org'

python -m sglang.launch_server --model-path <model> \
  --page-size 64 \
  --enable-hierarchical-cache \
  --hicache-io-backend direct --hicache-mem-layout page_first_direct \
  --hicache-storage-prefetch-policy wait_complete \
  --hicache-storage-backend dynamic \
  --hicache-storage-backend-extra-config \
    '{"backend_name":"galahad","module_path":"galahad_vllm.sglang_backend","class_name":"GalahadHiCacheStorage"}'
```

⚠ **Keep `--hicache-storage-prefetch-policy wait_complete`.** With SGLang's
default (`timeout`), SGLang can start computing before the memory has arrived
from disk, and then computes the whole prompt anyway.

⭐ **No code, and nothing to register.** SGLang's `dynamic` backend loads the
class named in the config. SGLang prints:

```text
Creating dynamic storage backend 'galahad' (galahad_vllm.sglang_backend.GalahadHiCacheStorage)
```

⚠ **In your own Python entry point** you can also register it by name and use
`--hicache-storage-backend galahad`:

```python
from galahad_vllm.sglang_backend import register_sglang_backend
register_sglang_backend()
```

***

## What is proven

⭐ **Memory survives a restart.** What was saved before SGLang stopped is found
again after it starts.

⭐ **It fails open.** If the store fails on every call, Galahad reports "not
found", counts the error, and **your server keeps serving**.

***

## Two ways to run it

### 1. `galahad` — on its own

Chosen instead of `mooncake`, `nixl`, `file`, `eic` or `aibrix`. A deployment
picks one. This is the setup above.

### 2. ⭐ `galahad+mooncake` — on top of Mooncake

**Galahad on top of a backend you already run**, rather than instead of it.

A fleet already running Mooncake keeps it — its network-shared pool, its
capacity, its operations — and gains what Galahad adds: byte-exact verified
restore, branching, per-tenant encryption.

| Call | Behaviour |
|---|---|
| `get` | **Galahad first.** A local hit never crosses the network. On a miss, ask Mooncake; on a hit there, keep a local copy so the next request is local |
| `set` | **both, Galahad first** |
| `exists` | either tier: a key is present if either has it |

⚠ **A value Galahad refuses to store is not served to the caller either.**
Only checked data is ever served.

⚠ **If Mooncake is down, Galahad keeps working on its own** and says so once in
the log.

Configured from SGLang's own configuration — **no application change**.

***

## What is not measured yet

⚠ **The size of the win on a real SGLang workload is not published.** If a
figure matters to your decision, ask for it to be measured on your workload
rather than inferred from the vLLM results.

⚠ **Partial prefix hits are not offered on this path.** It stores and returns
whole entries. SGLang's own RadixAttention continues to do prefix work above it.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| SGLang does not list `galahad` | used `--hicache-storage-backend galahad` without registering | use `dynamic` with the config above, or call `register_sglang_backend()` first |
| no `Creating dynamic storage backend 'galahad'` line | `--enable-hierarchical-cache` missing | the disk tier sits under SGLang's hierarchical cache; turn it on |
| nothing found after a restart | store path changed | `GALAHAD_CACHE_DIR` must point at the same store as before |
| errors counted, server still serving | fail open is working | fix the underlying store; nothing is being cached meanwhile |
| expecting partial prefix hits | this path stores and returns whole entries | use the [vLLM connector](vllm-connector.md) where prefix reuse matters |

***

## Related

* [vLLM Connector](vllm-connector.md) — the same idea for vLLM
* [Install](install.md) · [API Reference](api-reference.md)
