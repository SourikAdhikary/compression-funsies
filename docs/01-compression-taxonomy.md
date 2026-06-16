# Compression Taxonomy

Compression in ML is best understood by the object being compressed and the system bottleneck being attacked.

## 1. Weight Compression

Weights are static model parameters.

Methods:

- scalar quantization
- groupwise quantization
- vector/additive quantization
- outlier-aware quantization
- low-rank factorization
- pruning
- structural slicing
- weight sharing

Why it matters:

- model fits in memory
- model loads faster
- inference can use lower bandwidth
- on-device deployment becomes feasible

Where it helps:

- LLM inference
- edge/mobile models
- embedding models
- diffusion models
- vision transformers

Where it may not help:

- decode workloads dominated by KV cache
- input pipelines
- very small models that are launch-bound
- models without efficient low-bit kernels

Important papers:

- [GPTQ](https://arxiv.org/abs/2210.17323)
- [AWQ](https://arxiv.org/abs/2306.00978)
- [SmoothQuant](https://arxiv.org/abs/2211.10438)
- [SpQR](https://arxiv.org/abs/2306.03078)
- [OmniQuant](https://arxiv.org/abs/2308.13137)
- [AQLM](https://arxiv.org/abs/2401.06118)
- [QuaRot](https://arxiv.org/abs/2404.00456)

## 2. Activation Compression

Activations are intermediate tensors produced during forward or backward passes.

Methods:

- W8A8 / W4A4 quantization
- activation smoothing
- rotation-based outlier removal
- mixed precision
- activation checkpointing, which is compute-memory tradeoff rather than classical compression
- low-rank activation approximation

Why it matters:

- training memory
- inference memory
- memory bandwidth
- intermediate tensor traffic

Key challenge:

Activations have outliers and input-dependent distributions. They are often harder to quantize than weights.

Important papers:

- [SmoothQuant](https://arxiv.org/abs/2211.10438)
- [OmniQuant](https://arxiv.org/abs/2308.13137)
- [QuaRot](https://arxiv.org/abs/2404.00456)
- [SVDQuant](https://arxiv.org/abs/2411.05007)

## 3. KV Cache Compression

The KV cache is runtime state used during autoregressive transformer generation.

Methods:

- cache eviction
- heavy-hitter retention
- attention sink retention
- sliding windows
- layer-wise cache budgets
- per-token/per-channel quantization
- vector quantization
- low-rank plus residual compression
- offloading-aware prefetching

Why it matters:

- long-context inference
- high-concurrency serving
- chat memory
- agents with long trajectories
- retrieval-heavy generation

Key insight:

For long-context LLM serving, KV cache can become as important as model weights. Compressing weights but ignoring KV cache is incomplete.

Important papers:

- [Scissorhands](https://arxiv.org/abs/2305.17118)
- [H2O](https://arxiv.org/abs/2306.14048)
- [StreamingLLM](https://arxiv.org/abs/2309.17453)
- [KIVI](https://arxiv.org/abs/2402.02750)
- [SnapKV](https://arxiv.org/abs/2404.14469)
- [PyramidKV](https://arxiv.org/abs/2406.02069)
- [InfiniGen](https://arxiv.org/abs/2406.19707)
- [TurboQuant](https://arxiv.org/abs/2504.19874)
- [eOptShrinkQ](https://arxiv.org/abs/2605.02905)

## 4. Prompt and Context Compression

Prompt/context compression reduces the input tokens sent to a model.

Methods:

- token pruning
- entropy-based token selection
- extractive compression
- abstractive compression
- learned token classifiers
- gist/memory tokens
- dense embedding replacement
- RAG document summarization

Why it matters:

- lower API cost
- lower prefill latency
- lower memory
- less distraction from irrelevant context
- improved RAG robustness

Key risk:

If the compressor removes the one piece of evidence the model needs, the output can become confidently wrong.

Important papers:

- [Gist Tokens](https://arxiv.org/abs/2304.08467)
- [ICAE](https://arxiv.org/abs/2307.06945)
- [RECOMP](https://arxiv.org/abs/2310.04408)
- [LLMLingua](https://arxiv.org/abs/2310.05736)
- [Selective Context](https://arxiv.org/abs/2310.06201)
- [LongLLMLingua](https://arxiv.org/abs/2310.06839)
- [LLMLingua-2](https://arxiv.org/abs/2403.12968)
- [xRAG](https://arxiv.org/abs/2405.13792)
- [LLM as Token Compressor and Decompressor](https://arxiv.org/abs/2603.25340)

## 5. Token Compression

Token compression reduces the sequence length seen by transformer blocks.

Methods:

- token pruning
- token merging
- adaptive halting
- patching
- grouped code modeling
- learned latent tokens
- audio/video codec token reduction

Why it matters:

- attention cost scales with sequence length
- prefill latency drops
- memory drops
- long multimodal inputs become tractable

Important papers:

- [DynamicViT](https://arxiv.org/abs/2106.02034)
- [A-ViT](https://arxiv.org/abs/2112.07658)
- [Token Merging](https://arxiv.org/abs/2210.09461)
- [Token Merging for Stable Diffusion](https://arxiv.org/abs/2303.17604)
- [WavTokenizer](https://arxiv.org/abs/2408.16532)
- [VALL-E 2](https://arxiv.org/abs/2406.05370)
- [TLDR](https://arxiv.org/abs/2606.09019)

## 6. Structural Compression

Structural compression changes the model shape.

Methods:

- layer dropping
- head pruning
- MLP width pruning
- embedding dimension slicing
- low-rank replacement
- mixture-of-depth
- small-model architecture design

Why it matters:

Dense smaller models often run faster than sparse models because hardware and libraries like regular shapes.

Important papers:

- [LLM-Pruner](https://arxiv.org/abs/2305.11627)
- [SliceGPT](https://arxiv.org/abs/2401.15024)
- [MobileLLM](https://arxiv.org/abs/2402.14905)
- [TinyLlama](https://arxiv.org/abs/2401.02385)

## 7. Distillation

Distillation compresses behavior rather than tensors.

Methods:

- logit distillation
- rationale distillation
- instruction distillation
- preference distillation
- diffusion sampler distillation
- consistency distillation
- domain/task distillation

Why it matters:

- small models can inherit useful behavior
- task-specific models can beat large general models on narrow workloads
- few-step generative models become possible

Important papers:

- [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301)
- [MiniLLM](https://arxiv.org/abs/2306.08543)
- [Knowledge Distillation Survey for LLMs](https://arxiv.org/abs/2402.13116)
- [Progressive Distillation for Diffusion](https://arxiv.org/abs/2202.00512)
- [Consistency Models](https://arxiv.org/abs/2303.01469)
- [Latent Consistency Models](https://arxiv.org/abs/2310.04378)
- [SDXL-Lightning](https://arxiv.org/abs/2402.13929)

## 8. Representation and Embedding Compression

Embeddings are compressed for retrieval, storage, and low-latency vector search.

Methods:

- product quantization
- vector quantization
- binary embeddings
- dimensionality truncation
- Matryoshka embeddings
- learned coarse-to-fine representations
- random rotation quantizers

Why it matters:

- vector DB storage cost
- retrieval latency
- cache fit
- privacy-preserving retrieval
- on-device retrieval

Important papers:

- [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147)
- [TurboQuant](https://arxiv.org/abs/2504.19874)
- [SMEC](https://arxiv.org/abs/2510.12474)
- [Block-Sphere Vector Quantization](https://arxiv.org/abs/2605.19972)

## How To Choose A Compression Family

| Bottleneck | First Compression Family To Try |
| --- | --- |
| model does not fit memory | weight quantization, pruning, structural compression |
| decode concurrency is low | KV cache compression |
| long prompt prefill is slow | prompt/context compression, prefix caching, token compression |
| vector DB storage is huge | embedding compression |
| diffusion generation is slow | step distillation, caching, token merging, diffusion quantization |
| audio token model is too slow | codec/token compression, patching, grouped code modeling |
| edge deployment is the goal | weight quantization, small architecture design, distillation |
| task-specific latency is high | distillation, prompt compression, model routing |

