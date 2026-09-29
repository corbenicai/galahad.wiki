<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Performance and Limits

**What to plan for when you size a Galahad install, and what to measure on your
own hardware.**

| | |
|---|---|
| **Supported platform** | **Linux x86-64.** Windows builds but is not supported; macOS and arm64 are untested |

***

## In plain words

Galahad saves the work a model already did, so the GPU does not do it again.
How much that saves depends on your hardware: your GPU, your disk, and your
prompts.

Where a result does **not** transfer to your hardware, this page says so instead
of letting you assume it does.

***

## What it saves, measured

On an NVIDIA A40, 50 agents sharing one document:

| | |
|---|---|
| tokens the model had to read | **23.1× fewer**, 104,900 down to 4,548 |
| the same job on the clock | **39.09 s down to 7.27 s** |
| time to the first word | **706 ms down to 57 ms** |

Fewer tokens and a shorter wall clock are different numbers. The wall clock
gains less, because the GPU was already fast at reading. See
[Prefix Sharing](Prefix-Sharing) for the full table, including the cases where
sharing helps little.

***

## Storage matters

**Put the store on a fast local disk.** A network volume is many times slower
to read a stored block from than a local disk.

**Galahad warns at startup if your store is not on a local disk, and does not
refuse.** Some deployments have no local disk, and a slow load still beats doing
the work again.

**Faster storage is not always faster serving.** Moving every block from disk
to RAM did not raise throughput in our tests. Measure before you spend money on
it.

On Kubernetes, the default storage is network backed. See
[Kubernetes](Kubernetes).

***

## A slower GPU gains more

**The speedup is larger on a slower GPU.** A fast GPU reads a prompt quickly, so
skipping that work is worth less. A slower or cheaper GPU gains more.

Storage is a second, separate factor. It is not predicted by the GPU.

***

## Shutdown

`merlin_shutdown` writes pending records to disk. At a million records this
takes well under a second, so a normal Kubernetes grace period is enough.

**Skipping `merlin_shutdown` does not lose stored blocks.** They are already on
disk. It only makes the next start less warm.

***

## Known limits

| | |
|---|---|
| **Linux x86-64 is the only supported platform** | Windows builds but is not supported; macOS and arm64 are untested |
| **GPU telemetry is real on NVIDIA only** | on AMD, Apple and Intel GPUs the telemetry reports placeholder values |

***

## What to measure on your own hardware

1. **`merlin_min_useful_prefix()`**: below this prompt length, reuse costs more
   than it saves. The answer depends on your hardware.
2. **Local versus network storage**, with your real block sizes.
3. **Your prefill time.** Every speedup is measured against it, so a fast GPU
   shows a smaller gain.
4. **Whether your model uses sliding window attention.** See the GPU memory
   trade-off in [vLLM Connector](vLLM-Connector).

Measure on a quiet machine, run each test several times, and use the median.

***

## Related

* [vLLM Connector](vLLM-Connector): the GPU memory cost, and how to set it up
* [Prefix Sharing](Prefix-Sharing): where the largest measured savings are
* [Install](Install) · [API Reference](API-Reference)
