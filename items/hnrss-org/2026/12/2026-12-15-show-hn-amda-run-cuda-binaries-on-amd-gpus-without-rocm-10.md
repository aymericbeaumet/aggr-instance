---
title: 'Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)'
link: https://github.com/cleett/amda
source: hnrss-org
published: 2026-12-15T15:21:50Z
updated: 2026-12-15T15:21:50Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- cleett
content: extracted
html: 2026-12-15-show-hn-amda-run-cuda-binaries-on-amd-gpus-without-rocm-10.html
remote_preview:
  url: https://opengraph.githubassets.com/9398dc07e31b3b4501070f3e2b0484e31fd0d5a2493be7b77eb868f29028fa73/cleett/amda
  alt: CUDA-compatible AMD GPU computing stack in pure Rust. Zero-ROCm, zero external dependencies - cleett/amda
---

**Run unmodified CUDA binaries on AMD GPUs — with zero ROCm, zero `nvcc`, and zero external crates.**

AMDA is a **`10.04 MiB`, `std`-only Rust** GPU runtime that talks directly to Linux `/dev/kfd` (`2 MiB` PDE-isolated 64-byte HSA AQL queues) and xGMI/PCIe P2P—replacing the 10–25 GB `HIP → CLR → ROCr` stack with drop-in CUDA 12/13.5, cuBLAS, cuBLASLt, NCCL (`libnccl.so.2`), and NVML shims across **CDNA** (`gfx908`/`90a`/`942` MI300X & MI325X/`950`) and **RDNA2/3/3.5/4** (`gfx1030`, `gfx1100`–`1103`, `gfx1150`/`1151` **128 GB Strix Halo**, `gfx1200`/`1201`) with **no GPU allowlists**.

- **Beats Stock ROCm on `llama.cpp` (same GPU, unmodified CUDA binary):** Up to **`1,007.3 tok/s`** (**1.28×**) on `Qwen2.5-0.5B` decode (`20,214 tok/s` `pp128`, **1.25×**) and **1.12×–1.28×** on `Qwen2.5-7B` `pp512` & decode (`100%` greedy parity, `0` `dmesg` faults across `5/5` stress runs).
- **Matrix-core parity with `hipBLASLt`:** **`834.1 TFLOP/s`** `4096³` BF16 (**1.01×** ROCm) & **`1,488.5 TFLOP/s`** FP8 (**0.99×**) on MI325X, **`248.2 TFLOP/s`** `1024³` (**1.02×**) & **`798.6 TFLOP/s`** `4096×14336×4096` on MI300X, and **`264.9 TFLOP/s`** GQA FlashAttention-2 + PagedAttention (`0` accuracy failures).
- **Zero-ROCm / Zero-LLVM Core + Zero-`nvcc` `.cu` Frontend:** **`10.04 MiB`** Core Runtime (`amda-core-linux-x86_64.tar.gz`, embedding `42` multi-SKU LZ4 AOT HSACOs = `4,286.7 KiB` across `gfx942,gfx1100,gfx1103,gfx1151,gfx1200,gfx1201` including M9 xGMI4 kernels), pure-Rust Tier 0 native ISA JIT (`~54–220 µs` cold, `100×–468×` faster than LLVM), INT8-MFMA `MMQ`, whole-layer CUDA Graph fusion, `MockBackend`, and `amda cc` / [`scripts/amda-nvcc`](https://github.com/cleett/amda/blob/main/scripts/amda-nvcc) (Clang 18–22 `.cu` → PTX-free AMDGPU ELF64 or hybrid fatbins).

### Same-GPU Snapshot: AMDA vs. Stock ROCm (`HIP 7.17` / `hipBLASLt`)

| Workload / Benchmark                         | GPU (`gfx942`)  | AMDA (`0` ROCm, `0` LLVM)      | Stock ROCm               | AMDA / ROCm           | Report                                                                                          |
| -------------------------------------------- | --------------- | ------------------------------ | ------------------------ | --------------------- | ----------------------------------------------------------------------------------------------- |
| **`Qwen2.5-0.5B Q4_0` (`tg128` / `pp128`)**  | DevCloud MI300X | **`1,007.3` / `20,214 tok/s`** | `788.3` / `16,111 tok/s` | **`1.28×` / `1.25×`** | [`m88`](https://github.com/cleett/amda/blob/main/docs/hardware_reports/gfx942-20261215-m88.md) |
| **`Qwen2.5-7B Q4_0` (`pp512` / `tg64`)**     | DevCloud MI300X | **`14,970` / `337.3 tok/s`**   | `12,586` / `302.3 tok/s` | **`1.19×` / `1.12×`** | [`m88`](https://github.com/cleett/amda/blob/main/docs/hardware_reports/gfx942-20261215-m88.md) |
| **`4096³` BF16 / FP8 `E4M3×E5M2` GEMM**      | MI325X          | **`834.1` / `1,488.5 TF/s`**   | `828.8` / `1,499.1 TF/s` | **`1.01×` / `0.99×`** | [`m87`](https://github.com/cleett/amda/blob/main/docs/hardware_reports/gfx942-20261215-m87.md) |
| **`1024³` FP16 / `4096³` FP16 & BF16**       | DevCloud MI300X | **`248.2`** / **`747.5` TF/s** | `243.6` / `762.4 TF/s`   | **`1.02×` / `0.98×`** | [`m88`](https://github.com/cleett/amda/blob/main/docs/hardware_reports/gfx942-20261215-m88.md) |
| **GQA FlashAttention-2 (`28Q/4KV, S=2048`)** | MI325X / MI300X | **`264.9` / `254.5 TF/s`**     | —                        | `0` acc failures      | [`BENCHMARKS.md`](https://github.com/cleett/amda/blob/main/docs/BENCHMARKS.md)                 |

## Documentation

- [docs/ROADMAP.md](https://github.com/cleett/amda/blob/main/docs/ROADMAP.md) — Focused TCO, zero-ROCm execution, & full-spectrum ROCm 10.2 / CUDA 13.5 performance supremacy roadmap (Milestones M0–M9, non-goals, and quantitative exit gates).
- [docs/ARCHITECTURE.md](https://github.com/cleett/amda/blob/main/docs/ARCHITECTURE.md) — 5-layer stack architecture, Tiered JIT, Cross-Kernel Fusion, and crate graph.
- [docs/BENCHMARKS.md](https://github.com/cleett/amda/blob/main/docs/BENCHMARKS.md) — Reproducible Tier 0 vs Tier 1 JIT, AQL Graph, Fusion, cuBLAS, and GGML Q4\_0 benchmark methodology and numbers.
- [docs/COMPARISON.md](https://github.com/cleett/amda/blob/main/docs/COMPARISON.md) — Competitive analysis vs. ROCm/HIP, ZLUDA, SCALE, and BarraCUDA/Booth.
- [docs/OPEN\_CORE.md](https://github.com/cleett/amda/blob/main/docs/OPEN_CORE.md) — Apache-2.0 Open-Core vs. Commercial Enterprise product boundary, clean-room EULA posture, and OEM packaging architecture.
- [docs/HARDWARE\_TESTING.md](https://github.com/cleett/amda/blob/main/docs/HARDWARE_TESTING.md) — AMD GPU buying/rental guide and local LLM capability matrix.

## Workspace Layout

- [`crates/amda-elf`](https://github.com/cleett/amda/blob/main/crates/amda-elf) — AMDGPU HSACO ELF64 parser/builder, 64-byte `AmdhsaKernelDescriptor` (`.rodata`), and MessagePack `PT_NOTE` (`amdhsa.kernels`) codec.
- [`crates/amda-compiler`](https://github.com/cleett/amda/blob/main/crates/amda-compiler) — Fatbin unpacker (uncompressed & pure-Rust LZ4, RFC 1951/1950/1952 DEFLATE/Zlib/Gzip, and RFC 8878 Zstd), PTX lexer/parser (`sm_61`–`sm_90`, PTX `8.5`–`9.x`, `bf16`, `f16x2`, `.v2`/`.v4`, `.func` inlining, `.local`/`.const`/`.shared`, aggregate `byref` params, warp `shfl.sync`/`vote.sync`, subgroup-repacked `mma.sync`, `dp4a`, `prmt`, 32/64-bit `bfe`/`bfi`, `atom`), native INT8-MFMA / WMMA `MMQ` ([mmq.rs](https://github.com/cleett/amda/blob/main/crates/amda-compiler/src/mmq.rs)), 6-shape 8-wave `.s` CDNA3 GEMM/FP8/Split-K microkernels ([cdna3\_asm\_gemm.rs](https://github.com/cleett/amda/blob/main/crates/amda-compiler/src/cdna3_asm_gemm.rs)), `tile256` / Stream-K ([tile\_m8.rs](https://github.com/cleett/amda/blob/main/crates/amda-compiler/src/tile_m8.rs)), structural GGML IR fingerprinter ([ggml\_fingerprint.rs](https://github.com/cleett/amda/blob/main/crates/amda-compiler/src/ggml_fingerprint.rs)), direct xGMI4 One-Shot/Two-Shot/TP-fused collectives with 8-rank parallel burst loads & tree reduction ([nccl\_xgmi.rs](https://github.com/cleett/amda/blob/main/crates/amda-compiler/src/nccl_xgmi.rs)), AMDA IR lowering & cross-kernel IR fusion pass (`fusion.rs`), Tier 0 native AMDGPU ISA backend + binary verifier, Tier 1 LLVM IR emitter, and fast-hydrating SHA-256 HSACO artifact cache.
- [`crates/amda-hal`](https://github.com/cleett/amda/blob/main/crates/amda-hal) — `DeviceBackend` trait (with hardware/backend `signal_timestamps_ns` and non-blocking `submit_dma_copy`), 64-byte HSA AQL packet codecs & lock-free ring buffer, hardware `KFD_IOC_QUEUE_TYPE_SDMA` packet encoder & staging DMA rings, full Linux `/dev/kfd` + DRM render node backend (`2 MiB` PDE-isolated queue `ptrs_alloc`, shared per-device hardware scratch backing `AMDKFD_IOC_SET_SCRATCH_BACKING_VA`, coherent multi-GPU peer VRAM mapping, and interrupt-driven `AMDKFD_IOC_WAIT_EVENTS`), and the Virtual AMD GPU (`MockBackend`) supporting Wave32 & Wave64 targets.
- [`crates/amda-runtime`](https://github.com/cleett/amda/blob/main/crates/amda-runtime) — Slab VRAM allocator, VMM reservation & mapping registry, async memory pools & static graph activation lifetime aliasing, `Context` queue recycling pool (`free_queues`), Hazard-Verified Wavefront List Scheduler + AQL barrier elision, 8 MiB `copy_htod_on_stream` compute-blit HtoD staging, on-demand single-kernel JIT for multi-template PTX fatbins, streams, stream capture & graph exec updates, module symbol globals, live Tier 0 -> Tier 1 code-object hot-swap, `AMDA_TRACE=1` structured tracer, automatic graph-level fusion including in-graph fused TP collectives (`GEMV + AllReduce + ResidualAdd + RMSNorm`), and Dual-Backend Differential Oracle (`diff.rs`).
- [`crates/amda-cuda`](https://github.com/cleett/amda/blob/main/crates/amda-cuda) — Drop-in CUDA 12/13.5 Driver (`cu*`, `cuGetProcAddress_v2`, VMM `cuMemAddressReserve`/`cuMemMap`) and Runtime (`cuda*`, GNU `.symver` `@@libcudart.so.12`/`@@libcudart.so.13`, `1032`-byte LP64 `cudaDeviceProp`, `__cudaRegisterFatBinary` / `__cudaRegisterVar`, stream capture, `cudaGraphInstantiate` / `cudaGraphGetNodes` / `cudaGraphExecUpdate`, `cudaMallocAsync`/`cudaFreeAsync`, `cudaMemcpy2D`, symbol globals, pinned host memory, events, occupancy) `cdylib` + `rlib` with [amda\_cuda.h](https://github.com/cleett/amda/blob/main/crates/amda-cuda/include/amda_cuda.h).
- [`crates/amda-cublas`](https://github.com/cleett/amda/blob/main/crates/amda-cublas) — Drop-in cuBLAS & cuBLASLt C ABI (`@@libcublas.so.12`/`@@libcublas.so.13` / `@@libcublasLt.so.12`/`@@libcublasLt.so.13`, `cublasCreate_v2`, `cublasSgemm_v2`, `cublasHgemm`, `cublasGemmEx`, strided & pointer-array batched GEMMs, `cublasStrsmBatched`, `cublasLtMatmul`, `amdaFlashAttentionF16`, and `amdaGemvQ4_0F32`) backed by CDNA MFMA / RDNA WMMA / Wave64 GEMV / native Wave64 `Q4_0` GEMV / FlashAttention-2 & portable GPU PTX kernels + [amda\_cublas.h](https://github.com/cleett/amda/blob/main/crates/amda-cublas/include/amda_cublas.h).
- [`crates/amda-nccl`](https://github.com/cleett/amda/blob/main/crates/amda-nccl) — Drop-in NCCL 2.x C ABI (`@@libnccl.so.2`, `ncclCommInitRank`, `ncclCommInitAll`, `ncclGroupStart`/`End`, `ncclAllReduce`, `ncclBroadcast`, `ncclReduce`, `ncclAllGather`, `ncclReduceScatter`, `ncclSend`/`Recv`) backed by direct xGMI4 One-Shot (`<= 2 MiB`) / Two-Shot (`> 2 MiB`) kernels with 8-rank parallel burst loads & 3-level tree reduction alongside multi-GPU xGMI/PCIe P2P fallback (`cudaMemcpyPeer`) + [amda\_nccl.h](https://github.com/cleett/amda/blob/main/crates/amda-nccl/include/amda_nccl.h).
- [`crates/amda-nvml`](https://github.com/cleett/amda/blob/main/crates/amda-nvml) — Drop-in NVML telemetry C ABI (`nvmlInit_v2`, `nvmlDeviceGetName`, `nvmlDeviceGetMemoryInfo`, `nvmlDeviceGetUUID`, `nvmlDeviceGetTemperature`, `nvmlDeviceGetUtilizationRates`, `nvmlDeviceGetPciInfo_v2` / `nvmlDeviceGetPciInfo_v3`) matching KFD `drm_render_minor` topology and real sysfs `PCI_SLOT_NAME` BDFs + [amda\_nvml.h](https://github.com/cleett/amda/blob/main/crates/amda-nvml/include/amda_nvml.h).
- [`crates/amda-cli`](https://github.com/cleett/amda/blob/main/crates/amda-cli) — CLI utility (`info`, `doctor`, `cc`, `profile`, `compile`, `bundle`, `demo`, `diff`, `bench`).
- [`scripts/package_release.sh`](https://github.com/cleett/amda/blob/main/scripts/package_release.sh), [`scripts/install_dropin_shims.sh`](https://github.com/cleett/amda/blob/main/scripts/install_dropin_shims.sh), & [`scripts/amda-nvcc`](https://github.com/cleett/amda/blob/main/scripts/amda-nvcc) — Builds the two-layer release distribution (`dist/amda-core-<os>-<arch>.tar.gz` `<20 MiB` Core Runtime + optional `dist/amda-llvm-sidecar-<os>-<arch>.tar.gz` LLVM/Clang Sidecar), drop-in `libcuda.so.1`, `libcudart.so.12`/`.13`, `libcublas.so.12`/`.13`, `libcublasLt.so.12`/`.13`, `libnccl.so.2`, `libnvidia-ml.so.1` shims, and `CMAKE_CUDA_COMPILER=amda-nvcc` wrapper.
- [`examples/c_vector_add.c`](https://github.com/cleett/amda/blob/main/examples/c_vector_add.c), [`examples/c_nvcc_abi.c`](https://github.com/cleett/amda/blob/main/examples/c_nvcc_abi.c), [`examples/c_llama_mvp.c`](https://github.com/cleett/amda/blob/main/examples/c_llama_mvp.c), [`examples/c_m3a_bench.c`](https://github.com/cleett/amda/blob/main/examples/c_m3a_bench.c), [`examples/c_m3b_bench.c`](https://github.com/cleett/amda/blob/main/examples/c_m3b_bench.c), [`examples/c_m4_unified_bench.c`](https://github.com/cleett/amda/blob/main/examples/c_m4_unified_bench.c), [`examples/c_m5_clang_kernel.cu`](https://github.com/cleett/amda/blob/main/examples/c_m5_clang_kernel.cu), [`examples/c_m5_nccl_bench.c`](https://github.com/cleett/amda/blob/main/examples/c_m5_nccl_bench.c), [`examples/c_m8_bench.c`](https://github.com/cleett/amda/blob/main/examples/c_m8_bench.c), [`examples/c_m9_nccl_bench.c`](https://github.com/cleett/amda/blob/main/examples/c_m9_nccl_bench.c) — Standalone C & CUDA C++17 `.cu` examples verifying zero-`nvcc` Clang `<<<grid, block>>>` kernels, multi-GPU `libnccl.so.2` xGMI4 collectives & fused TP decode graphs, `tile256` FP16/BF16/FP8 GEMM, Stream-K, `251+ TF` GQA FA2 + PagedAttention, and quantized `Q4_0` GEMV.

## Quickstart

Run the full workspace test suite, Clippy lints, and Linux cross-compile check (zero external crates, zero warnings):

```shell
RUSTFLAGS="-D warnings" cargo test --workspace
RUSTFLAGS="-D warnings" cargo check --workspace --target x86_64-unknown-linux-gnu
cargo clippy --workspace --all-targets -- -D warnings
```

Explore CLI commands (with optional `AMDA_TRACE=1` or `AMDA_MOCK_ARCH=gfx942`):

```shell
cargo run -p amda-cli -- doctor
cargo run -p amda-cli -- cc examples/c_m5_clang_kernel.cu -o /tmp/c_m5_clang_kernel && /tmp/c_m5_clang_kernel
AMDA_MOCK_DEVICES=8 AMDA_MOCK_ARCH=gfx942 cargo run -p amda-cli -- doctor
cargo run -p amda-cli -- profile --json /tmp/amda_trace.json -- /tmp/c_m5_clang_kernel
cargo run -p amda-cli -- diff --lhs gfx1100 --rhs gfx942
cargo run --release -p amda-cli -- bench --iters 50 --target gfx1100
```

Build drop-in C shared libraries and run the Mini-LLM C99 example (`cudaMallocHost` + `cublasSgemm_v2` + nvcc PTX `row_softmax` + `nvml`):

```shell
cargo build -p amda-cuda -p amda-cublas -p amda-nvml
./scripts/install_dropin_shims.sh target/debug dist/lib
clang -std=c99 -Wall -Wextra -Werror \
  -Icrates/amda-cuda/include -Icrates/amda-cublas/include -Icrates/amda-nvml/include \
  examples/c_llama_mvp.c -Ldist/lib -lamda_cuda -lamda_cublas -lamda_nvml -lm \
  -Wl,-rpath,$(pwd)/dist/lib -o /tmp/amda_c_llama_mvp && /tmp/amda_c_llama_mvp
```

## Special Thanks

[![Hot Aisle](https://camo.githubusercontent.com/5ab6f14d3f78c5ba4e9958c9482e1f1876767219b24955a0544b60ef737e2024/68747470733a2f2f636f6e736f6c652e686f746169736c652e6170702f66617669636f6e2e737667)](https://hotaisle.xyz)

Special thanks to **[Hot Aisle](https://hotaisle.xyz)** ([hotaisle.xyz](https://hotaisle.xyz)) for generously providing **$250 in bare-metal AMD Instinct compute credits** to test and benchmark AMDA's **8× MI300X (`gfx942`)** direct xGMI4 collectives (`amda-nccl`) and fused tensor-parallel decode graphs.

## License & Contributing

AMDA's open-core crates are licensed under the [Apache License, Version 2.0](https://github.com/cleett/amda/blob/main/LICENSE) (see also [NOTICE](https://github.com/cleett/amda/blob/main/NOTICE)). Please review [CONTRIBUTING.md](https://github.com/cleett/amda/blob/main/CONTRIBUTING.md) for our clean-room policy, contributor certification / CLA notice, and pre-PR verification checks.

### Trademarks & Non-Affiliation

AMDA is an independent open-source project and is not affiliated with, sponsored by, or endorsed by NVIDIA Corporation or Advanced Micro Devices, Inc. `CUDA`, `cuBLAS`, `NVML`, and `nvcc` are trademarks or registered trademarks of NVIDIA Corporation; `AMD`, `Radeon`, `Instinct`, and `ROCm` are trademarks or registered trademarks of Advanced Micro Devices, Inc. All product names and trademarks remain the property of their respective owners and are used solely to describe runtime compatibility and hardware targets.
