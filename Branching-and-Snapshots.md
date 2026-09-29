<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Branching and Snapshots

**Explore many possibilities from one memory, without copying it.**

| | |
|---|---|
| **Status** | ✅ **Works** |
| **Verified** | 17 September 2026, RTX PRO 4500 Blackwell: a snapshot restored after a restart gives **bit identical** model output, and nothing decoded after the snapshot leaks in |
| **Needs** | the shipped `libgalahad.so` or the Galahad Python package |
| **vLLM / SGLang** | use the `galahad_branch` request flag instead ([see below](#on-vllm-or-sglang)) |

***

## In plain words

An agent that searches tries one idea, then another, then a third, all starting
from the same understanding of the problem.

Normally each attempt needs its own copy of that memory. Ten attempts, ten
copies, ten times the GPU memory. That is what stops teams running wide searches.

**Branching shares the memory instead of copying it.** Every branch reads the
same underlying state; only the parts a branch actually *changes* get their own
storage. Ten branches cost close to one, until they genuinely diverge.

**Snapshots** are the same idea across time: mark the state at a moment, keep
working, and come back to that exact moment later, including after a restart.

### The everyday example

A chess engine considering ten opening moves. Every line begins from the same
board, thought about in the same way. Copying that thinking ten times is waste:
the lines only differ *after* the first move.

Here, all ten share it, and each pays only for what makes it different.

***

## What it gives you

| | |
|---|---|
| **Fork a branch** | costs bookkeeping, not memory |
| **Branches are isolated** | writing in one never changes another |
| **Snapshot a branch** | a point in time you can return to |
| **Restore after a restart** | ⭐ the state comes back **bit identical**, not approximately |
| **Discard a branch** | drops what it added; shared state is untouched |

⭐ **Measured:** the model's output after snapshot, restart and restore is **bit
identical** to the moment of capture. 30 tokens decoded *after* the snapshot
were absent from the restored branch: **276 tokens restored, 276 expected.**

⭐ **A damaged snapshot is refused**, with an error, rather than restored.

***

## The API

```c
merlin_fork_branch(int32_t parent_seq, void* context, int32_t* out_seq);
merlin_list_branches(void* context, int32_t* out, size_t cap, size_t* out_count);
merlin_discard_branch(int32_t seq, void* context);

merlin_checkpoint_branch(int32_t seq, void* context, int32_t* out_seq);
merlin_snapshot_branch(int32_t seq, void* context, uint64_t* out_snapshot_id);
merlin_restore_snapshot(uint64_t snapshot_id, void* context, int32_t seq);
```

`context` is your llama.cpp context handle, passed as an opaque pointer. These
six functions need a Galahad build with llama.cpp inside; **the official wheel
is built this way.** A library built without it still exports them, so your
code links, but at run time they answer `no KV transport backend in this build`.

With vLLM or SGLang, the plug-in uses the `merlin_branch_*` functions instead;
see [API Reference §4](API-Reference#4-branching-and-snapshots).

**Checkpoint or snapshot?**

| | checkpoint | snapshot |
|---|---|---|
| cost | very low | higher: the state is written to disk |
| survives a restart or a crash | **no** | **yes** |
| use it for | undo inside one run, backtracking in a search | crash recovery, long pauses, moving work between processes |

⚠ **Do not build crash recovery on a checkpoint.** It is gone when the process
ends.

**Things to know when you call the API:**

* Create your llama.cpp context with `kv_unified` turned on. Without it, fork
  returns `invalid argument`.
* A context has at most 256 sequence ids. When they are all in use, fork
  returns `refused: over a configured cap`. Your search loop must handle this.
* `merlin_list_branches` refuses a buffer that is too small. It still sets
  `out_count` to the number needed, so you can resize and call again.
* Discard branches you no longer need. Shared memory that another branch still
  uses is kept.

***

## Starting the library

```c
merlin_config cfg;
memset(&cfg, 0, sizeof cfg);
cfg.struct_size       = sizeof cfg;             /* required */
cfg.ledger_path       = "/var/galahad/ledger.bin";
cfg.block_dir         = "/var/galahad/blocks";
cfg.tenancy           = MERLIN_TENANCY_SINGLE;  /* required, no default */
cfg.model_fingerprint = your_fingerprint;       /* required, no default */

merlin_init(&cfg);
```

### Two fields have no default

**`tenancy`**: a server that does not state its mode **refuses to start**:

```text
merlin_init(tenancy=UNSET) → tenancy mode not configured
```

A wrong guess would not fail loudly: it would miss every lookup, or serve one
tenant's memory to another. See [Tenant Isolation](Tenant-Isolation).

**`model_fingerprint`** identifies the model, tokenizer and quantisation. Memory
is only shared between identical fingerprints, because reusing it across a
mismatch gives fluent, **wrong** output rather than an error.

### `struct_size` protects you across versions

```text
merlin_init(struct_size=8) → ABI/struct_size mismatch
```

A caller built against a mismatched header is refused, rather than having its
struct misread.

***

## Every bad call names its reason

| Call | Answer |
|---|---|
| `merlin_fork_branch` with no context | `invalid argument` |
| `merlin_fork_branch` on a context without `kv_unified` | `invalid argument` |
| `merlin_fork_branch` with all sequence ids in use | `refused: over a configured cap` |
| `merlin_discard_branch` on a sequence that is not a branch | `not found` |
| `merlin_restore_snapshot` with an unknown id | `not found` |
| `merlin_restore_snapshot` under a different model | `model fingerprint mismatch; refused rather than grafted` |
| any branch or snapshot call on a build without llama.cpp | `no KV transport backend in this build` |

***

## On vLLM or SGLang

vLLM and SGLang already share a common prefix between requests. What Galahad
adds, **only for a request that carries the `galahad_branch` flag**, is:

| Op | What it does |
|---|---|
| `fork` | keeps the branch point in GPU memory while the tree is open |
| `snapshot` | saves that prefix under a name you choose; it survives eviction and a restart |
| `restore` | starts a new request from a snapshot, loaded instead of recomputed |
| `discard` | with an `id`: closes that branch or drops that snapshot; without an `id`: closes the whole tree |

The flag looks like this:

```json
{"galahad_branch": {"op": "fork", "tree": "t1", "id": "try-3", "at_tokens": 1100}}
```

* **vLLM:** put it in `kv_transfer_params`. The answer comes back in the
  response's `kv_transfer_params`, with a verdict and a reason.
* **SGLang:** put it in `custom_params`. The answer is written to the server log.

Requests without the flag are not changed. Setup details are on
[vLLM Connector](vLLM-Connector) and [SGLang Backend](SGLang-Backend).

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `tenancy mode not configured` | `cfg.tenancy` left at `UNSET` | set `SINGLE` or `MULTI`; there is no default |
| `ABI/struct_size mismatch` | header and library disagree | use the header shipped with the library |
| `no KV transport backend in this build` | the library you loaded was built without llama.cpp inside | use the shipped `libgalahad.so` or the official wheel |
| `invalid argument` on fork | no engine context passed, or `kv_unified` is off | pass your context handle; turn on `kv_unified` |
| `refused: over a configured cap` on fork | all 256 sequence ids are in use | discard finished branches first |
| branches use more memory than expected | they have genuinely diverged | sharing only covers what is unchanged |

***

## Related

* [Agent Connectors](Agent-Connectors): driving this from an agent framework
* [Prefix Sharing](Prefix-Sharing) · [API Reference](API-Reference)
