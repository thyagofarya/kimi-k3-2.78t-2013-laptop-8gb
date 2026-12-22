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

| Metric (~15 min live run) | Upstream `kimi-k3-in-c` (Ivy Bridge fallback) | **With `ivybridge_avx1_sse41_k3_ops.patch`** |
|---|---|---|
| **Weights streamed (`read_bytes`)** | `2.34 GB` *(stuck in Layer 0)* | **`54.73 GB+`** *(streaming ~`63 MB/s` continuously)* |
| **CPU utilization (`i7-3537U`)** | `197%` *(bottlenecked in `libm::fma()`)* | **`62%`** *(CPU headroom free — now storage-bound!)* |
| **Peak Resident RAM (`VmRSS`)** | `2.87 GiB` | **`3.15 GB`** *(on 8 GB DDR3, **`0 KB` swap**!)* |
| **Package Temp (lid closed)** | `65 °C` | **`63–65 °C`** *(was `95 °C` under Windows before dGPU `D3cold`)* |
| **Software `fma@GLIBC` imports** | Present | **0 (`ZERO software fma() calls in bin/k3`)** |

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

---

## 🙏 Credits & License

- Built on top of the remarkable pure-C engine [`FareedKhan-dev/kimi-k3-in-c`](https://github.com/FareedKhan-dev/kimi-k3-in-c) (Apache-2.0).
- Hardware Liberation & Ivy Bridge AVX1 kernel engineering by **Thiago Faria (`@thyagofarya`)**.
- Licensed under **Apache License 2.0**.
