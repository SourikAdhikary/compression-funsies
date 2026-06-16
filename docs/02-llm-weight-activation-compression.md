# LLM Weight and Activation Compression

LLM quantization research since 2022 is mostly about one tension:

```text
lower bits reduce memory and bandwidth,
but outliers and hardware realities decide whether quality and speed survive.
```

## Why LLM Quantization Is Hard

LLMs have:

- huge weight matrices
- activation outliers
- layer sensitivity differences
- instruction-tuned behavior that can be brittle
- long-tail benchmark failures
- hardware-specific low-bit kernels
- different prefill and decode bottlenecks

The central distinction:

```text
weight-only quantization saves model memory
weight + activation quantization can save compute and bandwidth
KV cache quantization saves runtime state
```

Do not mix these up.

## GPTQ

Paper: [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323)

Core idea:

GPTQ performs one-shot post-training weight quantization using approximate second-order information. It quantizes weights while trying to minimize the layer output reconstruction error implied by calibration activations.

Why it mattered:

- showed GPT-scale models could be quantized to 3-4 bits without full retraining
- made single-GPU deployment of much larger models more practical
- became a foundation for many weight-only quantization workflows

Compression object:

- weights

Best fit:

- local inference
- model memory reduction
- weight bandwidth reduction during decode

Limitations:

- weight-only does not solve activation or KV cache memory
- calibration data and implementation choices matter
- speedup depends on low-bit kernels, not only bit count

What to learn:

- Hessian-aware quantization
- layer-wise reconstruction
- calibration set sensitivity
- difference between memory footprint and actual latency

## SmoothQuant

Paper: [SmoothQuant](https://arxiv.org/abs/2211.10438)

Core idea:

Activations are harder to quantize than weights because of outliers. SmoothQuant applies an equivalent transformation that shifts quantization difficulty from activations to weights, enabling W8A8 quantization.

Why it mattered:

- framed activation outliers as the core blocker for full INT8 LLM inference
- enabled efficient weight + activation quantization without retraining
- influenced later smoothing and outlier migration methods

Compression object:

- weights and activations

Best fit:

- serving stacks with INT8 kernels
- models where W8A8 gives actual acceleration

Limitations:

- 8-bit, not extreme low-bit
- needs hardware/software support for fast INT8
- smoothing parameters require calibration

What to learn:

- mathematically equivalent transformations
- activation outlier migration
- why activation quantization is different from weight quantization

## AWQ

Paper: [AWQ](https://arxiv.org/abs/2306.00978)

Core idea:

Not all weights matter equally. AWQ uses activation statistics to identify salient channels and protect them through scaling rather than hardware-inefficient mixed precision.

Why it mattered:

- practical 4-bit weight-only quantization
- strong generalization across instruction-tuned and multimodal models
- influential for on-device LLM and VLM deployment

Compression object:

- weights

Best fit:

- W4A16 inference
- edge/mobile/consumer GPU inference
- cases where activation quantization is too risky

Limitations:

- still weight-only
- decode speedups depend on kernels and batch size
- calibration still matters

What to learn:

- activation-aware saliency
- protecting important channels without mixed precision
- why hardware-friendly formats matter

## SpQR

Paper: [SpQR](https://arxiv.org/abs/2306.03078)

Core idea:

Most weights can be compressed to low precision, but outlier weights cause large errors. SpQR stores outliers separately in higher precision and quantizes the rest.

Why it mattered:

- near-lossless compression target
- explicit sparse plus quantized representation
- useful conceptual bridge between quantization and sparsity

Compression object:

- weights

Best fit:

- quality-sensitive low-bit deployment
- consumer GPU memory constraints

Limitations:

- sparse outlier side structures complicate kernels
- not always speed-optimal

What to learn:

- outlier isolation
- sparse-quantized formats
- accuracy vs implementation complexity

## OmniQuant

Paper: [OmniQuant](https://arxiv.org/abs/2308.13137)

Core idea:

Instead of hand-designing quantization parameters, OmniQuant optimizes clipping and equivalent transformations using block-wise reconstruction.

Why it mattered:

- improved low-bit PTQ across W4A4, W4A16, W3A16, and W2A16 settings
- showed learned calibration can stay practical without full retraining

Compression object:

- weights and activations

Best fit:

- aggressive low-bit experiments
- research comparisons

Limitations:

- calibration/optimization cost is higher than simple PTQ
- deployment still depends on kernels

What to learn:

- learnable clipping
- block-wise reconstruction
- tradeoff between PTQ simplicity and calibration quality

## QuIP

Paper: [QuIP](https://arxiv.org/abs/2307.13304)

Core idea:

Quantization improves when weight and Hessian directions are incoherent. QuIP uses random orthogonal transformations and adaptive rounding to make low-bit quantization easier.

Why it mattered:

- pushed 2-bit quantization into viable territory
- gave stronger theoretical framing for LLM quantization
- inspired rotation/incoherence thinking in later methods

Compression object:

- weights

Best fit:

- extreme compression research
- theoretical understanding of quantization

Limitations:

- more complex than widely deployed methods
- 2-bit deployment quality can be workload-sensitive

What to learn:

- incoherence
- orthogonal transforms
- theoretical guarantees for quantization

## AQLM

Paper: [AQLM](https://arxiv.org/abs/2401.06118)

Core idea:

AQLM uses additive quantization with multiple codebooks to represent weights at very low bitrates, especially 2-3 bits per parameter.

Why it mattered:

- strong Pareto frontier for extreme compression
- connects classic multi-codebook quantization with LLM compression
- practical GPU/CPU implementations

Compression object:

- weights

Best fit:

- memory-constrained local inference
- 2-bit and 3-bit model compression research

Limitations:

- codebook-based representations require specialized kernels
- may not be the easiest production path

What to learn:

- additive quantization
- codebook methods
- why scalar quantization may be insufficient at extreme bitrates

## QuaRot

Paper: [QuaRot](https://arxiv.org/abs/2404.00456)

Core idea:

QuaRot applies rotations to remove outliers from hidden states while preserving model function. This enables 4-bit quantization across weights, activations, and KV cache.

Why it mattered:

- moves beyond weight-only quantization
- shows rotations can make activations and KV cache easier to quantize
- connects quantization, invariance, and deployment

Compression object:

- weights
- activations
- KV cache

Best fit:

- full-stack low-bit inference research
- cases where activation/KV memory matters

Limitations:

- needs careful integration
- speed depends on implementation details

What to learn:

- computational invariance
- outlier-free representations
- full-stack quantization

## BitNet and 1.58-bit Models

Papers:

- [BitNet](https://arxiv.org/abs/2310.11453)
- [BitNet b1.58](https://arxiv.org/abs/2402.17764)

Core idea:

Instead of quantizing a pretrained dense model after the fact, train models around extremely low-bit weights from the start.

Why it mattered:

- points toward architectures and hardware co-designed for low-bit computation
- suggests a different scaling recipe for efficient models

Compression object:

- architecture and weights

Best fit:

- future model families
- hardware-aware model design

Limitations:

- not a drop-in compressor for arbitrary pretrained models
- ecosystem and kernel maturity matter

What to learn:

- compression-aware pretraining
- low-bit scaling laws
- hardware co-design implications

## Diffusion Quantization Lessons For LLM People

Diffusion quantization papers such as [Q-Diffusion](https://arxiv.org/abs/2302.04304), [PTQD](https://arxiv.org/abs/2305.10657), and [SVDQuant](https://arxiv.org/abs/2411.05007) are worth reading even if you only care about LLMs.

Why:

- they show calibration can be timestep-dependent
- they handle activation distribution shifts
- they show low-rank outlier absorption as an alternative to smoothing
- they emphasize kernel co-design

SVDQuant is especially important because it absorbs outliers into a low-rank branch and fuses low-rank and low-bit computation to avoid extra memory traffic.

## Practical Selection Guide

| Goal | Start With |
| --- | --- |
| easiest local 4-bit LLM deployment | AWQ or GPTQ ecosystem |
| W8A8 serving | SmoothQuant |
| extreme 2-3 bit research | AQLM, QuIP |
| activation + weight compression | OmniQuant, SmoothQuant, QuaRot |
| full-stack 4-bit including KV | QuaRot-style methods |
| future low-bit architecture | BitNet / b1.58 |
| quality-sensitive low-bit | SpQR, AQLM |

## Common Evaluation Mistakes

- reporting memory compression without latency
- reporting latency without batch size and sequence length
- ignoring prefill vs decode split
- testing only perplexity, not instruction following
- ignoring long-context degradation
- ignoring low-bit kernel availability
- comparing quantized model to untuned baseline
- not measuring power or cost when claiming efficiency

## Good Reproduction Project

Build a quantization comparison harness:

```text
models:
  7B or smaller open LLM

methods:
  FP16/BF16 baseline
  GPTQ
  AWQ
  SmoothQuant or W8A8 if supported
  one extreme low-bit method

metrics:
  memory
  load time
  prefill latency
  decode latency
  throughput
  perplexity
  task accuracy
  long-context degradation
```

The writeup should answer:

- When does weight compression translate to latency?
- When is it only a memory win?
- What breaks first as bitwidth drops?

