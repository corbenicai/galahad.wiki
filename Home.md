<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Galahad

**The memory layer for AI, by Corbenic AI. It makes running a model cheaper,
faster and smarter.**

***

## What Galahad is

An AI model has no memory of its own. Every time it reads something, it works
through it from the beginning. The moment it answers, all of that work is thrown
away. Tomorrow the same document arrives and the model starts again from
nothing.

**Galahad gives the model a memory that lasts.** What the model works out is
kept, and given back to it later, exactly as it was. Not a summary of it. Not
something similar. The same thing, byte for byte.

That memory has two halves, because a model needs to remember two different
kinds of thing:

| | |
|---|---|
| **Taliesin** | remembers **thinking**: the work the model already did on text it has read |
| **Blaise** | remembers **documents**: the exact text of what you gave it |

**It works with the model you already have.** You do not change the model, you
do not train anything, and you do not send your data anywhere.

See [Names](Names) for what each name means.

***

## What it gives you

A memory that lasts makes a model **cheaper to run, faster to answer, and better
at answering**.

### Cheaper and faster, and they are the same thing

The expensive part of running a model is making it read. Reading a long document
costs GPU time every single time, unless the reading is remembered.

Measured on an NVIDIA A40, 50 agents sharing one document:

| | Measured |
|---|---|
| tokens the model had to read | **23.1× fewer**, 104,900 down to 4,548 |
| the same job on the clock | **39.09 s down to 7.27 s** |
| time to the first word | **706 ms down to 57 ms** |
| what you are billed for | **counted per tenant**, not estimated. See [Cost Reporting](Cost-Reporting) |

**The GPU work does not get faster. It does not happen.**

At 50 agents the work falls from 104,900 tokens to 4,548. That work was not
sped up. **It was never started.** That is why cheaper and faster are one effect
rather than two:

| | |
|---|---|
| **You buy fewer GPU seconds** | reading is the expensive part, and this is reading that never happens |
| **The GPU has room again** | the cycles that were re-reading yesterday's document are free |
| **So it generates more, faster** | a GPU with room serves more requests and produces tokens sooner |

A slower GPU gains more than a fast one, because a fast GPU re-reads quickly.
See [Performance](Performance) and [Prefix Sharing](Prefix-Sharing).

### Smarter

**A model with memory gives better answers.** Three things change:

| | |
|---|---|
| **It remembers across restarts** | what it read yesterday comes back exactly, not worked out again |
| **It is consistent** | the saved memory is byte-identical, so the model continues from exactly the same state every time |
| **It can read the source again** | Blaise gives back the exact text of your documents, not a summary |

***

## What you actually get

| | |
|---|---|
| **One file** | `libgalahad.so`, self-contained, with **104 functions** you can call from C (91 for Taliesin and storage, 13 for Blaise). See [API Reference](API-Reference) |
| **It runs on its own** | no serving engine needed. The library works with whatever you already run |
| **Or with one setting** | using [vLLM](vLLM-Connector) or [SGLang](SGLang-Backend)? Add one line of config and it works, with no code at all |
| **A Python package** | `pip install galahad` (version 1.31.0) brings the library and the vLLM and SGLang plug-ins |
| **Your data stays yours** | it runs on your machine; nothing is sent anywhere |
| **30 tested models** | tested with vLLM in September 2026: Qwen3 / 3.5 / 3.6 / 3.8, Gemma 4, Mistral, GLM, Llama, DeepSeek-R1, Phi-4, GPT-oss, Nemotron, Olmo. See [vLLM Connector](vLLM-Connector) |
| **One GPU or many** | split a model over 2, 4 or more GPUs as you normally would; nothing else changes |
| **One GPU is free** | from two GPUs on, you pay by measured GPU speed. See [Install](Install) |

### The names you will see

| | |
|---|---|
| **Galahad** | the product: what you install and run |
| **Taliesin** | the memory for **thinking** (the KV cache) |
| **Blaise** | the memory for **documents** |

In C code, the functions keep the `merlin_` prefix (header `merlin.h`), and
Blaise's functions use `galahad_blaise_`. Every setting starts with `GALAHAD_`.
[Names](Names) has the detail.

***

## Where to start

| You are | Start here |
|---|---|
| **new to this**, or curious about AI | [Names](Names), then [Install](Install) |
| **running your own code**, no serving engine | [Install](Install), then [API Reference](API-Reference). This is the bare library, and it needs nothing else |
| **running vLLM** | [Install](Install), then [vLLM Connector](vLLM-Connector) |
| **running SGLang** | [Install](Install), then [SGLang Backend](SGLang-Backend) |
| **running Kubernetes** | [Install](Install), then [Kubernetes](Kubernetes) |

Every page starts simple and gets technical after. You do not need to read C to
understand what a page is about.

***

## Pages

### Start here

| Page | Status | For |
|---|---|---|
| [Names](Names) | The vocabulary | **Galahad, Taliesin, Blaise**: what each one is. Read it first if a name here is unfamiliar |
| [Install](Install) | ✅ Works | The licence, then three ways to run it: **bare, with vLLM, with SGLang** |
| [API Reference](API-Reference) | ✅ Works | All 104 functions, grouped by what you are trying to do |

### Connecting it to your engine

| Page | Status | For |
|---|---|---|
| [vLLM Connector](vLLM-Connector) | ✅ Works | Prompt memory on disk for vLLM, on one GPU or many. **30 tested models** |
| [SGLang Backend](SGLang-Backend) | ✅ Works | A lasting disk tier for SGLang. On its own, or in front of a backend you already run |
| [Running on Kubernetes](Kubernetes) | ✅ Works | Probes, metrics, and the storage setting that matters most |

### Capabilities

| Page | Status | For |
|---|---|---|
| [Agent Connectors](Agent-Connectors) | ✅ Works | Adding audit and memory to an existing agent: LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, Letta |
| [Branching and Snapshots](Branching-and-Snapshots) | ✅ Works | Exploring many possibilities from one memory without copying it, and returning to an exact moment, bit for bit |
| [Prefix Sharing](Prefix-Sharing) | ✅ Works | Many agents sharing one preamble: 23.1× fewer tokens to read at 50 agents (A40) |
| [Replay](Replay) | ✅ Works | Regression testing an agent that never gives the same answer twice |
| [Memory Inspector](Inspector) | ✅ Works | A read-only window into what was remembered, and when |

### Running it safely

| Page | Status | For |
|---|---|---|
| [Encryption at Rest](Encryption-at-Rest) | ✅ Works | AES-256-GCM over everything on disk, with your own key manager holding the key |
| [Tenant Isolation](Tenant-Isolation) | ✅ Works, capacity limits are configured | Keeping customers apart, and seeing who crowds whom |
| [Collision Safety](Collision-Safety) | ✅ Works | Two independent checks before anything is reused, and the function that gives you both |
| [Payload Validation](Payload-Validation) | ⚠ Write check on, load scan off by default | Refusing a corrupted block before the model ever sees it |

### Understanding the numbers

| Page | Status | For |
|---|---|---|
| [Performance and Limits](Performance) | ✅ Measured | What it costs, what to measure on your own hardware, and the known limits |
| [Cost Reporting](Cost-Reporting) | ⚙ Off until you set a price | What reuse saved in seconds and money, and why the money line stays blank until you supply a price |

***

## What goes in this wiki

**Yes:** what a function does, its signature, what it returns, what it
guarantees, what it refuses, the limits, worked examples, and the error messages
you will actually see.

**No:** how it works inside. That is not part of the delivery and is not
documented here.

Every number in this wiki is measured on real hardware.

***

## Status legend used on every page

| | |
|---|---|
| ✅ **Works** | verified on real hardware |
| ⚙ **Works once configured** | the feature is there, and inert until you set it |
| ⚠ **Works, with a stated limit** | read the limit before relying on it |

***

## Reading this wiki

* **Dates** are written out in full, for example 17 September 2026.
* **Arrows** (→) in call examples and log lines stand for the two character
  ASCII arrow a program prints.
