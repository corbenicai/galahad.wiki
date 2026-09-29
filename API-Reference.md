<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# API Reference

**Every function in `libgalahad.so`, grouped by what you are trying to do.**

| | |
|---|---|
| **Functions** | **104**, all exported from `libgalahad.so`: 91 in `merlin.h` (Taliesin and storage), 13 in `galahad_blaise.h` ([Blaise](#11-blaise-the-document-library)) |
| **Headers** | `merlin.h` and `galahad_blaise.h`: the only two you include |
| **ABI** | **1.31** |

The C functions use the `merlin_` prefix. That is only the name of the C
interface; the product is Galahad. See [Names](Names).

**This page is the index, not the manual.** Each function's full contract, its
error codes and its argument rules are in the two headers. This page tells you
which function you want.

***

## Reading any of these

**Every fallible call returns `merlin_status`.** Nothing throws, ever. Every
failure comes back as a code.

```c
merlin_status st = merlin_lookup(...);
if (st != MERLIN_OK) {
    fprintf(stderr, "%s: %s\n", merlin_status_string(st), merlin_last_error());
}
```

`merlin_status_string()` names the code (`MERLIN_OK`, `MERLIN_ERR_*`).
`merlin_last_error()` adds the detail for the last failure on this thread.

***

## 1. Starting and stopping

| Function | What it is for |
|---|---|
| `merlin_init` | start the library. See [Install](Install) for the two required fields |
| `merlin_shutdown` | stop it. Always call it: skipping it keeps your data, but the next start is less warm |
| `merlin_rehydrate` | reload what is stored on disk after a restart |
| `merlin_checkpoint` | write pending records to disk |
| `merlin_abi_version` · `merlin_version_string` | which version you have |
| `merlin_last_error` · `merlin_status_string` | why the last call failed |
| `merlin_index_rank_stores` | **several GPUs:** make what other processes stored findable here. The vLLM connector calls it for you |

**`merlin_init`, `merlin_rehydrate` and `merlin_shutdown` are not thread
safe.** Call them from one thread at startup and shutdown. Everything else on
this page is safe to call from several threads at once.

***

## 2. The request path

This is the loop a serving host runs for every request.

| Function | What it is for |
|---|---|
| `merlin_hash_tokens` | turn a tokenised prompt into a key |
| `merlin_lookup` | is this stored? Returns miss, in GPU memory, or on disk |
| `merlin_lookup_confirmed` | the same, with a second fingerprint checked |
| `merlin_load_block` | read a stored block back |
| `merlin_deposit_from_context` · `merlin_deposit_bytes` | store what you just computed |
| `merlin_register_vram` · `merlin_register_vram_confirmed` | tell Galahad a block is held in GPU memory |
| `merlin_release_context` | done with this context |
| `merlin_should_graft` | is reuse worth it here, on this hardware? |
| `merlin_min_useful_prefix` | the shortest prompt for which reuse pays off |
| `merlin_lookup_longest` | the longest stored prefix of this prompt |
| `merlin_lookup_stepped` | the same, on a step size you pass |
| `merlin_grid_snap` · `merlin_grid_points` · `merlin_grid_snap_aligned` | the prompt lengths to save at, so that a later lookup finds them |
| `merlin_window_first_block` | for sliding window models: the first page a reading of this length still needs |

**Prefer the `_confirmed` variants.** Confirmed lookups check a second
fingerprint, so a reuse decision rests on two independent checks. A wrong reuse
gives fluent, wrong output rather than an error. See
[Collision Safety](Collision-Safety).

***

## 3. Prefix sharing

For fleets of agents that share a long common preamble. See
[Prefix Sharing](Prefix-Sharing).

| Function | What it is for |
|---|---|
| `merlin_hash_prefix_chain` | key a sequence by its prefixes |
| `merlin_lookup_prefix` | find the longest stored prefix of this prompt |
| `merlin_deposit_chain` | store a sequence so that later prompts can reuse its prefixes |

**`chunk_size` must be at least 64 tokens.** A smaller value is refused with
`MERLIN_ERR_INVALID_ARG`.

***

## 4. Branching and snapshots

See [Branching and Snapshots](Branching-and-Snapshots).

| Function | What it is for |
|---|---|
| `merlin_fork_branch` | a new branch from an existing one, sharing its memory |
| `merlin_list_branches` · `merlin_discard_branch` | manage them |
| `merlin_snapshot_branch` | mark a moment you can return to |
| `merlin_restore_snapshot` | return to it, bit for bit, even after a restart |
| `merlin_checkpoint_branch` | write one branch's records to disk |
| `merlin_rewind` · `merlin_set_rewind_permission` | step a session back |

**On a serving engine (vLLM, SGLang)** the plug-in uses these instead:

| Function | What it is for |
|---|---|
| `merlin_branch_configure` · `merlin_branch_reset` | set the limits (memory held, time to live) |
| `merlin_branch_point_tokens` | where a branch point falls in a prompt |
| `merlin_branch_fork` · `merlin_branch_pin_update` · `merlin_branch_discard` | open a branch, record what it holds, close it |
| `merlin_branch_take_releases` | the pages the engine may now free |
| `merlin_branch_snapshot` · `merlin_branch_snapshot_poll` · `merlin_branch_restore` | name a moment, commit it, return to it |
| `merlin_branch_get_stats` | forks, snapshots, restores, refusals |

**`merlin_rewind` is half of the job.** You must also cut your own conversation
history back. Do both, or neither: the library cannot see your history.

***

## 5. Tenants

For separate customers or trust domains sharing one machine. See
[Tenant Isolation](Tenant-Isolation).

| Function | What it is for |
|---|---|
| `merlin_set_tenant_salt` · `merlin_get_tenant_salt` | keeps tenants apart |
| `merlin_reserve_tenant_vram` | guarantee a tenant some capacity |
| `merlin_get_tenant_stats` · `merlin_reset_tenant_stats` | per tenant hits, misses, and evictions caused and suffered |
| `merlin_forget_tenant` | erase a tenant's data, for example for a GDPR request |

**Reservations are off unless you set them.** The default reservation is zero,
so an unconfigured deployment has no protection against one noisy tenant. Per
tenant pressure is *visible* by default; it is not *prevented* by default.

***

## 6. Encryption

See [Encryption at Rest](Encryption-at-Rest).

| Function | What it is for |
|---|---|
| `merlin_set_key_provider` | supply your key manager. **Call this BEFORE `merlin_init`**, or init refuses |
| `merlin_use_file_key_provider` | a key from a file, **for trying it out only**: the library prints `UNSAFE` every time |
| `merlin_key_failure_count` | how many key operations have failed |

**On failure your provider must return 0, never 1 with part of a key.** Half a
key is worse than no key.

***

## 7. Attribution and replay

See [Agent Connectors](Agent-Connectors) and [Replay](Replay).

| Function | What it is for |
|---|---|
| `merlin_record_step` | record one step of an agent run |
| `merlin_attribute_failure` | which layer caused a failure: application, model, or memory |
| `merlin_replay_start_trace` · `merlin_replay_stop_trace` | record a run to a bundle |
| `merlin_replay_trace_output` · `merlin_replay_trace_tool` | what the run produced |
| `merlin_replay_compare` | replay a bundle and find the first difference |
| `merlin_replay_check_scope` | can this bundle be replayed **here**? |
| `merlin_replay_last_report` | the detail of the last comparison |

**A scope mismatch is not a test failure.** Check scope first: a bundle recorded
on different hardware tells you something different from a bundle that really
changed.

***

## 8. Memory management and placement

| Function | What it is for |
|---|---|
| `merlin_mark_immutable` · `merlin_clear_immutable` · `merlin_is_immutable` | protect a block from eviction |
| `merlin_begin_idle` · `merlin_end_idle` | mark a window where background work may run |
| `merlin_set_host_allocator` | supply your own host memory allocator |
| `merlin_set_transport_cost` | tell Galahad what moving data costs on your hardware |
| `merlin_router_set_calibration` | give Galahad your hardware's measured timings |
| `merlin_get_stats` | hits, misses, bytes, evictions |
| `merlin_get_savings` | what reuse saved, in seconds and money. See [Cost Reporting](Cost-Reporting) |
| `merlin_set_disk_budget` · `merlin_disk_bytes_written` | cap what Galahad may write, and always leave some disk free |
| `merlin_pinned_budget` · `merlin_pinned_round` · `merlin_pinned_slots` | size the pinned host buffers a loader uses, from the machine's memory |
| `merlin_telemetry_stats_get` · `merlin_telemetry_set_host_kinds` | the library's own event log: what it wrote, and which events the host writes itself |

***

## 9. Paged layouts

For hosts whose KV cache lives in pages, such as vLLM.

| Function | What it is for |
|---|---|
| `merlin_set_paged_layout` · `merlin_get_paged_layout` | describe your page layout |
| `merlin_set_paged_layout_bounds` | the limits of that description |
| `merlin_gather_blocks` · `merlin_scatter_blocks` | move pages in and out |

**Always set `struct_size` on the layout struct.** A caller that does not is
refused, so the library never reads past the end of your struct.

***

## 10. Composition and other

| Function | What it is for |
|---|---|
| `merlin_fuse_blocks` | use several stored blocks together in one context |
| `merlin_dedup_text` | a text deduplication helper |
| `merlin_reload_licence` | pick up a new licence without restarting |

***

## 11. Blaise, the document library

`#include "galahad_blaise.h"`. Blaise keeps your documents as exact text. See
[Names](Names).

| Function | You pass | You get |
|---|---|---|
| `galahad_blaise_available` | nothing | 1 if this library was built with Blaise, 0 if not |
| `galahad_blaise_create` | a pointer to fill | a new, empty library handle |
| `galahad_blaise_destroy` | the handle | nothing; the handle is freed |
| `galahad_blaise_add_document` | the handle, a title, the text and its length | the ids of the chapters the document received |
| `galahad_blaise_chapter_count` | the handle | how many chapters are held |
| `galahad_blaise_map` | the handle and a buffer | a text overview of the chapters held |
| `galahad_blaise_chapter_code` | a chapter id | that chapter's short code |
| `galahad_blaise_chapter_of_code` | a short code | the chapter id it stands for |
| `galahad_blaise_find` | the handle, a question and `k` | up to `k` chapter ids with scores, best first |
| `galahad_blaise_text` | the handle, a chapter id and a buffer | that chapter's exact text, byte for byte as added |
| `galahad_blaise_label` | the handle, a chapter id and a buffer | that chapter's label: title and heading |
| `galahad_blaise_get_stats` | the handle and a stats struct (set `struct_size`) | documents, chapters and bytes held |
| `galahad_blaise_status_string` | a status code | its name |

**Calls that fill a buffer use two calls.** Pass `out = NULL` first to learn the
size in `*out_len`, then call again with a buffer that big. A buffer that is too
small returns `GALAHAD_BLAISE_BUFFER_SMALL`.

**`find` returning zero chapters is a real answer** ("nothing matches"), not an
error.

**`GALAHAD_BLAISE_NO_STRUCTURE` from `add_document` is a warning, not a
failure.** The text is stored.

**One handle is for one thread at a time.** Separate handles are independent.

**A library built without Blaise still exports these names.** Every call then
returns `GALAHAD_BLAISE_DISABLED`. Check `galahad_blaise_available()` at run
time.

***

## Version compatibility

```c
int major = 0, minor = 0;
merlin_abi_version(&major, &minor);
printf("ABI %d.%d -- %s\n", major, minor, merlin_version_string());
```

**MAJOR breaks, MINOR adds.** A library with the same MAJOR and a MINOR at least
as new as the features you use will link and run. A newer MINOR is always
accepted: that is what the `struct_size` fields are for.

**New features arrive as a new function, never as a new argument on an old
one.** Your compiled code keeps working.

***

## Related

* [Install](Install): get this far first
* [Agent Connectors](Agent-Connectors) · [Branching and Snapshots](Branching-and-Snapshots) · [Prefix Sharing](Prefix-Sharing)
