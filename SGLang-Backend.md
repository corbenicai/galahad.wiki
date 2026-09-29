<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# SGLang Backend

**A lasting disk layer underneath SGLang's RadixAttention.**

| | |
|---|---|
| **Status** | Works. Checked on live SGLang servers, including serving from Galahad with SGLang's own cache empty |
| **Needs** | SGLang, the Galahad Python package, and a licence ([Install](Install#option-3-with-sglang)) |

***

## In plain words

SGLang already reuses prompt memory very well **while it is running**. Its
RadixAttention keeps the common beginnings of prompts in GPU memory and shares
them across requests.

What it does not do is survive a restart. When the server stops, that memory is
gone.

Galahad sits **underneath** SGLang as the slower, lasting layer it can fall back
to. SGLang keeps doing what it is good at. Galahad catches what SGLang evicts,
and keeps it across restarts.

**It never replaces RadixAttention.** It is the layer below it.

### Example

A coding assistant restarts after a deploy. SGLang's own cache starts empty. The
first request for a file the team worked on all morning finds it in Galahad
instead of recomputing it.

***

## Using it

The full steps are in [Install](Install#option-3-with-sglang). The launch:

```bash
export GALAHAD_CACHE_DIR=/var/galahad
export GALAHAD_KEY_FILE=/var/galahad/store.key
export GALAHAD_LICENCE_FILE=/etc/galahad/licence.lic

python -m sglang.launch_server --model-path <model> \
  --enable-hierarchical-cache \
  --hicache-storage-backend dynamic \
  --hicache-storage-backend-extra-config \
    '{"backend_name":"galahad","module_path":"galahad_vllm.sglang_backend","class_name":"GalahadHiCacheStorage"}'
```

**No code, and nothing to register.** SGLang's `dynamic` backend loads the class
named in the config. SGLang prints:

```text
Creating dynamic storage backend 'galahad' (galahad_vllm.sglang_backend.GalahadHiCacheStorage)
```

**In your own Python entry point**, you can also register Galahad by name and
then use `--hicache-storage-backend galahad`:

```python
from galahad_vllm.sglang_backend import register_sglang_backend
register_sglang_backend()
```

***

## What is checked

**Memory is found again after a restart.** A restarted server finds what the
previous one saved.

**Galahad never stops your server.** If the store fails, Galahad reports "not
found" and counts the error, and SGLang keeps serving without it.

***

## Choosing a storage backend

SGLang's hierarchical cache uses one storage backend at a time. Galahad is one
you can choose, in place of another such as `mooncake` or `file`. Switching is a
change in the launch settings, not in your application.

## Limits

**Partial prefix hits are not offered on this path.** Galahad stores and returns
whole entries. SGLang's own RadixAttention continues to do prefix work above it.
Where prefix reuse matters, use the [vLLM Connector](vLLM-Connector).

**Measure the gain on your own workload.** How much time a restart saves depends
on your model, prompts and hardware.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| SGLang does not list `galahad` | used `--hicache-storage-backend galahad` without registering | use `dynamic` with the config above, or call `register_sglang_backend()` first |
| no `Creating dynamic storage backend 'galahad'` line | `--enable-hierarchical-cache` is missing | the disk layer sits under SGLang's hierarchical cache; turn it on |
| nothing found after a restart | the store path changed | `GALAHAD_CACHE_DIR` must point at the same store as before |
| errors counted, server still serving | Galahad failed safely | fix the underlying store; nothing is cached meanwhile |
| expecting partial prefix hits | this path stores and returns whole entries | use the [vLLM Connector](vLLM-Connector) where prefix reuse matters |

***

## Related

* [vLLM Connector](vLLM-Connector): the same idea for vLLM
* [Install](Install) · [API Reference](API-Reference)
