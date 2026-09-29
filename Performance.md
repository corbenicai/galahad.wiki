<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Performance and Limits

**What Galahad costs, what it was measured on, and which numbers you should
not carry to your own hardware.**

| | |
|---|---|
| **Status** | ✅ **Measured**. Every figure names its hardware |
| **Supported platform** | **Linux x86-64.** Windows, macOS and arm64 are not supported |

***

## In plain words

Every number on this page was measured on a specific machine. Where a number
does **not** transfer to your hardware, this page says so.

***

## A slower GPU gains more

**The speedup grows as the GPU gets slower.**

| GPU | Speedup |
|---|---:|
| RTX PRO 4500 | **2.91×** |
| H100 SXM | **1.32×** |

⭐ **The H100 numbers are the floor, not the ceiling.** A fast GPU prefills
quickly, so avoiding a prefill is worth less. On older or cheaper GPUs you gain
more than the headline figures suggest.

⚠ **Storage is a second, separate factor** and is not predicted by the GPU.

***

## Storage

| | |
|---|---:|
| local disk, 580 MB block | **44 ms** |
| network volume, same block | **780 ms**, about 17 times slower |

⚠ **Galahad warns at startup if the store is not on a local disk, and does not
refuse.** Some deployments have no local disk, and 780 ms still beats
recomputing.

⚠ **A RAM disk does not help.** Moving the store from disk to RAM did not raise
throughput. A fast local disk is enough; measure before you spend money on
storage.

***

## Shutdown

| Records | Flush |
|---|---:|
| 10k | 1.4 ms |
| 100k | 18.8 ms |
| 1M | **327.6 ms** |

⚠ **Skipping `merlin_shutdown` does not lose saved memory.** It loses the usage
counters that decide what is loaded first after a restart.

***

## Measuring on your own machine

⚠ **Timing on a busy machine measures the machine.** Pin your benchmarks
(`taskset`), take medians, and check whether your container's CPU quota matches
what the operating system reports.

What to measure:

1. **`merlin_min_useful_prefix()`**: below it, reuse costs more than it saves,
   and the answer depends on your hardware.
2. **Local versus network storage**, with your real prompt sizes.
3. **Your prefill time.** Every speedup ratio has it as the denominator; a fast
   GPU shrinks the win.
4. **Whether your model uses sliding window attention**: see
   [Models with sliding windows](vLLM-Connector#models-with-sliding-windows).

***

## Known limits

| | |
|---|---|
| **Platform** | Linux x86-64 only |
| **GPU telemetry** | real on NVIDIA GPUs only; on other GPUs the telemetry figures are placeholders |

***

## Related

* [vLLM Connector](vLLM-Connector): throughput, storage and sliding windows
* [Prefix Sharing](Prefix-Sharing): where the largest measured savings are
* [Install](Install) · [API Reference](API-Reference)
