<p align="center">
  <img src="./assets/hero.svg" alt="LLM Inference Systems — Heterogeneous Computing, CUDA, Ascend, Performance Optimization" width="100%" />
</p>

I work on **LLM inference systems and heterogeneous computing**, with a focus on how CPUs and NPUs share work during mixture-of-experts (MoE) inference. I contribute to [KTransformers](https://github.com/kvcache-ai/ktransformers) and build reproducible CUDA experiments to measure how kernel performance changes with workload shape.

## Selected Projects

### [KTransformers](https://github.com/kvcache-ai/ktransformers) · Open Source Contributor

`C++` `Ascend NPU` `Arm NEON` `MoE` `MXFP4` `NUMA`

I optimized CPU expert execution during DeepSeek-V4-Flash decoding on Kunpeng 920 and Ascend 910B4-1. With the companion [SGLang integration](https://github.com/Pan-Boyi/sglang/pull/5), native callbacks let the NPU graph invoke CPU experts directly, bypassing Python and the task queue.

| Benchmark | Baseline | Optimized | Speedup |
| :--- | ---: | ---: | ---: |
| 43-layer NPU graph replay | 17.105 ms | 9.998 ms | **1.71×** |

**Merged contributions**

- [#2296 · MoE decode](https://github.com/kvcache-ai/ktransformers/pull/2296) — Implemented native callbacks, an Arm NEON `MXFP4 × Q8_0` microkernel, and parallel NUMA reduction. All eight layer-0 BF16 test cases matched the baseline bit for bit.
- [#2257 · Ascend deployment](https://github.com/kvcache-ai/ktransformers/pull/2257) — Verified MXFP4 CPU expert weights for all 43 layers against the original checkpoint and linked the community download in the Ascend guide.

### [LLM Inference Lab](https://github.com/Thymos2027/llm-inference-lab) · Personal Project

`CUDA` `C++` `PyTorch` `Nsight` `SASS`

I implemented FP32 matrix multiplication kernels and compared shared memory tiling with register tiling on an RTX 5060 Ti.

| Benchmark | Shared memory tiling | Register tiling | Speedup |
| :--- | ---: | ---: | ---: |
| FP32 GEMM (1024³), median kernel time | 1.076 ms | 0.402 ms | **2.68×** |

At `M=1`, register tiling was slower. Each thread block covered 128 output rows, but the workload needed only one.

[Benchmark methodology, correctness checks, and results →](https://github.com/Thymos2027/llm-inference-lab/blob/main/01-cuda-matmul/BENCHMARKS.md)
