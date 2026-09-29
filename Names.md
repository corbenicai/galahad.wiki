<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Names

**One name per part, and what each one is for.**

***

## In plain words

**Galahad is the product.** It is the whole system you install and run.

Inside it are two memories. Each one keeps a different kind of thing.

| Name | What it is | The question it answers |
|---|---|---|
| **Galahad** | **the product**: the whole system | *it is the thing you install* |
| **Taliesin** | the **memory for thinking**: the model's own computed state (the KV cache), saved byte-exact | *"have I already computed this?"* |
| **Blaise** | the **document library**: your documents, kept as exact text | *"what does the document say, word for word?"* |

**Those are the names.** Everything else in Galahad is a **function**, not a
part with a name of its own: attribution, replay, branching, forgetting, cost
reporting. You call them through the [API Reference](API-Reference).

The names come from the legend: Galahad completed the quest, Taliesin was the
bard who remembered everything exactly, and Blaise was the scribe who wrote the
record down.

***

## What each memory saves you

| | **Taliesin** | **Blaise** |
|---|---|---|
| what it keeps | what the model **already worked out** | **your documents** |
| what it saves you | the work of reading the same text again | keeping and finding the exact text yourself |

Both memories share the same protection:
[Encryption at Rest](Encryption-at-Rest), [Tenant Isolation](Tenant-Isolation)
and [Collision Safety](Collision-Safety).

***

## What you install, and the names in code

**You install Galahad:** one file, `libgalahad.so`, with both memories inside.

| In your code | Name |
|---|---|
| C functions for Taliesin and storage | the `merlin_` prefix, header `merlin.h`. This is only the name of the C interface; the product is Galahad |
| C functions for Blaise | the `galahad_blaise_` prefix, header `galahad_blaise.h` |
| Python package | `pip install galahad` |
| settings | every environment setting starts with `GALAHAD_` |
| log lines | start with `[galahad]` |

***

## Related

* [Install](Install): get Galahad running
* [API Reference](API-Reference): every function
* [Performance](Performance): what Taliesin saves, and what to measure
* [vLLM Connector](vLLM-Connector): how Galahad attaches to a serving engine
