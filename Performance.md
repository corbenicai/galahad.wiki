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

## Very long texts

**Nothing to switch on.** A long text is read in parts. Galahad saves the
reading of each part and gives back the part a question needs. The GPU memory
stays the same size; only the disk use grows with the text.

Measured on one NVIDIA A40 with Gemma 4 12B on llama.cpp, September 2026.
A fact was placed at different depths in the text, then asked for:

| Text length | Facts found | GPU memory (peak) |
|---|---|---|
| 1 million tokens | 5 of 5 | 33.8 GB |
| 5 million tokens | 4 of 5 * | 33.8 GB |
| 15 million tokens | 5 of 5 | 34.1 GB |
| 30 million tokens | 5 of 5 | 34.1 GB |
| 50 million tokens | 5 of 5 | 34.1 GB |

\* The one miss at 5 million was a scoring error in the test: the right number
was in the answer, shifted.

**Depth barely changes the time.** The deepest fact at 1 million tokens came
back in 7.7 s; the deepest at 50 million in 9.6 s. That is 52 times deeper for
1.25 times the time.

**What this does and does not show:** the parts that held the facts were kept;
the rest of the text was read and then dropped, so 50 million tokens were not
all stored at once. Plan your disk for the part of your text you want to keep.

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
