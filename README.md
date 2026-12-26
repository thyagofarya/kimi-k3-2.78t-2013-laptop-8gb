# 🔥 Running Kimi K3 (2.78 TRILLION Parameters) on a Rescued 2013 Laptop with 8 GB RAM — +500× Ivy Bridge AVX1 Kernel Liberation

> **From e-waste to a headless 2.78T-parameter AI node running at 3.15 GB RAM, 0 KB swap, and 64 °C (lid closed).**  
> *Do lixo eletrônico a um nó headless de IA de 2,78 trilhões de parâmetros rodando em 3,15 GB de RAM, 0 KB de swap e 64 °C com a tampa fechada.*

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Engine](https://img.shields.io/badge/Engine-kimi--k3--in--c_v2.0.0-orange)](https://github.com/FareedKhan-dev/kimi-k3-in-c)
[![Bit-Exact](https://img.shields.io/badge/Oracle_Gate-BIT--IDENTICAL_PASS-brightgreen)](#verification-bit-identical-oracle-gate)

---

## ⚡ The Headline Discovery: Eliminating a ~500× Software `libm::fma()` Bottleneck on Pre-Haswell x86 CPUs

While bringing up [`FareedKhan-dev/kimi-k3-in-c`](https://github.com/FareedKhan-dev/kimi-k3-in-c) on a rescued **2013 Dell Inspiron 14z 5423** (`Intel Core i7-3537U`, Ivy Bridge — **has AVX1 + SSE4.2 + F16C, lacks AVX2 & FMA**), our first live 2.78T inference run pegged both CPU cores at **197%** and stalled for **18 minutes** after reading only **2.34 GB** (Layer 0).

Attaching `gdb` to the live process revealed the exact culprit:

```text
#0  0x00007fee995893d5 in feclearexcept () from /lib/x86_64-linux-gnu/libm.so.6
#1  0x00007fee995d1f1c in ?? () from /lib/x86_64-linux-gnu/libm.so.6
#2  0x0000558f78565954 in k3_matmul_bf16._omp_fn ()
```

### Why it happened
- `src/core/k3_ops.c` only provided SIMD paths for `__AVX2__` (Haswell 2013+) and `__ARM_NEON`.
- On **Ivy Bridge / Sandy Bridge** (`__AVX__` + `__SSE4_1__`, no hardware `FMA`), the scalar fallback called C99 `fma(a, b, acc)` inside the innermost matrix-multiply loops (`k3_matmul`, `k3_matmul_bf16`, `k3_matmul_mxfp4`).
- Without hardware FMA, GCC lowered every single multiply-add to a **`glibc/libm` software-emulated `fma()` call** (`feclearexcept` + 106-bit Dekker splitting ≈ **150–300 CPU cycles per MAC**).

### Why our AVX1 + SSE4.1 patch is **100% Bit-for-Bit Identical**
Every product in all three hot kernels fits **without rounding** inside IEEE-754 `double` (53-bit significand):
- `k3_matmul`: `fp32 (24-bit) × fp32 (24-bit)` = **48 bits ≤ 53 bits** (exact)
- `k3_matmul_bf16`: `bf16 (8-bit) × fp32 (24-bit)` = **32 bits ≤ 53 bits** (exact)
- `k3_matmul_mxfp4`: `E2M1 (3-bit) × fp32 (24-bit)` = **27 bits ≤ 53 bits** (exact)

Therefore, native 256-bit **AVX1 `_mm256_add_pd(v, _mm256_mul_pd(w, x))`** with identical reduction trees produces **the exact same bit pattern** as hardware FMA / `libm::fma()` — with **zero `libm::fma()` calls**!

### Live Before vs. After Telemetry (Kimi K3 `2.78T`, `--preset ultra`, 2013 `i7-3537U`)

| Metric (Full End-to-End Live Run) | Upstream `kimi-k3-in-c` (Ivy Bridge fallback) | **With `ivybridge_avx1_sse41_k3_ops.patch`** |
|---|---|---|
| **Weights streamed (`read_bytes`)** | `2.34 GB` *(stalled in Layer 0 after 18 min)* | **`611.06 GB` total** (`435.25 GB` trunk + `175.81 GB` experts) |
| **CPU utilization (`i7-3537U`)** | `197%` *(bottlenecked in `libm::fma()`)* | **Only `20.0%` of wall clock** (`80.0%` pure disk I/O!) |
| **USB 3.0 UASP NVMe Trunk Throughput** | — | **`462 MB/s`** (`widen` share **`0%`** = `3.08 s` across 372 binds) |
| **Steady Decode Speed** | Timed out / stalled | **`15.9 min/token`** (`955.59 s` final step; `22.2 min/token` avg incl. prefill) |
| **Peak Resident RAM (`PEAK RSS`)** | `2.87 GiB` | **`3.39 GB`** *(on 8 GB DDR3, **`0 KB` swap**, **`0` expert drops**!)* |
| **Package Temp (lid closed)** | `65 °C` | **`62–63 °C`** *(was `95 °C` under Windows before dGPU `D3cold`)* |
| **Software `fma@GLIBC` imports** | Present | **0 (`ZERO software fma() calls in bin/k3`)** |

---

## 🏆 Live First 2.78T Inference Proof (Verified End-to-End)

Job `k3_1797962178_ff3ff8` completed **`93/93` layers** end-to-end on the rescued 2013 Dell 14z with **`0` routed expert drops**:

```text
Prompt : "The capital of Brazil is"
Flags  : --preset ultra --trunk /mnt/k3trunk --gen 4 --incremental
Output : " Brasilia, a"
Time   : 4 tokens in 5323.1 s (1330.78 s/token avg; step 3 = 955.59 s / 15.9 min)
Memory : PEAK RSS 3.39 GB | 93/93 layers | routed expert drops: 0
I/O    : trunk 435.25 GB in 941.68 s (462 MB/s) | experts 175.81 GB (80.0% I/O wall clock)
```

### 🔥 25-Hour Continuous Stress Proof: 9.50 TB Streamed, 64 Tokens, 3.81 GB Peak RSS

Job `k3_1798029126_4d5a4c` ran continuously for **24h 57m (`89,854.3 s`)** with the laptop lid closed (`56–64 °C`), **0 crashes**, **0 routed expert drops**, **64 full passes (`5,952` trunk binds)**, streaming **`9.50 TB`** (`6,963.96 GB` trunk @ `436 MB/s` + `2,537.11 GB` routed experts; `72.9%` I/O wall clock, `27.1%` CPU on 2013 `i7-3537U`) at **`3.81 GB` Peak RSS**, and saved a **`1.1 GB` `--save-state` checkpoint**:

```text
Prompt : Optimize kimi-k3-in-c (C99, 2.78T MoE, 93 layers) on 8 GB RAM (PEAK RSS 3.39 GB):
         Profile: CPU 20% (i7-3537U AVX1), I/O 80% - trunk 462 MB/s on USB3 NVMe (18 GiB free),
         routed experts 59% of time (25.8 GB/tok at 47 MB/s from 2x HDD, 17-slot cache).
         Top 3 C99 optimizations (<=4 GB RAM) to slash expert HDD I/O:
         1.
Output :  **Expert-Cache Prefetching**: Async prefetch top-8 experts (1.6 GB) into 17-slot cache
         during trunk compute (462 MB/s), cutting 59% I/O wait by 50% (30% total speedup).
         2. **Sparse Expert Loading**: Load only active experts (top
```

---

## ⚡ Dual-Model 2013 Laptop: DeepSeek-V4-Flash (284B) Alongside Kimi K3 (2.78T)

Using the rescued Dell 14z's two USB 3.0 ports simultaneously (`Driver=uas`, `5000M`), we attached a second USB 3.0 NVMe (`256 GB`, `ext4 -m 0 -T largefile4` at `/mnt/deepseek-v4`) holding `DeepSeek-V4-Flash-0731-UD-Q8_K_XL` (`161.87 GB`, `MXFP4 MoE`, `284.3B` parameters) alongside `/mnt/k3trunk` (`128 GB` Kimi K3 trunk), compiled `llama.cpp` (`-DGGML_NATIVE=ON` Ivy Bridge), and exposed an OpenAI-compatible endpoint (`llama-server` on `:8081` with `-lm mmap -lzm on --no-repack --no-warmup -fit off`) isolated by [`configs/servidor-ia-switch`](configs/servidor-ia-switch) so the two models never compete for the 8 GB RAM.

| Model & Host | Disk Bus & Throughput | Model Load | Steady Decode Speed | Memory (8 GB Host) | CPU Temp |
|---|---|---|---|---|---|
| **Kimi K3 (`2.78T`)** on Dell 14z (`i7-3537U`, AVX1) | USB 3.0 UASP (`436–462 MB/s`) + 2× SATA HDD | — | **`15.9–23.4 min/token`** | `3.39–3.81 GB` RSS | `56–64 °C` |
| **DeepSeek-V4-Flash (`284B`)** on Dell 14z (`i7-3537U`, AVX1, `-np 1 -t 2`) | Dual USB 3.0 UASP (`454 MB/s` direct read) | **`11m52s`** | **`5.56 min/token`** (`333.59 s/tok`, **+22.3%** vs `-np 4 -t 4` `7.16 min/tok`) | **`2.62 GiB` RSS** (`6.6 GiB` avail) | **`59.5–60.0 °C`** |
| **DeepSeek-V4-Flash (`284B`)** on Inspiron 5481 (`i3-8145U`, AVX2) | USB 3.20 UASP (`431.9 MB/s` across `3.74 TB`) | — | **`~3.8 min/token`** (`~228 s/tok`) | `4.73 GiB` RSS (`0` swaps) | — |

> **Key Memory & Speculative Flags:** Running a 161.87 GB GGUF on 8 GB RAM with `llama.cpp` requires `-lm mmap -lzm on --no-repack --no-warmup -fit off` (without `--no-repack`, `llama.cpp` tries to allocate ~140 GB in RAM and aborts). Tuning to physical cores (`-np 1 -t 2`) delivered a **+22.3% speedup** and **-3 °C** lower temp, and [`configs/deepseek-v4-server.service`](configs/deepseek-v4-server.service) enables zero-RAM lossless `--spec-type ngram-simple` speculative drafting for repetitive coding edits.

> **Endpoint Example:** `http://<SERVER_IP>:8081/v1` (`model: deepseek-v4-flash`, toggle safely with `configs/servidor-ia-switch {deepseek|kimi|off}`).

---

## 🛠️ Rescued Hardware Stack ("Hardware Liberation")

A condemned 2013 ultrabook (broken keyboard, missing battery, overheating discrete GPU) converted into a silent, headless Debian 13 (Trixie) Kimi K3 `2.78T` server:

- **Host:** Dell Inspiron 14z 5423 (`Intel Core i7-3537U`, 2C/4T @ 2.0 GHz, **8 GB DDR3-1600**)
- **OS Disk:** Internal **32 GB mSATA SSD** (`Debian 13 Trixie` headless, `zram0` `3.8 GiB` `zstd`)
- **dGPU Thermal Fix:** Failing `AMD Radeon HD 7570M` electrically powered off to **`D3cold` / `suspended`** via `firmware-amd-graphics` + `options radeon runpm=1` (`ATPX` / `vga_switcheroo`) — **dropped idle CPU temp by `-12 °C` and fan by `-1,000 RPM`**. *(Blacklisting `radeon` left the dGPU stuck powered ON and burning heat!)*
- **Expert Storage (`96/96` shards, ~1.55 TB):** 2× 1 TB SATA HDDs merged seamlessly via `mergerfs` (`/mnt/pool-2tb`)
- **Trunk Storage (`108.81 GB` packed `trunk.bin`, 93 layers):** 128 GB SK hynix NVMe in a USB 3.0 **UASP (`5 Gbps`)** enclosure formatted `ext4 -m 0 -T largefile4` (`/mnt/k3trunk`, `18 GiB` free headroom)
- **Headless Operations:** `HandleLidSwitch=ignore`, Wake-on-LAN (`power/wakeup=enabled` via `udev` for `Qualcomm Atheros AR8162`), async HTTP job queue (`systemd`), and Tailscale overlay networking.

---

## ✅ Verification: Bit-Identical Oracle Gate

```bash
git apply patches/ivybridge_avx1_sse41_k3_ops.patch
make clean && make -j4
nm -u bin/k3 | grep -i fma   # -> empty (ZERO software fma() calls)
make test
```

Verified output on `Intel Core i7-3537U`:
```text
TRUNK TESTS PASSED
GATE 1  teacher forcing : 32/32 positions match tf_pred
        generated span  : 20/20  <- must be exact
GATE 1b state reuse      : PASS  <- all logits bit-identical
GATE 2  greedy decode   : 20/20 generated tokens match full_ids
GATE 3  incremental    : 20/20 generated tokens match full_ids  <- KV cache + carried KDA state
GATE 3b prefix reuse   : PASS  <- turn 2 bit-identical to full prefill

VERDICT: ENGINE MATCHES THE REFERENCE EXACTLY
ALL WEIGHTLESS TESTS PASSED
```

---

## 🌙 Running Overnight / Multi-Day Deep Coding Jobs (Token-Saving Architecture)

Streaming `~120 GB` per token across SATA HDDs means a 2013 laptop is **not** a real-time chat box — it is an **Asynchronous Deep Reasoning Oracle**. To maximize value per token when running overnight or across multiple days:

1. **Architect / Coder Split (`Aider --architect` pattern):** Let fast/cheap models handle boilerplate, test execution, and git edits; send only compact, high-leverage architecture/debugging questions to Kimi K3 `2.78T` for surgical `32–96` token verdicts.
2. **CLI Context Compression (`rtk-ai/rtk`):** Strip 60–90% of verbose build/test/git noise before constructing prompts.
3. **Built-in `kimi-k3-in-c` Accelerators:**
   - `--incremental --spec 4` → n-gram speculative verification (**zero extra RAM**, bit-identical output, **2×–4× faster on repetitive code**).
   - `--no-think` or `--thinking-effort low` → avoids spending hundreds of hidden reasoning tokens by default (`max`).
   - `--save-state` / `--load-state` → chunked checkpointing so multi-day runs survive power blips without losing progress.

---

## 📁 Repository Contents

- [`patches/ivybridge_avx1_sse41_k3_ops.patch`](patches/ivybridge_avx1_sse41_k3_ops.patch) — Bit-exact AVX1 + SSE4.1 SIMD patch for `FareedKhan-dev/kimi-k3-in-c` (`src/core/k3_ops.c`)
- [`configs/radeon-runpm.conf`](configs/radeon-runpm.conf) — Powers down legacy hybrid AMD dGPUs into `D3cold`
- [`configs/99-server-ignore-lid.conf`](configs/99-server-ignore-lid.conf) — Headless lid-closed server operation (`systemd-logind`)
- [`configs/81-alx-wol-wakeup.rules`](configs/81-alx-wol-wakeup.rules) — Persistent PCI `power/wakeup` rule for Wake-on-LAN on Qualcomm Atheros `alx` NICs
- [`configs/deepseek-v4-server.service`](configs/deepseek-v4-server.service) — Tuned `llama-server` systemd unit for 161.87 GB `DeepSeek-V4-Flash` on 8 GB RAM (`-np 1 -t 2`)
- [`configs/servidor-ia-switch`](configs/servidor-ia-switch) — Mutually-exclusive systemd mode switcher between `deepseek-v4-server` (`:8081`) and `orni-k3-queue` (`:8080`)

---

## 🙏 Credits & License

- Built on top of the remarkable pure-C engine [`FareedKhan-dev/kimi-k3-in-c`](https://github.com/FareedKhan-dev/kimi-k3-in-c) (Apache-2.0).
- Hardware Liberation & Ivy Bridge AVX1 kernel engineering by **Thiago Faria (`@thyagofarya`)**.
- Licensed under **Apache License 2.0**.
