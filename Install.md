# Install

**Run Galahad, from nothing to a working memory, and prove each step before you
rely on it.**

| | |
|---|---|
| **Status** | ✅ **Works** — tested as a customer would, on fresh machines |
| **Editions** | **Free homelab** (this page's default): `pip install`, no licence, up to 4 consumer GPUs. **Licensed** (datacenter / multi-node): a separate product — see [Licensed edition](#licensed-edition-datacenter--multi-node) |
| **Pick one** | [Bare](#1-bare-your-own-code) (your own C code) · [with vLLM](#2-with-vllm) · [with SGLang](#3-with-sglang) |

***

## What you receive

| | |
|---|---|
| `libgalahad.so` | **all of Galahad, in one file.** Self-contained: it needs only `libcrypto.so.3` (OpenSSL 3), `libzstd.so.1` and the C library, which every current Linux has |
| `merlin.h` | the header for [Taliesin](names.md) and storage (C) |
| `galahad_blaise.h` | the header for [Blaise](names.md), the document memory (C) |
| `galahad-inspector` | look inside a store (read-only) |
| the Python package | for vLLM and SGLang: `galahad_vllm` + `merlin`, with `libgalahad.so` inside it |

The free edition carries **no licence or registration tools** — it needs none. The
C functions use the `merlin_` prefix. See [Names](names.md).

### What your machine needs

| | |
|---|---|
| OS | Linux x86-64, **glibc 2.28 or newer** (Ubuntu 20.04+, Debian 11+, RHEL 8+) |
| OpenSSL | 3.0 or newer (`libcrypto.so.3`) — standard on Ubuntu 22.04+ and RHEL 9+ |
| GPU | up to **four NVIDIA consumer GPUs** (GeForce RTX; a 4× RTX 5090 rig is fine). Also runs without a GPU (store only) |
| Python | 3.10–3.14, only for vLLM or SGLang |

```bash
# does the library load here at all? Nothing printed = yes.
ldd libgalahad.so | grep "not found"
```

> **Which machines run free.** The free edition runs on a homelab: up to four
> **consumer** GPUs (GeForce RTX). Datacenter cards (A100 / H100 / L40S / B200 and
> the like), more than four GPUs, or multi-node / Kubernetes are the
> [licensed edition](#licensed-edition-datacenter--multi-node). On an unsupported
> machine Galahad serves normally but stores nothing, and says so in its log.

***

## Step 0 · The store key (free edition: no licence)

The free edition needs **no licence and no account** — nothing is sent anywhere.
The one thing you choose is the **store key**, because the memory on disk is
encrypted (AES-256-GCM). The key is derived from a **passphrase** and an **org
name** you pick; the same two always produce the same key, on any machine.

```bash
# derive the 32-byte key from your passphrase + org, and save it for backup
export GALAHAD_STORE_PASSPHRASE='a long passphrase you choose'   # >= 12 chars
export GALAHAD_ORG='your-org'                                    # a short label
galahad keygen --out /etc/galahad/store.key --org "$GALAHAD_ORG"
```

To run, give Galahad the key in **either** of two ways:

```bash
# A) the passphrase + org (the engine re-derives the key at every start)
export GALAHAD_STORE_PASSPHRASE='a long passphrase you choose'
export GALAHAD_ORG='your-org'

# B) or the saved key file (no passphrase needed; keep the file secret — it IS the key)
export GALAHAD_STORE_KEY_FILE=/etc/galahad/store.key
```

⚠ **The key is permanent, and Galahad keeps nothing.** Lose the passphrase *and*
the key file and the stored memory cannot be opened by anyone, including us. Back
up both the passphrase and the org name (or the key file), offline.

⚠ **Keep the org the same** for as long as you want to read what you stored. A new
passphrase or a new org means a new, empty store.

⭐ **Your memory is portable.** Because the key comes from the passphrase + org —
not from the machine — you can **move a store between your own servers**: copy the
store directory to the new box, set the same passphrase + org (or the same key
file), and it opens, byte-for-byte. A wrong passphrase opens nothing. *(Proven
end-to-end: deposit on one server, copy the store, reopen on another — identical
data; wrong passphrase refused.)*

***

## 1 · Bare (your own code)

No serving engine. Your program links `libgalahad.so` and calls it. The library
and both public headers (`merlin.h`, `galahad_blaise.h`) ship inside the pip
package, so a `pip install` is all you need — no separate download.

```bash
# find the library and headers the wheel installed
G=$(python -c 'import merlin, os; print(os.path.dirname(merlin.__file__))')
ls "$G/include/merlin.h" "$G/include/galahad_blaise.h" "$G/lib/libgalahad.so"
```

Compile against them with `-I "$G/include"` and `-L "$G/lib"` (see the five-minute
check below). Prefer a system install instead? Copy the same files out once:

```bash
sudo mkdir -p /opt/galahad/lib /opt/galahad/include /var/galahad
sudo cp "$G/lib/libgalahad.so" /opt/galahad/lib/
sudo ln -sf libgalahad.so /opt/galahad/lib/libgalahad.so.1
sudo cp "$G/include/merlin.h" "$G/include/galahad_blaise.h" /opt/galahad/include/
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

    merlin_status st = merlin_init(&cfg);            /* reads the store key from the env */
    printf("merlin_init -> %s\n", merlin_status_string(st));
    merlin_shutdown();
    return st == MERLIN_OK ? 0 : 1;
}
```

```bash
# the store key, from your passphrase + org (Step 0)
export GALAHAD_STORE_PASSPHRASE='a long passphrase you choose'
export GALAHAD_ORG='your-org'

# straight from the pip package (G from the step above)
cc -I "$G/include" check.c -o check \
   -L "$G/lib" -l:libgalahad.so -Wl,-rpath,"$G/lib"
./check
# or, if you copied the files to /opt/galahad:
#   cc -I /opt/galahad/include check.c -o check \
#      -L /opt/galahad/lib -l:libgalahad.so -Wl,-rpath,/opt/galahad/lib
```

Expected: `merlin_init -> ok`.

### The two fields with no default

**`tenancy`** — `MERLIN_TENANCY_SINGLE` for one organisation (the shared, deduped
store you usually want). Left at zero, Galahad refuses to start: a wrong guess
would silently miss. (`MERLIN_TENANCY_MULTI`, per-customer isolation, is a
licensed-edition feature.)

**`model_fingerprint`** — one number for model + tokenizer + quantisation.
Memory is only shared between identical fingerprints: reusing across a mismatch
gives fluent, **wrong** output instead of an error.

**`struct_size`** — always `sizeof cfg`, never a number. It lets a newer library
accept your older struct.

### Is it working? (bare)

⚠ **Bare mode does not save or reuse anything on its own.** Unlike the vLLM and
SGLang paths — where the connector stores and restores for every request — in
bare mode **your code does the two calls**: after a turn, deposit the state; on
the next turn, look it up and reuse it instead of recomputing. If your loop only
calls the model and never calls Galahad, nothing is stored and nothing is reused.
See [API Reference](api-reference.md) for `merlin_deposit_*`, `merlin_hash_tokens`
and `merlin_lookup`.

Three checks, in order — each tells you exactly how far you got:

```bash
# 1. is Galahad live at all? (library loads, store key present, store writable, GPU)
galahad doctor                      # expect every line [ok]

# 2. did a turn actually store anything? after your code runs one deposit,
#    a block appears in your block_dir and it is encrypted:
ls /var/galahad/blocks              # expect one or more *.kvb files
head -c 8 /var/galahad/blocks/*.kvb # expect: MRLNCRY1

# 3. see what is stored, any time:
galahad-inspector --data-dir /var/galahad --listen 127.0.0.1:8080
```

- **`galahad doctor` is green but no block appears** → your loop isn't calling a
  deposit. Add it after the turn.
- **A block appears but a repeat prompt still recomputes** → the lookup didn't
  hit. The two prompts must share the **same `model_fingerprint`** and begin with
  the same tokens; a different fingerprint or changed earlier tokens is a miss by
  design.
- **`merlin_init` is not `ok`** → read the status string it printed; `galahad
  doctor` names the usual causes (store key, store directory, GPU class).

⭐ **Any model, not just one.** The reuse is the same for every model your engine
can run — 30 models tested on vLLM (Qwen, Llama, Mistral, Phi, DeepSeek, GLM,
Gemma and more). Nothing here is model-specific to switch on.

Next: [API Reference](api-reference.md).

***

## 2 · With vLLM

No code. One setting on `vllm serve`.

### Install

```bash
pip install vllm                         # if you do not have it yet
pip install galahad-kv                    # the package; libgalahad.so is inside it
```

Check:

```bash
python -c "from merlin import _ffi; print('galahad ok,', _ffi.lib._name)"
```

### Run

```bash
export GALAHAD_CACHE_DIR=/var/galahad               # the store (fast local disk)
export GALAHAD_STORE_PASSPHRASE='a long passphrase'  # the store key (Step 0)
export GALAHAD_ORG='your-org'                        # or set GALAHAD_STORE_KEY_FILE instead

vllm serve Qwen/Qwen3-8B \
  --kv-transfer-config '{"kv_connector":"GalahadConnector","kv_role":"kv_both"}'
```

That is the whole setup. vLLM finds Galahad by itself (the package registers a
vLLM plugin); there is no module path to set.

### Several GPUs

Nothing extra. Split the model as you normally would (up to 4 on the free
edition):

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
[galahad] homelab wall: FREE (free homelab: N consumer GPU(s), ... TFLOPS)
[galahad] caching ENABLED: 36 layers, uniform geometry
```

Ask the same long question twice. The second time vLLM's log shows the prompt
was served from Galahad, and the answer is the same.

Next: [vLLM Connector](vllm-connector.md) — what it does, and the tested models.

***

## 3 · With SGLang

Galahad sits under SGLang's own cache as a durable disk tier.

### Install

```bash
pip install "sglang[all]"                # if you do not have it yet
pip install galahad-kv
```

### Run

```bash
export GALAHAD_CACHE_DIR=/var/galahad
export GALAHAD_STORE_PASSPHRASE='a long passphrase'   # or GALAHAD_STORE_KEY_FILE
export GALAHAD_ORG='your-org'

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

Next: [SGLang Backend](sglang-backend.md).

***

## Settings you may want

| Setting | Default | What it does |
|---|---|---|
| `GALAHAD_CACHE_DIR` | `/tmp/galahad` | where the store lives. ⚠ `/tmp` is lost on reboot and shared by all users: set this |
| `GALAHAD_STORE_PASSPHRASE` | — | the store key (with `GALAHAD_ORG`). The engine re-derives the key from these at every start |
| `GALAHAD_ORG` | `homelab` | the org label that, with the passphrase, makes the key. Keep it stable |
| `GALAHAD_STORE_KEY_FILE` | — | the saved 32-byte key, as an alternative to the passphrase |
| `GALAHAD_DISK_BUDGET_GB` | derived from the disk | the most Galahad may write |
| `GALAHAD_DISK_FLOOR_GB` | 5 | always leave this much free |
| `GALAHAD_TENANCY` | `single` | the shared, deduped store (what you want). `multi` is a licensed feature |
| `GALAHAD_MIN_TOKENS` | 256 | shorter prompts are not saved (re-reading them is cheaper) |

⚠ **The variables are `GALAHAD_*`.** Older notes using `MERLIN_*` names are out of
date — this version reads only the `GALAHAD_*` names shown here.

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
| **backup** | back up the whole directory, together with your passphrase + org (or key file). Without them, the backup cannot be read |
| **moving it** | move the whole directory to another of your servers and set the same passphrase + org (or key file) there — it opens byte-for-byte |

Nothing else is written, and nothing is sent anywhere.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `cannot open shared object file` | the loader cannot find the library | `-Wl,-rpath`, or install into a path the loader searches |
| `libcrypto.so.3: cannot open` | OpenSSL 1.1 only | install OpenSSL 3 (Ubuntu 22.04+ has it) |
| `GLIBC_2.xx not found` | the OS is older than glibc 2.28 | use Ubuntu 20.04 or newer |
| nothing written to disk, log says `homelab wall` / a GPU is blocked | a datacenter card, >4 GPUs, or multi-node — the licensed edition | see [Licensed edition](#licensed-edition-datacenter--multi-node) |
| store will not open after a move / `ERR_LEDGER` on reopen | a different passphrase or org than the store was written with | set the **same** `GALAHAD_STORE_PASSPHRASE` + `GALAHAD_ORG` (or the same key file) |
| `ERR_NO_KEY_PROVIDER` / `GLH-E17` | the store is encrypted and no key was given | set `GALAHAD_STORE_PASSPHRASE` + `GALAHAD_ORG`, or `GALAHAD_STORE_KEY_FILE` |
| `tenancy mode not configured` | `cfg.tenancy` left at zero | set `SINGLE` |
| `ABI/struct_size mismatch` | header and library disagree | use the header shipped with the library |
| vLLM: `No such file or directory: 'ninja'` | vLLM builds kernels and needs `ninja` on `PATH` | run from the environment vLLM is installed in (`source venv/bin/activate`) |
| vLLM: `hybrid KV plan unavailable` | a model layout Galahad does not support yet | vLLM serves normally, without memory. Tell us the model |
| a model runs but Galahad saves nothing | prompt shorter than `GALAHAD_MIN_TOKENS` | expected: short prompts are cheaper to re-read |

***

## Licensed edition (datacenter / multi-node)

Datacenter GPUs (A100 / H100 / L40S / B200 …), more than four GPUs, multi-node /
Kubernetes, and per-customer multi-tenant isolation are a **separate, licensed
product**. The free homelab edition on this page does not run on that hardware by
design. For a datacenter or multi-node deployment, contact us — the licensed
build ships the licence tooling and the cluster features the free edition does
not carry.

***

## Related

* [vLLM Connector](vllm-connector.md) · [SGLang Backend](sglang-backend.md)
* [API Reference](api-reference.md) — every function
* [Encryption at Rest](encryption-at-rest.md) — the key, and moving a store
* [Names](names.md) — Galahad, Taliesin, Blaise
