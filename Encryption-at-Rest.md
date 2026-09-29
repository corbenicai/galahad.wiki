<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Encryption at Rest

**Encrypt everything Galahad writes to disk, with a key that your own key
manager holds.**

| | |
|---|---|
| **Status** | Works. The shipped `libgalahad.so` encrypts everything it writes. |
| **Needs** | a key: your key manager in production, or a key file for testing. OpenSSL 3.0 (`libcrypto.so.3`). |
| **Cipher** | AES-256-GCM, 128-bit tag, never truncated |

***

## In plain words

Galahad saves the model's working memory to disk so it can be reused later.
These files hold what your users typed. On a shared server, or a laptop that
can be lost, that is a risk.

Galahad encrypts every one of these files, and the index that lists them. The
key does not live in Galahad: your key manager gives it to Galahad at start-up,
and Galahad forgets it when it stops.

**The result is exact.** The text that comes back is identical to the text that
went in, byte for byte. Encryption changes what is on the disk, not what your
model reads.

### Example

A hospital runs an assistant over patient notes. Without encryption, the notes
sit in plain files on the server. With it, someone who steals the disk gets
unreadable data, and the key was never on that disk.

***

## The basics

**How it works**
1. Before Galahad saves anything, it encrypts it with AES-256-GCM.
2. The key comes from your key manager when Galahad starts. It is never written to disk.
3. When Galahad reads a block back, it decrypts it. The model gets exactly the same data.

**How to use it**
1. Encryption is always on. There is nothing to switch on.
2. Give Galahad a key before it starts: your key manager in production, or `GALAHAD_KEY_FILE` for a test.
3. Start Galahad. Without a key it refuses to start, on purpose.

***

## Giving Galahad a key

**There is nothing to turn on.** The shipped `libgalahad.so` always encrypts.
You only choose where the key comes from, and you do this **before**
`merlin_init`.

**In production: your key manager**

```c
merlin_key_callbacks cb = {0};
cb.struct_size = sizeof cb;
cb.unwrap      = my_unwrap;     /* your KMS decrypts a stored key   */
cb.wrap        = my_wrap;       /* your KMS encrypts a new key      */
cb.available   = my_available;  /* return 0 after you erase a key   */
cb.user        = my_context;    /* passed back to you unchanged     */
merlin_set_key_provider(&cb);
merlin_init(&cfg);              /* returns MERLIN_ERR_NO_KEY_PROVIDER without a key source */
```

Every callback returns 1 for success and 0 for failure.

**For testing: a key file** (32 random bytes, or 64 hex characters, with
`chmod 600`)

```c
merlin_use_file_key_provider("/var/galahad/store.key", 1);   /* 1 = "I know this is unsafe" */
```

With vLLM or SGLang, set `GALAHAD_KEY_FILE=/var/galahad/store.key` instead.
Galahad prints `UNSAFE KEY PROVIDER ACTIVE` every time, because the key is on
the same machine as the data it protects. Use a key manager in production.

**Call order.** Without a key source, `merlin_init` returns
`MERLIN_ERR_NO_KEY_PROVIDER` (reason `GLH-E17`) and Galahad does not start.
This is on purpose: a server that starts without encryption would be worse than
a server that does not start.

**One rule for your callbacks: on failure, return 0.** Never return 1 with
zeroed or partial key material. A partial key looks like success and is worse
than no key.

Example callbacks for **AWS KMS** and **HashiCorp Vault** are available on
request.

***

## What it protects

| | |
|---|---|
| saved memory blocks | AES-256-GCM |
| the index (ledger) | AES-256-GCM |
| the key | never written to disk by Galahad |
| changed files | a modified file is refused **before** any data reaches you |

This is encryption *at rest*: it protects the files on disk. While a block is in
use, it is in RAM and GPU memory, as with any at-rest encryption.

***

## What it costs

Measured on a 580 MB block load:

| | |
|---|---|
| without encryption | 110.54 ms |
| with encryption | 109.93 ms |

The difference is within measurement noise.

***

## Correctness

**Byte exact through the cipher.** Reused memory is identical to memory
computed fresh, with encryption on.

**Checked against known answers.** The cipher is checked against the NIST
known-answer test vectors, not only against itself.

**A changed or damaged file is refused, not read.** The request then simply
recomputes.

***

## Key rotation and erasure

| | |
|---|---|
| rotation | keys can be rotated without rewriting the stored data |
| erase a tenant's entries | `merlin_forget_tenant(tenant_id, 1, &removed)` removes the tenant's entries and deletes its saved files |
| crypto-erase | destroy the tenant's key in your key manager and let your `available` callback return 0 for it; the tenant's data can no longer be read |

See [Tenant Isolation](Tenant-Isolation) for tenants.

***

## Health

```c
uint64_t failures = 0;
merlin_key_failure_count(&failures);
```

A value above zero means your key provider is failing. **Monitor this value.**
A key provider that starts failing in the middle of the day is easy to miss.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `MERLIN_ERR_NO_KEY_PROVIDER` / `GLH-E17` | no key source | call `merlin_set_key_provider` (or `merlin_use_file_key_provider`, or set `GALAHAD_KEY_FILE`) **before** `merlin_init` |
| init fails on an existing store | the store was written in an older format | start with a new store directory |
| `merlin_key_failure_count` keeps rising | your key manager refuses or times out | check the key provider; Galahad never invents a key |
| Vault works for a month, then fails everywhere | the token expired | renew the token; a provider that caches a token and never renews it will fail this way |

***

## Related

* [Install](Install)
* [API Reference](API-Reference)
* [Tenant Isolation](Tenant-Isolation)
