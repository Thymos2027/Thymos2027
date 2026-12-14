<p align="center">
  <img src="./assets/hero.svg" alt="Zhiqiang Wang — LLM Inference and GPU Systems" width="100%" />
</p>

<p align="center">
  <strong>GPU Programming · LLM Inference Systems · Reproducible Experiments</strong>
</p>

I work on LLM inference across CPUs, GPUs, and Ascend NPUs. I profile bottlenecks, optimize kernels, and check numerical correctness against a baseline.

## Selected Projects

### [KTransformers](https://github.com/kvcache-ai/ktransformers) · Contributor · 2 merged PRs

I optimized CPU expert execution during DeepSeek-V4-Flash decoding on Ascend. With the companion [SGLang integration](https://github.com/Pan-Boyi/sglang/pull/5), **43-layer NPU graph replay time fell from 17.105 ms to 9.998 ms (1.71×)** on Kunpeng 920 and Ascend 910B4-1.

- [#2296 · MoE decode](https://github.com/kvcache-ai/ktransformers/pull/2296) — Implemented native callbacks and an Arm NEON `MXFP4 × Q8_0` microkernel. All eight layer-0 BF16 test cases matched the baseline bit for bit.
- [#2257 · Ascend setup](https://github.com/kvcache-ai/ktransformers/pull/2257) — Added a community download for MXFP4 CPU expert weights to the Ascend guide and verified all 43 layers against the original checkpoint.

### [LLM Inference Lab](https://github.com/Thymos2027/llm-inference-lab) · CUDA kernel profiling

I implemented FP32 matrix multiplication kernels from a naive baseline through shared memory and register tiling, then used CUDA Events for timing, Nsight for profiling, and SASS to inspect generated instructions.

On an RTX 5060 Ti, register tiling brought median kernel time to **0.402 ms** for `1024³` matrix multiplication, a **2.68×** speedup over the shared memory baseline in the same run. At `M=1`, register tiling was slower. [Benchmark setup, correctness checks, and results →](https://github.com/Thymos2027/llm-inference-lab/blob/main/01-cuda-matmul/BENCHMARKS.md)

### [Periodical Archiver](https://github.com/Thymos2027/periodical-archiver) · Playwright automation

I built a resumable workflow that archives periodicals through an authorized account, tracks failed downloads, and produces EPUB, PDF, TXT, covers, and issue summaries.
