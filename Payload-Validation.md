<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Payload Validation

**Refuse a damaged block before it is stored, so a bad block never reaches the
model.**

| | |
|---|---|
| **Status** | Works |
| **Default** | every block is checked when it is written |
| **Error code** | `MERLIN_ERR_CORRUPT_PAYLOAD` |

***

## In plain words

Saved memory is a large block of numbers. If some of these numbers are
damaged, for example by a bad disk, an unfinished write or a memory fault, the
model still uses them and still gives a fluent answer. The answer is simply
wrong.

Galahad checks blocks for impossible values (NaN, infinity) and impossible sizes
before they are stored, and refuses the bad ones.

### Example

A server loses power during a write. The block on disk is half old data and half
new data. On the next request, the size check sees that the block does not
match, treats it as a miss, and recomputes. The user waits a moment instead of
getting a wrong answer.

***

## The basics

**How it works**
1. Before a block is saved, Galahad checks it for impossible values (NaN, infinity) and a wrong size.
2. A damaged block is refused and never saved.
3. When a block is read back, its size is checked again. A mismatch is a miss, and the model recomputes.

**How to use it**
1. The checks are always on. There is nothing to switch on.
2. Tell Galahad your number format (`dtype`, for example bf16), so it can check the values. See below.
3. Watch the counters, or handle `MERLIN_ERR_CORRUPT_PAYLOAD` in your code.

***

## What runs, and when

| Path | Default | What it does |
|---|---|---|
| **write** | **on** | a fast value scan and hard rules, **before** the block is written |
| **load, size check** | **on** | the size must match the declared layout |

**A failed check on load is a miss, not an error.** Your host already handles a
miss by recomputing.

***

## What is checked

| Check | What it finds |
|---|---|
| value scan | NaN and infinity values |
| hard rules | a block that is all zeros |
| size check | a block that is cut short, or the wrong size for its token count |

A value scan finds impossible values. To detect any other change to the stored
bytes, use [Encryption at Rest](Encryption-at-Rest). Blocks are also checked on
every read from disk (see [Collision Safety](Collision-Safety)).

***

## Counters

Read these fields with `merlin_get_stats`:

| Field | Meaning |
|---|---|
| `payload_poison_deposits` | bad blocks refused at write |
| `payload_poison_loads` | bad blocks caught at load |
| `payload_structural_fails` | size or layout mismatches |
| `payload_quarantined` | blocks set aside because a later check failed |
| `payload_scans_total` | how many scans ran |
| `payload_scan_ns_total` | how much time scanning cost, in nanoseconds |

**Watch `payload_poison_deposits`.** A value above zero means your hardware or
the process that produces the data is creating bad data, and Galahad stopped it
before it was stored.

`payload_scans_total` tells you the checks are running. If it stays at 0, no
scans ran, whatever the other counters say. Most often this means `dtype` is not
set (see below).

***

## The error code

`merlin_deposit_bytes` returns **`MERLIN_ERR_CORRUPT_PAYLOAD`** when a block
fails the write check.

**Handle it differently from an I/O error.** An I/O error means: retry. A
corrupt payload means: do not retry, find the source of the bad data.

***

## Telling Galahad your data type

```c
merlin_paged_layout layout = {0};
layout.struct_size = sizeof layout;
/* ... dimensions and strides ... */
layout.dtype       = MERLIN_DTYPE_BF16;   /* or F16, FP8_E4M3, F32 */
merlin_set_paged_layout(&layout);
```

**Without `dtype`, the value scan cannot read the bytes**, and only the size
checks run. Always set `struct_size` too. A call without it is refused with
`MERLIN_ERR_ABI_MISMATCH`.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `MERLIN_ERR_CORRUPT_PAYLOAD` on deposit | the block really is bad | do not retry; find the source |
| `payload_poison_deposits` keeps rising | failing hardware or a bad data source | check the source, not Galahad |
| `payload_scans_total` stays at 0 | `dtype` not set | set `dtype` in `merlin_set_paged_layout` |

***

## Related

* [Encryption at Rest](Encryption-at-Rest)
* [Collision Safety](Collision-Safety)
* [API Reference](API-Reference)
