# Pruning, Sparsity, and Structural Compression

Pruning removes parts of a model. The hard part is not removing parameters; the hard part is getting real speedups on hardware while preserving quality.

## The Central Problem

There are two kinds of sparsity:

```text
unstructured sparsity:
  arbitrary weights are zero
  high theoretical compression
  hard to accelerate without sparse kernels

structured sparsity:
  channels, heads, rows, columns, layers, or dimensions are removed
  easier to accelerate
  often more quality-sensitive
```

Modern pruning papers increasingly favor structures that map to dense smaller models because real hardware likes regular shapes.

## SparseGPT

Paper: [SparseGPT](https://arxiv.org/abs/2301.00774)

Core idea:

SparseGPT prunes massive GPT models in one shot using approximate second-order reconstruction, without full retraining.

Why it mattered:

- showed billion-scale and 100B-scale LLMs could be pruned post-training
- strong evidence that LLMs have removable redundancy
- compatible with semi-structured sparsity and quantization

Compression object:

- weights

Compression style:

- unstructured or semi-structured pruning

Best fit:

- research into LLM sparsity
- cases with sparse kernel support

Limitations:

- unstructured sparsity may not produce proportional wall-clock speedups
- sparse formats and kernels matter
- quality can degrade at high sparsity

What to learn:

- second-order pruning
- reconstruction-aware sparsity
- difference between parameter sparsity and runtime speed

## Wanda

Paper: [Wanda](https://arxiv.org/abs/2306.11695)

Core idea:

Prune weights using a simple importance score: weight magnitude multiplied by corresponding input activation magnitude.

Why it mattered:

- much simpler than second-order methods
- no retraining or weight updates
- strong baseline for LLM pruning

Compression object:

- weights

Compression style:

- activation-aware pruning

Best fit:

- simple post-training pruning baselines
- reproductions and ablations

Limitations:

- sparse hardware support still matters
- may not beat more complex methods at extreme sparsity

What to learn:

- activation-aware importance
- simple baselines can be strong
- pruning should be compared against quantization

## LLM-Pruner

Paper: [LLM-Pruner](https://arxiv.org/abs/2305.11627)

Core idea:

Prune coupled structures in an LLM using gradient information, then recover quality with lightweight LoRA tuning.

Why it mattered:

- focuses on structural pruning
- acknowledges that pruning often needs some recovery
- more deployable than arbitrary sparsity if shapes shrink

Compression object:

- coupled model structures

Compression style:

- structural pruning plus recovery tuning

Best fit:

- task-agnostic smaller model generation
- cases where fine-tuning is feasible

Limitations:

- needs data for recovery
- pruning decisions can be architecture-specific
- compressed model may lose broad ability

What to learn:

- dependency-aware pruning
- recovery fine-tuning
- structural vs unstructured tradeoffs

## SliceGPT

Paper: [SliceGPT](https://arxiv.org/abs/2401.15024)

Core idea:

Use computational invariance in transformers to delete rows and columns, reducing embedding dimension and creating smaller dense models.

Why it mattered:

- dense smaller model can run faster without sparse kernels
- removes parameters and compute in hardware-friendly ways
- conceptually important because it reframes pruning as shape reduction

Compression object:

- embedding/model dimensions

Compression style:

- dense structural slicing

Best fit:

- real inference speedups
- reducing GPU count
- consumer GPU deployment

Limitations:

- quality drop depends on model and slice ratio
- not as simple as loading a quantized checkpoint

What to learn:

- computational invariance
- dense structural compression
- why hardware-friendly compression matters

## Token Pruning Is Also Pruning

In ViTs and multimodal models, pruning can happen over tokens instead of weights.

Important papers:

- [DynamicViT](https://arxiv.org/abs/2106.02034)
- [A-ViT](https://arxiv.org/abs/2112.07658)
- [Token Merging](https://arxiv.org/abs/2210.09461)

Why this matters:

In transformer workloads, reducing sequence length can be more valuable than reducing parameter count, especially when attention dominates.

## Semi-Structured Sparsity

Modern accelerators sometimes support patterns like 2:4 sparsity.

Benefits:

- hardware-friendly compared to arbitrary zeros
- can produce real speedups
- compatible with some vendor libraries

Costs:

- constrained pruning pattern
- quality may be worse than unconstrained sparsity at the same zero count
- hardware-specific benefit

## Pruning vs Quantization

| Question | Pruning | Quantization |
| --- | --- | --- |
| Reduces memory? | yes | yes |
| Reduces compute? | only if hardware exploits sparsity or shapes shrink | sometimes, if low-bit kernels are fast |
| Easy to deploy? | structured: maybe, unstructured: harder | often easier |
| Quality risk | structure-dependent | bitwidth/outlier-dependent |
| Best for | removing redundant compute | reducing precision/storage/bandwidth |

In practice:

- weight quantization is usually the first deployment move
- structural pruning is attractive when you need dense smaller models
- unstructured pruning is attractive when sparse hardware/software exists
- token pruning is attractive for long sequence models

## Structural Compression Beyond Pruning

### MobileLLM

Paper: [MobileLLM](https://arxiv.org/abs/2402.14905)

Core idea:

For sub-billion parameter models, architecture matters deeply. Deep-thin architectures, embedding sharing, grouped-query attention, and block-wise sharing improve small-model quality.

Why it matters:

Compression is not only post-training. Sometimes the best compression is designing a smaller model correctly from the start.

### TinyLlama

Paper: [TinyLlama](https://arxiv.org/abs/2401.02385)

Core idea:

Train a compact model with modern open-source efficiency improvements and enough tokens.

Why it matters:

Small models are not just compressed large models; they need their own training recipes.

## Evaluation Checklist

For pruning papers or projects, always ask:

- Is the sparsity unstructured or structured?
- Does the reported speedup use actual sparse kernels?
- Are model dimensions physically smaller?
- Is quality measured only by perplexity or by downstream tasks?
- Is recovery fine-tuning used?
- What calibration or recovery data is required?
- Is the compression compatible with quantization?
- Does memory shrink in actual serving?

## Strong Project Idea

Build a pruning-vs-quantization comparison:

```text
model:
  small open LLM or ViT

methods:
  dense baseline
  weight quantization
  unstructured pruning
  semi-structured pruning if supported
  structural pruning/slicing if feasible
  token pruning or token merging for ViT

metrics:
  model size
  memory
  latency
  throughput
  task quality
  hardware utilization
```

The important result is not "which compresses most." It is:

```text
which compression produces actual wall-clock benefit on real hardware?
```

