<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Install

**Three ways to run Galahad, from nothing to a working memory, and how to prove
each one works before you rely on it.**

| | |
|---|---|
| **Status** | ✅ **Works**. Tested as a customer would, on fresh machines |
| **Verified** | 29 September 2026, 4 × NVIDIA A10G (Ubuntu 24.04), vLLM 0.30; and a fresh Tesla T4 machine (Ubuntu 22.04) for the licence flow |
| **Pick one** | [Bare](#option-1-bare-your-own-code) (your own C code) · [with vLLM](#option-2-with-vllm) · [with SGLang](#option-3-with-sglang) |

***

## What you receive

| | |
|---|---|
| `libgalahad.so` | **all of Galahad, in one file.** Self-contained: it needs only `libcrypto.so.3` (OpenSSL 3), `libzstd.so.1` and the C library, which every current Linux has |
| `merlin.h` | the C header for [Taliesin](Names) and storage |
| `galahad_blaise.h` | the C header for [Blaise](Names), the document memory |
| `galahad-licence`, `galahad-gpu-points`, `galahad-node-id` | the licence tools |
| the Python package `galahad` | for vLLM and SGLang, with `libgalahad.so` inside it |

The C functions use the `merlin_` prefix. See [Names](Names).

### What your machine needs

| | |
|---|---|
| OS | Linux x86-64, **glibc 2.28 or newer** (Ubuntu 20.04+, Debian 11+, RHEL 8+) |
| OpenSSL | 3.0 or newer (`libcrypto.so.3`). Standard on Ubuntu 22.04+ and RHEL 9+ |
| GPU | any NVIDIA GPU the CUDA driver sees. Also runs without one (store only) |
| Python | 3.9+, only for vLLM or SGLang |

```bash
# does the library load here at all? Nothing printed = yes.
ldd libgalahad.so | grep "not found"
```

***

## Step 0: the licence (every install needs one)

Galahad does not write to disk without a licence. **One GPU is free.**

```bash
# 1. how many points is this machine? (points = measured GPU speed)
galahad-gpu-points

# 2a. one GPU: the free licence (non-commercial terms, 12 months, renewable)
galahad-licence free --org <your-org-key> --email you@company.com \
                     --accept-non-commercial

# 2b. two or more GPUs: buy one (opens a checkout, then fetch it)
galahad-licence buy   --org <your-org-key> --gpus 4
galahad-licence fetch --reference <the reference the checkout gave you>

# 3. what a refusal code means, if you get one
galahad-licence explain GLH-L07
```

This writes **two files** to `/etc/galahad/`: `licence.lic` and `org.key`.
**Keep them together**: Galahad reads `org.key` from the same folder as the
licence, and stores nothing without it. Somewhere else: pass `--out PATH` and set
`GALAHAD_LICENCE_FILE=PATH` wherever Galahad runs; move both files.

⚠ **How you know the licence is working:** Galahad writes to disk. Without a
valid licence it serves normally but stores nothing, and says why in its log.
(`galahad-licence status` prints the version; it does not judge the licence.)

⚠ **Keep `--org` the same** for as long as you want to read what you stored.
A new `--org` means a new, empty store.

⭐ **Price:** see [corbenic.ai/pricing](https://corbenic.ai/pricing). A licence
covers up to its points (+2%); a faster machine is refused with
`points-exceeded`.

***

## Option 1: Bare (your own code)

No serving engine. Your program links `libgalahad.so` and calls it.

```bash
sudo mkdir -p /opt/galahad/lib /opt/galahad/include /var/galahad
sudo cp libgalahad.so /opt/galahad/lib/
sudo ln -sf libgalahad.so /opt/galahad/lib/libgalahad.so.1
sudo cp merlin.h galahad_blaise.h /opt/galahad/include/
```

⚠ **Replace both files on every upgrade**, `libgalahad.so` **and**
`libgalahad.so.1`. The loader opens the `.1` name, so a stale copy there keeps
running the previous version.

### The five minute check

```c
#include "merlin.h"
#include <stdio.h>
#include <string.h>

int main(void) {
    merlin_config cfg;
    memset(&cfg, 0, sizeof cfg);
    cfg.struct_size       = sizeof cfg;              /* required */
    cfg.ledger_path       = "/var/galahad/ledger.bin";
    cfg.block_dir         = "/var/galahad/blocks";
    cfg.tenancy           = MERLIN_TENANCY_SINGLE;   /* required, no default */
    cfg.model_fingerprint = 0xA11CE;                 /* required, no default */

    /* the store is encrypted: say where the key comes from, BEFORE init */
    merlin_use_file_key_provider("/var/galahad/store.key", 1);

    merlin_status st = merlin_init(&cfg);
    printf("merlin_init -> %s\n", merlin_status_string(st));
    merlin_shutdown();
    return st == MERLIN_OK ? 0 : 1;
}
```

```bash
head -c 32 /dev/urandom | sudo tee /var/galahad/store.key >/dev/null
sudo chmod 600 /var/galahad/store.key
cc -I /opt/galahad/include check.c -o check \
   -L /opt/galahad/lib -l:libgalahad.so -Wl,-rpath,/opt/galahad/lib
./check
```

Expected: `merlin_init -> ok`.

⚠ **The key file is for trying it out.** It sits beside the data, and the
library prints an `UNSAFE KEY PROVIDER` warning every time. In production your
key manager hands the key over through `merlin_set_key_provider()`. See
[Encryption at Rest](Encryption-at-Rest).

### The two fields with no default

**`tenancy`**: `MERLIN_TENANCY_SINGLE` for one organisation,
`MERLIN_TENANCY_MULTI` when separate customers share the machine. Left at zero,
Galahad refuses to start: a wrong guess would silently miss, or serve one
customer's memory to another.

**`model_fingerprint`**: one number for model + tokenizer + quantisation.
Memory is only shared between identical fingerprints: reusing across a mismatch
gives fluent, **wrong** output instead of an error.

**`struct_size`**: always `sizeof cfg`, never a number. It lets a newer library
accept your older struct.

Next: [API Reference](API-Reference).

***

## Option 2: With vLLM

No code. One setting on `vllm serve`.

### Install

```bash
pip install vllm                         # if you do not have it yet
pip install galahad-<version>.whl        # the package; libgalahad.so is inside it
```

Check:

```bash
python -c "from merlin import _ffi; print('galahad ok,', _ffi.lib._name)"
```

### Run

```bash
export GALAHAD_CACHE_DIR=/var/galahad          # the store (fast local disk)
export GALAHAD_KEY_FILE=/var/galahad/store.key # 32 random bytes, chmod 600
export GALAHAD_LICENCE_FILE=/etc/galahad/licence.lic

vllm serve Qwen/Qwen3-8B \
  --kv-transfer-config '{"kv_connector":"GalahadConnector","kv_role":"kv_both"}'
```

That is the whole setup. vLLM finds Galahad by itself (the package registers a
vLLM plugin); there is no module path to set.

### Several GPUs

Nothing extra. Split the model as you normally would:

```bash
vllm serve Qwen/Qwen3-32B --tensor-parallel-size 4 \
  --kv-transfer-config '{"kv_connector":"GalahadConnector","kv_role":"kv_both"}'
```

A prompt counts as remembered only when it was saved on **every** GPU.

### Recommended: recompute instead of failing

```bash
--kv-transfer-config '{"kv_connector":"GalahadConnector","kv_role":"kv_both",
                       "kv_load_failure_policy":"recompute"}'
```

vLLM's default for a memory that cannot be read (a damaged file on disk) is to
fail that request. With `recompute`, vLLM works it out again and the user never
notices. Galahad then does not offer that block again.

### How you know it works

Look for these lines when vLLM starts:

```text
[galahad] caching ENABLED: 36 layers, uniform geometry
[galahad] multi-GPU: the scheduler reads 4 GPU stores (tp0, tp1, tp2, tp3)   <- several GPUs only
```

Ask the same long question twice. The second time vLLM's log shows the prompt
was served from Galahad, and the answer is the same.

Next: [vLLM Connector](vLLM-Connector): what it does, and the tested models.

***

## Option 3: With SGLang

Galahad sits under SGLang's own cache as a durable disk tier.

### Install

```bash
pip install "sglang[all]"                # if you do not have it yet
pip install galahad-<version>.whl
```

### Run

```bash
export GALAHAD_CACHE_DIR=/var/galahad
export GALAHAD_KEY_FILE=/var/galahad/store.key
export GALAHAD_LICENCE_FILE=/etc/galahad/licence.lic

python -m sglang.launch_server --model-path Qwen/Qwen3-8B \
  --page-size 64 \
  --enable-hierarchical-cache \
  --hicache-io-backend direct --hicache-mem-layout page_first_direct \
  --hicache-storage-prefetch-policy wait_complete \
  --hicache-storage-backend dynamic \
  --hicache-storage-backend-extra-config \
    '{"backend_name":"galahad","module_path":"galahad_vllm.sglang_backend","class_name":"GalahadHiCacheStorage"}'
```

⚠ **Keep `--hicache-storage-prefetch-policy wait_complete`.** With SGLang's
default (`timeout`), SGLang can start computing before the memory has arrived
from disk, and then computes the whole prompt anyway.

### How you know it works

At start:

```text
Creating dynamic storage backend 'galahad' (galahad_vllm.sglang_backend.GalahadHiCacheStorage)
[galahad] disk budget: cap ... GB, floor 5.0 GB free (/var/galahad/blocks)
```

When a prompt is served from Galahad (here after SGLang's own cache was
emptied), SGLang logs the tokens it loaded and computes only the rest:

```text
HiCache prefetch success ... loaded=1792
Prefill batch, #new-seq: 1, #new-token: 32, #cached-token: 1792, ...
```

Next: [SGLang Backend](SGLang-Backend).

***

## Settings you may want

| Setting | Default | What it does |
|---|---|---|
| `GALAHAD_CACHE_DIR` | `/tmp/galahad` | where the store lives. ⚠ `/tmp` is lost on reboot and shared by all users: set this |
| `GALAHAD_KEY_FILE` | none | the store's key, for trying it out. Production: a key manager |
| `GALAHAD_LICENCE_FILE` | `/etc/galahad/licence.lic` | the licence |
| `GALAHAD_DISK_BUDGET_GB` | half of the free disk space at start | the most Galahad may write. `0` turns the limit off |
| `GALAHAD_DISK_FLOOR_GB` | 5 | always leave this much free. `0` turns it off |
| `GALAHAD_TENANCY` | `single` | `multi` when separate customers share the server |
| `GALAHAD_MIN_TOKENS` | 256 | shorter prompts are not saved (re-reading them is cheaper) |
| `GALAHAD_DISABLED` | not set | `1` turns Galahad off. The server keeps serving, without memory |
| `GALAHAD_LIBRARY_PATH` | the copy inside the package | use this `libgalahad.so` instead. If it cannot be loaded, Galahad stops with an error rather than use another copy |

Every setting name starts with `GALAHAD_`.

⚠ **Put the store on a fast local disk.** A network volume turns a 44 ms read
into 780 ms; Galahad prints a warning at startup when it detects one.

***

## What lands on disk

Everything Galahad writes lives in **one directory**: `GALAHAD_CACHE_DIR` with
vLLM or SGLang, or the `ledger_path` and `block_dir` you set in C. It holds an
index and the memory itself, **encrypted** (AES-256-GCM).

| | |
|---|---|
| **disk space** | give that directory the space you want Galahad to use; `GALAHAD_DISK_BUDGET_GB` caps it |
| **backup** | back up the whole directory, together with your key and `org.key`. Without them, the backup cannot be read |
| **moving it** | move the whole directory, and point `GALAHAD_CACHE_DIR` at the new place |

Nothing else is written, and nothing is sent anywhere.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `cannot open shared object file` | the loader cannot find the library | `-Wl,-rpath`, or install into a path the loader searches |
| `libcrypto.so.3: cannot open` | OpenSSL 1.1 only | install OpenSSL 3 (Ubuntu 22.04+ has it) |
| `GLIBC_2.xx not found` | the OS is older than glibc 2.28 | use Ubuntu 20.04 or newer |
| nothing written to disk, log says why | no licence, or `org.key` is not beside it | check `GALAHAD_LICENCE_FILE` and that `org.key` sits in the same folder |
| `points-exceeded` | the machine is faster than the licence | a licence with more points: `galahad-licence buy` |
| `ERR_NO_KEY_PROVIDER` / `GLH-E17` | the store is encrypted and no key was given | set `GALAHAD_KEY_FILE`, or register your key manager |
| `tenancy mode not configured` | `cfg.tenancy` left at zero | set `SINGLE` or `MULTI` |
| `ABI/struct_size mismatch` | header and library disagree | use the header shipped with the library |
| vLLM: `No such file or directory: 'ninja'` | vLLM builds kernels and needs `ninja` on `PATH` | run from the environment vLLM is installed in (`source venv/bin/activate`) |
| vLLM: `hybrid KV plan unavailable` | a model layout Galahad does not support yet | vLLM serves normally, without memory. Tell us the model |
| a model runs but Galahad saves nothing | prompt shorter than `GALAHAD_MIN_TOKENS` | expected: short prompts are cheaper to re-read |

***

## Related

* [vLLM Connector](vLLM-Connector) · [SGLang Backend](SGLang-Backend)
* [API Reference](API-Reference): every function
* [Encryption at Rest](Encryption-at-Rest): the key in production
* [Names](Names): Galahad, Taliesin, Blaise
