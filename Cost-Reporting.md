<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Cost Reporting

**What reuse saved, in GPU seconds and in money. The money figure stays empty
until you give Galahad a price.**

| | |
|---|---|
| **Status** | Works. No money figure until you set a price and a utilisation mode. |
| **Function** | `merlin_get_savings` |

***

## In plain words

Reuse saves GPU time. Galahad counts the cache hits and the tokens they avoided.
To turn saved GPU time into money, Galahad needs **your** GPU price and a
statement about how busy your GPUs are.

**Empty, not zero.** When an input is missing, Galahad gives no money figure and
says which input is missing. It never guesses a price.

### Example

Your platform team reports "we saved 40% of prefill work this month". That is a
counted fact. To say "we saved $8,000", Galahad needs your GPU price and your
utilisation setting. Until you set both, the money figure is empty and the
reason says why.

***

## The basics

**How it works**
1. Galahad counts every time saved memory was reused, and the GPU time that saved.
2. With your GPU price, it turns that time into money.
3. If a price or setting is missing, it shows no money figure and says what is missing. It never guesses.

**How to use it**
1. Set your GPU price per hour, where the price comes from, and its date.
2. Say how busy your GPUs are (the utilisation settings below).
3. Read the result with `merlin_get_savings`, or from the metrics when you use vLLM.

***

## Settings

Set these as environment variables.

| Setting | Values | Meaning |
|---|---|---|
| `GALAHAD_FINOPS_GPU_HOUR_USD` | a number, 0 or more | your price for one GPU hour, in US dollars |
| `GALAHAD_FINOPS_PRICE_SOURCE` | text | where the price comes from. **Required** when a price is set. |
| `GALAHAD_FINOPS_PRICE_AS_OF` | a date | when the price was valid. **Required** when a price is set. |
| `GALAHAD_FINOPS_UTILISATION_MODE` | `measured`, `derived` or `declared` | how you know your utilisation. **Required** for a money figure. |
| `GALAHAD_FINOPS_REGIME` | `saturated`, `unsaturated` or `autoscaled` | how busy your GPUs are |
| `GALAHAD_FINOPS_R` | a number from 0 to 1 | the share of saved GPU time that lowers your bill. **Required** when the mode is `measured`. When set, it is used instead of the regime. |

Values are not case sensitive. A value that is not valid is refused, never
rounded or replaced.

**Regime values:**

| Value | Use it when |
|---|---|
| `saturated` | your GPUs are always busy |
| `unsaturated` | your GPUs have spare capacity |
| `autoscaled` | your cluster adds and removes GPUs with the load |

**Example:**

```bash
export GALAHAD_FINOPS_GPU_HOUR_USD=2.40
export GALAHAD_FINOPS_PRICE_SOURCE="AWS p4d on-demand, eu-north-1"
export GALAHAD_FINOPS_PRICE_AS_OF=2026-09-01
export GALAHAD_FINOPS_UTILISATION_MODE=measured
export GALAHAD_FINOPS_R=0.8
```

or, without a measured value:

```bash
export GALAHAD_FINOPS_UTILISATION_MODE=declared
export GALAHAD_FINOPS_REGIME=saturated
```

**The price carries its source and its date**, so a reader can check it later.
A price change takes effect on the next call. No restart is needed.

***

## Reading the result

```c
merlin_savings s;
memset(&s, 0, sizeof s);
s.struct_size = sizeof s;

merlin_status st = merlin_get_savings(avoided_seconds, added_seconds, &s);
```

* `avoided_seconds`: the GPU seconds that the reused prefills would have cost.
  You measure this on your own hardware.
* `added_seconds`: the GPU seconds Galahad itself spent. Pass the real value, not
  0.

When `st` is `MERLIN_OK`:

| Field | Meaning |
|---|---|
| `net_gpu_seconds` | avoided seconds minus Galahad's own seconds |
| `dollars` | the money saved. **Can be negative** when Galahad's own cost is higher than the saving. |
| `confidence` | from 0 to 1. Higher when more inputs are measured. |
| `reason` | empty |

**When there is no figure:**

| Status | `reason` | What to do |
|---|---|---|
| `MERLIN_ERR_NOT_FOUND` | `price_and_utilisation_unset` | set the price settings and the utilisation mode |
| `MERLIN_ERR_NOT_FOUND` | `price_unset` | set the GPU hour price, source and date |
| `MERLIN_ERR_NOT_FOUND` | `utilisation_unset` | set `GALAHAD_FINOPS_UTILISATION_MODE`, and a regime or `GALAHAD_FINOPS_R` |
| `MERLIN_ERR_INVALID_ARG` | `config_error` | a setting is not valid; `merlin_last_error()` names it |
| `MERLIN_ERR_ABI_MISMATCH` | | set `struct_size = sizeof s` |
| `MERLIN_ERR_INVALID_ARG` | | `out` was null |

`MERLIN_ERR_NOT_FOUND` here is the normal state of an unconfigured deployment,
not an error to alert on.

**The result is cleared before any early return.** A caller that ignores the
status reads 0.00 and an empty reason, never an old figure from a previous
call. Always check `st` and `reason`.

***

## Metrics with the vLLM connector

The [vLLM Connector](vLLM-Connector) reads the settings above at start-up and
adds the savings metrics to its metrics endpoint:

| Metric | Meaning |
|---|---|
| `merlin_hit_tokens_total` | tokens served from memory |
| `merlin_prefills_avoided_total` | cache hits that avoided a prefill |
| `merlin_gpu_seconds_added_total` | GPU seconds Galahad itself spent |
| `merlin_savings_model_info` | the price, regime and source behind the figure. Its `unavailable` label names a missing input. |
| `merlin_net_compute_dollars_saved` | money saved. Only present when every input is known. |
| `merlin_savings_confidence` | from 0 to 1. Only present with the money figure. |

An unconfigured deployment shows no money metric. This is on purpose.

***

## One source for hit tokens

`merlin_stats.tokens_served_from_cache` is the single counter for tokens served
from memory. Every report uses the same number.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `price_unset` | no GPU hour price | set the three price settings |
| `utilisation_unset` | no utilisation mode | set `GALAHAD_FINOPS_UTILISATION_MODE` and a regime or `GALAHAD_FINOPS_R` |
| `config_error` | a setting is not valid, or a price has no source or date | read `merlin_last_error()` and fix the setting |
| dollars read 0.00 | you did not check the status | check `st` and `reason`; 0.00 is the safe default, not an answer |
| dollars are 0.00 with `MERLIN_OK` | regime `unsaturated` | expected: saved time on spare GPUs does not lower the bill |
| `MERLIN_ERR_ABI_MISMATCH` | `struct_size` not set | `s.struct_size = sizeof s` |
| savings metrics missing | a `GALAHAD_FINOPS_*` value is not valid | the start-up log names it |

***

## Related

* [API Reference](API-Reference)
* [Kubernetes](Kubernetes)
* [vLLM Connector](vLLM-Connector)
* [Install](Install)
