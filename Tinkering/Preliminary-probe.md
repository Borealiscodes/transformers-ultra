---
title: "Preliminary Security & Determinism Audit Framework: 8b-is/transformers-ultra"
target_repository: "https://github.com"
audit_status: "UNTESTED_SCAFFOLD / PRELIMINARY_CHECKLIST"
date: 2026-12-14
---

# Preliminary Security & Determinism Audit Framework: `8b-is/transformers-ultra`

> **Epistemic Disclaimer:** This checklist is a preliminary scaffolding draft generated prior to line-by-line source inspection. All audit hypotheses below must be verified offline against byte-exact file hashes (`SHA-256`) and direct code review before drawing formal conclusions. Not Authoritative just an LLM synthesized surface probe.

---

## 1. Numerical Exactness & Quantization Integrity
**Primary Targets:** `src/minimax_ternary/quant.py`, `src/minimax_ternary/pq.py`, `src/minimax_ternary/sota_math.py`, `pq_asm/`

*   [ ] **Ternary Execution Path (`quant.py`, `sota_math.py`):** Verify whether `{-1, 0, +1}` ternary weights execute via bit-packed integer addition/subtraction or silently dequantize back to `FP16`/`FP32` floats during matrix multiplication.
*   [ ] **Accumulator Precision (`FP8/TMA` & `pq_asm`):** Check low-precision kernels for accumulation bit-width (`FP32` vs. integer accumulators) and verify protection against underflow, overflow, and non-associative rounding drift across NVIDIA CUDA and Apple Metal (`MSL`) backends.
*   [ ] **Product Quantization Codebooks (`pq.py`):** Audit codebook centroid scaling and distance table lookups for rounding accumulation and affine scaling distortion.

## 2. Native FFI, Memory Safety & Zero-Allocation Bounds
**Primary Targets:** `src/minimax_ternary/udt_sentinel_ctypes.py`, `v4/`, `evon_wasm_harness/`

*   [ ] **FFI Pointer & Buffer Validation (`udt_sentinel_ctypes.py`):** Audit all `ctypes.CDLL` library loads, raw pointer casts (`ctypes.POINTER`, `c_void_p`), and buffer length checks to prevent heap/stack overflows or arbitrary shared-object loading.
*   [ ] **Slotted Static KV Cache Isolation (`v4/`):** Verify slot allocation, indexing, and recycling logic to ensure concurrent or batched sequences cannot read stale KV cache entries from adjacent slots (cross-sequence data bleed) or trigger out-of-bounds writes.
*   [ ] **Static Graph & Kernel Replay Safety (`CUDA Graphs` / `MSL`):** Check whether dynamic sequence lengths or branching speculative trees violate static memory pointer assumptions captured inside sub-5µs CUDA graphs.
*   [ ] **WebAssembly Sandbox Boundaries (`evon_wasm_harness/`):** Inspect host function imports and linear memory limits to confirm guest Wasm modules cannot escape sandbox isolation or access unauthorized host memory/files.

## 3. Decoding Determinism & Logit Steering Readiness
**Primary Targets:** `v4/` (Fused Logits Sampling & Tree Speculative Decoding)

*   [ ] **Pre-Softmax Masking Compatibility (`-inf` Handling):** Inspect fused logits sampling kernels to confirm that setting disallowed token logits to `-inf` (for prefix-trie or grammar masking) produces an exact `0.0` post-softmax probability rather than propagating `NaN` values through fast-math `exp()` approximations.
*   [ ] **Speculative Decoding Distribution Preservation:** Verify that tree speculative decoding acceptance/rejection sampling preserves the exact target token distribution without introducing silent approximation bias under high throughput.

## 4. Serialization Hygiene & Egress Boundaries
**Primary Targets:** `src/minimax_ternary/export.py`, `model.py`, `orchestrator_client.py`, `v4_client.py`, `collectors.py`, `pyproject.toml`

*   [ ] **Safe Weight Serialization (`export.py`, `model.py`):** Confirm that checkpoint saving/loading prohibits `pickle` / `torch.load` (`__reduce__` RCE vectors) and enforces passive tensor buffers (`safetensors` or raw binary headers with strict schema validation).
*   [ ] **Zero-Egress Network Audit (`orchestrator_client.py`, `v4_client.py`, `collectors.py`):** Inspect all socket, HTTP, or RPC client modules to determine whether inference operates strictly offline (`0 B` external egress) or transmits telemetry, prompts, or orchestration metadata externally.
*   [ ] **Dependency & Build Supply Chain (`pyproject.toml`):** Audit pinned dependencies, native compiler flags, and third-party packages for unverified remote code execution or namespace confusion risks.

## 5. Empirical Claims vs. Implementation Verification
**Primary Targets:** `benchmark_results.json`, `docs/superpowers/plans/`, `v1_archive/reports/`

*   [ ] **Benchmark Reproducibility:** Cross-check latency and throughput metrics in `benchmark_results.json` against runnable code in `v4/` to distinguish production-ready kernels from experimental stubs or hardware-specific edge cases.
