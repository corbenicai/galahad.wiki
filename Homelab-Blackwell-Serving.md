# Serving on a consumer Blackwell GPU (RTX 5090) — the gotchas

Galahad's free homelab edition runs great on an RTX 5090, but **the serving
engines around it (vLLM, SGLang) have their own setup requirements on Blackwell
(sm_120)** that are not Galahad's and that every new 5090 user hits. This page
lists each problem we ran into bringing a fresh 5090 pod up with real Gemma 4, so
you can skip the dead ends. None of these are Galahad bugs — Galahad loaded and
served fine once the engine underneath it did.

Verified 2026-11-03 on an RTX 5090 (driver 580 / CUDA 13), Ubuntu 22.04,
Python 3.11, vLLM 0.33, SGLang 0.5.23, galahad-kv 1.35.0.

---

## 1. Stock PyTorch has no Blackwell kernels → install a cu128+/cu130 build

**Symptom:** `CUDA error: no kernel image is available for execution on the device`,
or a warning `RTX 5090 with CUDA capability sm_120 is not compatible with the
current PyTorch installation` listing only up to `sm_90`.

**Cause:** PyTorch ≤ 2.4 (cu124) was built before Blackwell. The 5090 is sm_120.

**Fix:** use a recent vLLM (0.33+) — its dependency pulls a torch built with
`sm_120` (we got torch 2.14+cu130, `get_arch_list()` ending in `sm_100, sm_120`).
Confirm with:
```python
import torch; print(torch.cuda.get_arch_list())   # must include sm_120
x = torch.randn(1024,1024,device="cuda"); (x@x).sum().item()   # must not raise
```

## 2. GGUF is not a general load path in vLLM 0.33 → use safetensors

**Symptom:** you download a `.gguf` of your model and vLLM won't serve it.

**Cause:** vLLM 0.33's GGUF support is narrow (a special NVFP4 path only); it is
**not** a general quantization/load format. `"gguf" in QUANTIZATION_METHODS` is
`False`.

**Fix:** serve the **safetensors** weights, not GGUF. (GGUF is fine for
llama.cpp, which is a different path.)

## 3. Hugging Face "Xet" downloads throttle to ~0 → use the direct CDN

**Symptom:** `snapshot_download` / `hf_transfer` on a safetensors repo crawls or
stalls near 0 B/s and never finishes; `hf_transfer` prints that it is deprecated
in favour of Xet.

**Cause:** the repo is Xet-backed and the unauthenticated Xet client throttles
hard. It is the **client**, not your network.

**Fix:** pull the file over plain HTTPS with the `?download=true` suffix (follows
the 302 to the normal CDN), which ran ~250× faster for us (~11 MB/s vs ~6 KB/s):
```bash
curl -L -C - -o model.safetensors \
  "https://huggingface.co/<repo>/resolve/main/model.safetensors?download=true"
```
A GGUF repo (classic LFS, not Xet) also downloads fast — but see #2 for why GGUF
doesn't help with vLLM.

## 4. A multimodal model needs its processor configs, but NOT bogus ones

**Symptom A:** `OSError: Can't load feature extractor for '...'. make sure ... a
preprocessor_config.json`.
**Symptom B (after you curl the missing files):** `json.decoder.JSONDecodeError:
Expecting value: line 1 column 1 (char 0)` at startup.

**Cause:** Gemma 4 E2B is multimodal, so the loader wants processor configs. But
if you blindly `curl` a filename that does not exist in the repo, HF returns a
small text body (`Entry not found`) or an HTML error page, and you save that as a
`.json` — which then fails to parse.

**Fix:** download only the config files that actually exist, and drop any that
came back as an error:
```bash
for f in config.json generation_config.json tokenizer.json tokenizer_config.json \
         chat_template.jinja processor_config.json; do
  curl -sL -o "$f" "https://huggingface.co/<repo>/resolve/main/$f?download=true"
  head -c 20 "$f" | grep -qiE "entry not found|<html" && rm -f "$f"   # keep only valid
done
```
Validate every `.json` parses before serving (`python -c "import json,glob;
[json.load(open(f)) for f in glob.glob('*.json')]"`).

## 5. A proxy/nginx can own your serve port → bind elsewhere and verify a REAL response

**Symptom:** your readiness check passes instantly (HTTP 200) but requests return
`405 Not Allowed` with an nginx body — and your model never actually served.

**Cause:** managed GPU hosts (RunPod etc.) run an nginx on common ports (we saw
8001). A plain "is the port answering?" check gets a false‑ready from nginx.

**Fix:** serve on a port nginx is not on (e.g. 8100), and make readiness a **real
successful generate**, not an HTTP 200:
```bash
curl -s localhost:8100/generate -d '{"text":"Hello","sampling_params":{"max_new_tokens":2}}' \
  | python -c "import sys,json; assert json.load(sys.stdin).get('text') is not None"
```

## 6. SGLang on Blackwell needs nvcc ≥ 12.9 AND ninja (its kernels JIT-compile)

**Symptom 1:** `RuntimeError('SM 120 requires CUDA >= 12.8')` then
`Assertion error ... NVCC version must be at least 12.9` from `deep_gemm`, and the
scheduler dies (`Received sigquit from a child process`).
**Symptom 2 (after installing CUDA 12.9):** `FileNotFoundError: [Errno 2] No such
file or directory: 'ninja'`.

**Cause:** SGLang's `deep_gemm` compiles CUDA kernels at startup for your GPU. On
Blackwell it needs **nvcc ≥ 12.9**, and it needs **ninja** on `PATH` to build.

**Fix:** install a 12.9 toolkit and ninja, and put both on `PATH`:
```bash
# CUDA 12.9 toolkit (NVIDIA apt repo) — needs a few GB of disk
apt-get install -y cuda-toolkit-12-9
export CUDA_HOME=/usr/local/cuda-12.9 PATH=/usr/local/cuda-12.9/bin:$PATH
pip install ninja
```
⚠ A tiny container disk (the default 25 GB on some pods) is **not enough** for the
model + both engines + a CUDA toolkit. Give the box ~80 GB.

## 8. SGLang's own hash C++ extension wants OpenSSL headers → install libssl-dev (optional)

**Symptom:** at SGLang startup, `fatal error: openssl/sha.h: No such file or
directory` while building `hicache_hash_cpp`, then `ImportError:
hicache_hash_cpp.so: cannot open shared object file`.

**Cause:** SGLang JIT-compiles a small C++ hashing helper for its hierarchical
cache and needs the OpenSSL dev headers.

**Fix (optional):** `apt-get install -y libssl-dev`. SGLang still **served and
deposited to Galahad** without it in our run (it falls back), so it is not fatal —
install it to silence the error and use SGLang's native hash path.

## 7. FlashInfer may be disabled without nvcc → it falls back, that's fine

**Symptom:** `FlashInfer kernels are disabled: ... nvcc ... is missing`.

**Cause:** FlashInfer also wants a CUDA compiler. Without it, vLLM uses a fallback
attention backend.

**Fix:** none required for correctness — vLLM serves fine on the fallback. Install
the CUDA toolkit (see #6) if you want FlashInfer's speed.

---

## What was NOT a problem: Galahad

In every case above, once the serving engine itself started, **Galahad attached
and worked** on the first try:
- vLLM + Galahad: warm deposit then a cold restart (vLLM's own cache gone) served
  the same long prompt from Galahad's disk store in **0.23 s vs 5.10 s** cold
  compute — a 22× speedup, byte-exact, on real Gemma 4.
- SGLang + Galahad: once SGLang's own toolchain was satisfied (CUDA 12.9 +
  ninja), SGLang created the Galahad HiCache backend
  (`Creating dynamic storage backend 'galahad'`), served real generates, and
  **deposited 908 KV blocks to Galahad's disk store** — the Galahad path worked
  first try; every failure before it was SGLang's own kernel/toolchain setup.
- LMCache and Galahad import and coexist in the same environment with no conflict.

The store key, the homelab wall, and the realmerlin engine needed no special
setup — `pip install galahad-kv`, set a passphrase, serve.
