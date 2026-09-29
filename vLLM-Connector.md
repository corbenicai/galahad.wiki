<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# vLLM Connector

**Let a vLLM server reload prompt memory from disk: after a restart, on one GPU
or across many.**

| | |
|---|---|
| **Status** | Works on vLLM. Output is identical, and memory is byte exact across a restart, on one GPU and on models split over several |
| **Needs** | vLLM, the Galahad Python package, and a licence ([Install](Install#option-2-with-vllm)) |

***

## In plain words

When a vLLM server restarts (a deploy, a crash, a node being replaced), all the
prompt memory it had built up is gone. The first users after a restart wait for
work the server had already done minutes earlier.

The connector plugs into vLLM's own connector interface and writes that memory
to disk. After a restart it is read back, so the server starts warm instead of
empty.

**Your output does not change.** The token ids vLLM generates are identical with
the connector attached and with it removed.

### Example

A support assistant restarts at 3 a.m. for a routine deploy. Without Galahad,
the first fifty customers next morning each wait while the server re-reads the
same handbook. With Galahad, the server already knows it.

***

## What is checked

**Output identity.** vLLM's generated token ids are identical with and without
the connector.

**Byte exact across a real restart.** Memory saved from the GPU and loaded back
after a full process restart is 100% byte identical.

***

## Using it

The full steps are in [Install](Install#option-2-with-vllm). In short:

```bash
export GALAHAD_CACHE_DIR=/var/galahad          # the store, on fast local disk
export GALAHAD_KEY_FILE=/var/galahad/store.key # or your key manager
export GALAHAD_LICENCE_FILE=/etc/galahad/licence.lic

vllm serve Qwen/Qwen3-8B \
  --kv-transfer-config '{"kv_connector":"GalahadConnector","kv_role":"kv_both","kv_load_failure_policy":"recompute"}'
```

vLLM finds the connector by itself: the package registers a vLLM plugin.

**Short prompts are not saved.** Below `GALAHAD_MIN_TOKENS` (default 256),
re-reading is cheaper than loading, so the connector does not save them.

**Put these settings in your unit file or launch script, not only in your
shell.** Settings that live only in the shell you started the server from are
gone at the next restart, and the failure looks unrelated.

### Several GPUs

Split the model the way you normally would (`--tensor-parallel-size 4`, or
pipeline parallel). **Nothing else changes.** Each GPU keeps its own part of the
memory in its own store (`blocks-rank-tp0` to `tp3`), and vLLM's scheduler reads
all of them.

**A prompt counts as remembered only when every GPU has its part.** Half the
attention heads is not a partial answer, it is a wrong one. So if a part is
missing on one GPU, it is a miss on all of them.

### A damaged block on disk

With `"kv_load_failure_policy":"recompute"`, a block that cannot be read (a
damaged file, a disk error) is refused, vLLM works that prompt out again, and
the user gets the right answer. Galahad then never offers that block again, on
any GPU.

**vLLM's default is `fail`**: the request returns an error instead. Set
`recompute` unless you want failures to be loud.

***

## Tested models

**30 of 30 work** on vLLM 0.30, NVIDIA A10G GPUs (24 GB each). "Works" means
three things, every time: the model answered, Galahad saved its memory to disk,
and after vLLM's own GPU cache was emptied, Galahad loaded it back.

| Family | Models | GPUs |
|---|---|---|
| **Qwen3** | 8B · 14B · 32B · Coder 30B-A3B | 1 · 2 · 4 · 4 |
| **Qwen3.5 / 3.6 / 3.8** (hybrid) | 3.5 9B · 3.6 35B-A3B · 3.8 27B | 2 · 4 · 4 |
| **Gemma 4** | 12B · 26B-A4B · 31B | 2 · 4 · 4 |
| **Mistral** | Ministral 3 8B · Ministral 3 14B · Mistral Small 3.2 24B · Devstral Small 2 24B | 1 · 2 · 4 · 4 |
| **GLM** | 4.6V-Flash 9B · 4.7-Flash 30B-A3B | 2 · 4 |
| **Llama** | 3.1 8B Instruct · 3.3 70B Instruct | 1 · 4 |
| **DeepSeek-R1 distills** | Qwen 7B · Llama 8B · Qwen 14B · Qwen 32B · Llama 70B · R1-0528 Qwen3 8B | 1 · 1 · 2 · 4 · 4 · 1 |
| **Phi-4** | 14B · Reasoning 14B | 2 · 2 |
| **GPT-oss** | 20B | 2 |
| **Nemotron 3** | Nano 30B-A3B | 4 |
| **Olmo 3** | 7B · 32B | 1 · 4 |

Some models ran as a different build of the same model, because of the test
GPU, not because of Galahad:

| Model | Ran as | Why |
|---|---|---|
| Ministral 3 8B / 14B | Mistral's own BF16 build | the listed build is FP8, and the A10G cannot run FP8 |
| Devstral Small 2 24B | a BF16 build | the listed build is FP8 |
| Llama 3.3 70B · R1 Distill Llama 70B | FP8 builds | the full-precision weights do not fit in the test GPUs |

**Hybrid models** (Qwen3.5 / 3.6 / 3.8) mix normal attention layers with layers
that keep a fixed-size running summary instead of a per-word memory. Galahad
saves both together, and restores both or neither. After a load, the answer is
**token-identical** to the answer with Galahad switched off.

**A model not on this list will most likely work.** The connector reads each
model's memory layout from what vLLM actually allocates. If it cannot describe
a layout, it says so at startup (`hybrid KV plan unavailable` or `NOT CACHING`),
and vLLM serves normally, without memory. It never guesses.

***

## Sharing a preamble between requests

If many of your requests begin the same way (a system prompt, a policy
document, a tool schema), they can share that beginning instead of each
computing it:

```bash
export GALAHAD_PAYLOAD_ORDER=chunk     # default: layer
```

| | |
|---|---|
| **What it does** | lets requests that start the same way share that start |
| **What it costs** | chunk sharing costs extra storage |
| **When to leave it off** | when your requests do not share a beginning. Then the extra storage is the only effect |

**Set `GALAHAD_PAYLOAD_ORDER` once, before first use.** Changing it on a running
deployment starts a fresh cache. The old entries are not lost or misread, they
are simply not looked for. A value other than `layer` or `chunk` is refused
with an error, not ignored.

See also [Prefix Sharing](Prefix-Sharing).

### Checking it works

The connector reports its counters to **your server's log**, on a line that
begins with `KV Transfer metrics`:

```bash
grep 'KV Transfer metrics' /path/to/your/server.log | tail -1
```

```text
... hits_disk=3, loads=3, saver_chain_saved=1, chain_hits=3, hit_rate=25.0
```

| Counter | What it tells you |
|---|---|
| `chain_hits` | requests that **reused a shared beginning** |
| `saver_chain_saved` | requests stored so their beginning can be shared |
| `saver_chain_fallback` | requests stored the ordinary way instead (see below) |
| `hits_disk` · `hit_rate` | reuse of any kind |

**`chain_hits` stays at zero while `hits_disk` climbs:** reuse is happening the
ordinary way, not through shared beginnings. Usually `GALAHAD_PAYLOAD_ORDER` is
not set, or your requests do not really share a beginning.

**`saver_chain_fallback` climbs:** the setting is on, but some saves could not
use it, so those requests are stored the ordinary way. Nothing is lost. The
sharing simply does not apply to them.

**Read the counters from a line printed after the work.** They are figures per
report, not running totals. An old line still shows old numbers and can look as
if nothing has moved.

***

## Models with sliding windows

Models such as Gemma 4 mix sliding-window and full-attention layers. vLLM keeps
them in separate page groups (its hybrid KV manager), so a sliding layer holds
only its window.

**Galahad works with that manager on.** A sliding layer keeps only its window in
GPU memory, and Galahad saves only that window. On Gemma 4 31B this gave 2.3
times more room for memory in the GPU, and a saved reading of about a fifth of
the size.

With Galahad attached, vLLM logs `hybrid KV manager ON` for Gemma 4 and Olmo 3
models.

**If the log says `hybrid-attention model + no SupportsHMA`**, the installed
package is not the current one. Install the current package.

***

## What you gain

**The work is not done again.** A reused prompt costs no prefill at all: no GPU
cycles, no energy, no queue time, no capacity used.

| | |
|---|---|
| **GPU work avoided** | the prefill never runs |
| **capacity freed** | those GPU-seconds serve other requests |
| **time to first token** | the user waits for a load, not a computation |
| **throughput** | depends on your hardware and your storage |

**A slower GPU gains more.** A fast GPU prefills quickly, so avoiding a prefill
is worth less there. See [Performance](Performance).

Loading is asynchronous by default, so vLLM keeps serving other requests while
a memory loads. Leave `GALAHAD_ASYNC_LOAD` at its default (on).

***

## Storage

**Use a fast local disk.** Network storage is about 17 times slower than local
disk (780 ms instead of 44 ms for the same block). Galahad warns at startup if
your block folder is not local, but does not refuse: a slow load still beats
recomputing.

***

## TensorRT-LLM

A TensorRT-LLM connector is not yet available.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| no `[galahad]` lines at startup | the package is not installed in vLLM's environment | `pip install` it into the same environment as vLLM |
| `caching ENABLED` never appears | the model's layout is not supported yet | the startup line says why; vLLM serves normally |
| nothing saved | prompts shorter than `GALAHAD_MIN_TOKENS` | expected. Lower it only if loading beats re-reading on your hardware |
| nothing saved, log says no licence | the licence is missing, or covers fewer points | see [Install](Install#step-0-the-licence-every-install-needs-one) |
| no hits after a restart | the store moved | `GALAHAD_CACHE_DIR` must point at the same store as before |
| HTTP 500 once, `KV load failure` in the log | a block on disk is damaged, and the policy is `fail` | set `"kv_load_failure_policy":"recompute"` |
| much slower than expected | the store is on network storage | the startup warning names it; use a local disk |
| throughput unchanged | asynchronous loading switched off | leave `GALAHAD_ASYNC_LOAD` at its default (on) |

***

## Related

* [Install](Install) · [API Reference](API-Reference)
* [Prefix Sharing](Prefix-Sharing): for fleets with a shared preamble
* [SGLang Backend](SGLang-Backend): the same idea for SGLang
* [Performance](Performance)
