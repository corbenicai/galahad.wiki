<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Collision Safety

**Two independent fingerprints must agree before Galahad reuses anything.**

| | |
|---|---|
| **Status** | Works, when you call the `_confirmed` functions |
| **Protects against** | accidental collisions |

***

## In plain words

Galahad finds saved memory by a short fingerprint of the text. In theory, two
different texts can produce the same fingerprint. That is rare, but over
millions of requests a day, rare things happen.

With only one fingerprint, Galahad could then reuse the **wrong** memory. The
model would give a fluent, confident and wrong answer.

So Galahad also checks a second, independent fingerprint. If the two do not
agree, the lookup is a **miss** and the work is done again. That is slower by
one computation, and never wrong.

### Example

Two different customer documents get the same short code. With one code, the
system returns the wrong document and the answer looks normal. With two codes,
the second code does not match, and the system just does the work again.

***

## The basics

**How it works**
1. Galahad gives every text two independent fingerprints.
2. Saved memory is only reused when **both** fingerprints match.
3. If they do not match, it is a miss. The model does the work again, and the answer stays right.

**How to use it**
1. Use the functions that end in `_confirmed`: they check both fingerprints.
2. Treat a miss as normal: compute, then save.
3. Watch the counters described below.

***

## The one thing to get right: use the `_confirmed` pair

Both forms exist. They are not the same.

| Call | Checks the second fingerprint? |
|---|---|
| `merlin_lookup` | **No** |
| **`merlin_lookup_confirmed`** | **Yes** |
| `merlin_register_vram` | **No**, stores no second fingerprint |
| **`merlin_register_vram_confirmed`** | **Yes**, stores it |

**Use the `_confirmed` pair on both sides.** Get both fingerprints from
`merlin_hash_tokens`:

```c
uint64_t key = 0, confirm = 0;
merlin_hash_tokens(tokens, n_tokens, tenant_id, &key, &confirm);

/* store */
merlin_register_vram_confirmed(key, confirm, tenant_id, ctx, seq_id, n_tokens, bytes);

/* look up */
merlin_lookup_result out;
merlin_lookup_confirmed(key, confirm, tenant_id, &out);
```

`merlin_deposit_bytes` also takes the second fingerprint (`confirm_hash`). Pass
it there too.

**Make the whole fleet the same.** If one host stores with the plain form, other
hosts reuse its entries on one fingerprint only.

***

## A mismatch is a miss, not an error

```c
st = merlin_lookup_confirmed(key, confirm, tenant_id, &out);
/* fingerprints disagree -> MERLIN_OK with a MISS */
```

Your host already handles a miss: it computes and stores. No new error path is
needed.

***

## Counters to watch

Read them with `merlin_get_stats`:

```c
merlin_stats s;
memset(&s, 0, sizeof s);
s.struct_size = sizeof s;
merlin_get_stats(&s);
```

| Counter | Meaning |
|---|---|
| `confirm_rejections` | the second fingerprint did not match, so the lookup was a miss |
| `unconfirmed_hits` | hits served on one fingerprint only |
| `integrity_failures` | a saved block did not pass its check when read from disk |

**`unconfirmed_hits` above zero means part of your fleet does not use the
`_confirmed` path.** Alert on this number. It should be zero when every host
uses the `_confirmed` pair on both sides.

***

## A second check when reading from disk

Each saved block is checked when it is read from disk. If the check fails, the
block is refused, the read counts as a miss, and `integrity_failures` goes up.

For the strongest protection of files on disk, use
[Encryption at Rest](Encryption-at-Rest).

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| every confirmed lookup misses | entries were stored with the plain form | store with `merlin_register_vram_confirmed` |
| `unconfirmed_hits` above zero | some hosts use the plain form | use the `_confirmed` pair on every host |
| `confirm_rejections` keeps rising | the two sides compute the second fingerprint differently | use `merlin_hash_tokens` on both sides |
| `integrity_failures` above zero | a saved file was damaged | the request recomputes; check the disk |

***

## Related

* [API Reference](API-Reference)
* [Encryption at Rest](Encryption-at-Rest)
* [Payload Validation](Payload-Validation)
* [Install](Install)
