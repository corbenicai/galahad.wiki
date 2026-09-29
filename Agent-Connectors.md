<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Agent Connectors

**Add auditing and shared memory to an agent you already have, by adding one
line.**

| | |
|---|---|
| **Status** | Works |
| **Package** | `sfab_agents` (Python) |
| **Needs** | the Galahad Python package (it carries `libgalahad.so`), or `GALAHAD_LIBRARY_PATH` pointing at your own copy |

### Install check: run this first

```bash
pip install galahad-<version>.whl       # carries sfab_agents and libgalahad.so
# only if you keep the library elsewhere:
# export GALAHAD_LIBRARY_PATH=/opt/galahad/lib/libgalahad.so
```

```python
import sfab_agents   # raises ImportError if the package is not installed
print("ok")
```

**Important:** if that import fails, nothing else on this page will work.
Install the package properly. Do not rely on your current directory. A module
that imports only from one folder is the most common cause of *"it worked on my
machine."*

***

## In plain words

An agent works in steps. Normally, when a step goes wrong, you get the wrong
answer at the end and no way to find out where it happened.

This watches each step as it runs. When something fails, it tells you **which
layer caused it**: your application, the model, or the memory. It also lets the
agent reuse what it has already read, instead of reading the same documents
again and again.

**You do not rewrite your agent.** You add one line above the function you
already wrote.

### The everyday example

A support team has a 90 page handbook and ten agents using it.

Without this, every agent rereads the whole handbook before every question:
five hundred readings a day of the same book. When one agent gets something
wrong, the other nine learn nothing.

With this, the handbook is read once and shared. Each agent asks its own
questions. When a step fails, you can see which step failed and why.

***

## Quick start

```python
from sfab_agents.decorator import audit_and_graft

@audit_and_graft(provider="vllm")
def my_agent_step(state):
    # your existing code, unchanged
    return call_my_model(state["question"])
```

That is the whole integration. The function behaves exactly as before.

### First, check what your deployment can do

```python
from sfab_agents import capability_summary
print(capability_summary())
```

Output from a working install:

```text
sfab-agents on Python 3.11
  binding: loaded
  merlin:  present -- grafting available
  adapters available: langchain
```

And on a machine where the binding is not reachable:

```text
sfab-agents on Python 3.11
  binding: NOT LOADED -- ModuleNotFoundError: No module named 'sfab_py'
  nothing is recorded; your agent runs unaffected
  merlin:  present -- grafting available
  adapters available: none installed
```

**Read the second line:** *"nothing is recorded; your agent runs unaffected."*
This is the fail open promise. A broken install does nothing. It does not take
your agent down.

***

## The API

### `audit_and_graft(...)`

```python
audit_and_graft(
    provider: str = "unknown",     # "vllm", "openai", ...
    in_process: bool = False,      # True if the model runs in this process
    max_logprobs: int | None = None,  # how many log probabilities your provider returns
    calibrated: bool = False,      # True only for a calibrated setup
    run_id = None,                 # group steps into one run
    logits_from = None,            # a function that reads logits from your step's output
    topk_from = None,              # a function that reads the top k from your step's output
    halt: bool = False,            # stop the loop on a confirmed fault (default: observe only)
    attributer = None,             # optional fault checker, used with halt
    drift_from = None,             # a function that returns a score for this step
)
```

**Every argument is optional.** `@audit_and_graft()` is valid and does the
sensible thing for an unknown provider.

Without `logits_from` or `topk_from`, a step is recorded as structure only, and
the capability report says so.

### What you get back

Your return value does not change. The decorator observes. It does not
transform.

***

## The four capability tiers

**Not every deployment can be audited to the same depth.** The library tells
you which tier you are in.

| Tier | Constant | You have | What can be checked |
|---|---|---|---|
| 1 | `TIER_1_FULL_LOGITS` | full logits, in process | everything: full audit |
| 2 | `TIER_2_LOCAL_TOPK` | local model, top k only | strong |
| 3 | `TIER_3_HOSTED_TOPK` | hosted API returning top k | partial |
| 4 | `TIER_4_METADATA_ONLY` | hosted API, no probabilities | timing, structure, tool calls |

**Why this exists:** most hosted APIs return no probabilities at all. A tool
that assumed otherwise would silently do nothing on most real deployments.
Instead, `capability_summary()` tells you what your setup supports, and the
audit reports `steps_audited / steps_total` so you can see what it actually
did.

### Audit modes

`AUDIT_FULL`, `AUDIT_SURROGATE`, `AUDIT_NONE`

***

## Framework adapters

Seven integrations. Import the one you use:

| Framework | Module | Requires |
|---|---|---|
| LangChain | `sfab_agents.langchain` | `langchain_core` |
| LangGraph | `sfab_agents.langgraph` | `langgraph` |
| LlamaIndex | `sfab_agents.llamaindex` | `llama_index.core` |
| CrewAI | `sfab_agents.crewai` | `crewai` |
| AutoGen | `sfab_agents.autogen` | `autogen_agentchat` |
| Letta / MemGPT | `sfab_agents.letta` | `letta_client` |
| *plain Python, no framework* | `sfab_agents.decorator` | nothing extra |

### LangChain

```python
from sfab_agents.langchain import SfabCallbackHandler

handler = SfabCallbackHandler(provider="vllm")
result = llm.invoke("your prompt", config={"callbacks": [handler]})
```

Use one handler per invocation.

### If a framework is not installed

```text
ImportError: sfab_agents.langchain needs 'langchain_core', which is not installed.
```

**The error names the exact package.** Adapters are never skipped silently. An
adapter that quietly did nothing would be worse than one that refuses.

***

## The guarantees

### 1. Your exceptions are yours

```python
@audit_and_graft()
def broken_step(state):
    raise ValueError("my own bug")
# ValueError propagates untouched.
```

The decorator never swallows your error.

### 2. Fail open, always

If the binding is missing, the library is unreachable, or no engine is
attached, **your agent runs normally and nothing is recorded**. The capability
summary says so, so you do not have to find out by yourself.

### 3. It observes; it does not change your output

The audit never changes what your model returns.

### 4. It refuses rather than guesses

* Entering an audit scope with **no engine** is refused, and the message names
  what to call.
* Capturing **nothing** is an error, not a silent pass.
* Two concurrent traces are **refused**, not mixed together.

***

## What this does not do

| | |
|---|---|
| It does not train or fine tune your model | weights are unchanged |
| It does not make hosted APIs return logits they do not return | tiers 3 and 4 are a real limit |
| It does not pool failure signals across agents | agents share *memory*, so work one agent did is reused by another; a failure one agent hit is not applied to the others automatically |
| It does not run your model | it observes whatever you already run |

**The shared memory benefit is measured:** about **3.7x less repeated work at
4 agents, 8x at 10, 23x at 50**, on a shared prefix. **Speed in seconds depends
on your hardware and load.** The reliable claim is *less repeated work*, not a
fixed number. See [Performance](Performance).

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `binding: NOT LOADED` | the Python extension is not on the path | check `PYTHONPATH`; your agent still runs |
| `merlin:  absent` | `libgalahad.so` not reachable | install the Galahad package, or set `GALAHAD_LIBRARY_PATH=/path/to/libgalahad.so`; auditing still works |
| `adapters available: none installed` | no framework package present | install the one you use, see Framework adapters above |
| `ImportError: ... needs 'X'` | that adapter's framework is missing | `pip install X` |
| `steps_audited` much lower than `steps_total` | your tier cannot audit every step | check `capability_summary()` |

***

## Related

* [Branching and Snapshots](Branching-and-Snapshots): exploring several paths from one memory
* [Replay](Replay): regression tests for agent runs
* [Install](Install)
