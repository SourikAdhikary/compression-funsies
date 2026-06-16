# KV Cache, Context, and Token Compression

The most important compression shift in recent LLM systems is this:

```text
weights are no longer the only memory problem.
runtime state and input tokens can dominate the system.
```

For long-context and high-concurrency inference, the KV cache, prompt, and token sequence length are often the real bottlenecks.

## Why KV Cache Compression Matters

During autoregressive decoding, each layer stores keys and values for previous tokens.

KV cache grows with:

```text
layers * heads * head_dim * sequence_length * batch_size * bytes_per_element
```

This affects:

- max concurrent users
- long-context support
- decode bandwidth
- GPU memory fragmentation
- serving cost
- tail latency

Weight quantization alone does not solve this.

## Scissorhands

Paper: [Scissorhands](https://arxiv.org/abs/2305.17118)

Core idea:

Important tokens tend to remain important over time. Scissorhands exploits the persistence-of-importance hypothesis and keeps pivotal KV entries under a fixed memory budget.

Why it mattered:

- early strong framing of KV cache compression as test-time memory management
- introduced importance persistence as a practical heuristic

Compression object:

- KV cache entries

Best fit:

- long generation
- fixed cache budget scenarios

Risk:

- if importance shifts suddenly, retained cache may miss needed evidence

## H2O

Paper: [H2O](https://arxiv.org/abs/2306.14048)

Core idea:

A small set of heavy-hitter tokens contributes much of attention value. Keep a mix of recent tokens and heavy hitters.

Why it mattered:

- strong systems framing
- large claimed throughput and latency benefits under cache pressure
- formalized KV eviction as a dynamic selection problem

Compression object:

- KV cache entries

Best fit:

- memory-limited generation
- dialogue/story generation
- serving with high batch pressure

Risk:

- tasks requiring exact retrieval of non-heavy-hitter tokens may degrade

## StreamingLLM

Paper: [StreamingLLM](https://arxiv.org/abs/2309.17453)

Core idea:

Sliding-window attention fails when the model loses early attention-sink tokens. Keeping initial sink tokens plus recent tokens enables stable streaming beyond training context.

Why it mattered:

- explained attention sinks
- made infinite-ish streaming behavior practical without fine-tuning
- showed that not all retained tokens are semantically important; some are structural anchors

Compression object:

- KV cache window

Best fit:

- streaming chat
- long interactions
- recency-heavy applications

Risk:

- not enough for tasks needing arbitrary old facts unless retrieval or memory is added

## KIVI

Paper: [KIVI](https://arxiv.org/abs/2402.02750)

Core idea:

KV cache keys and values have different distributions. KIVI uses asymmetric 2-bit quantization: per-channel for keys, per-token for values.

Why it mattered:

- treated KV cache quantization as its own distribution problem
- showed large throughput gains by increasing feasible batch size
- tuning-free, practical framing

Compression object:

- KV cache precision

Best fit:

- high-concurrency serving
- long-context inference
- memory-bound decode

Risk:

- quality can depend on task and model
- low-bit cache kernels must be efficient

## SnapKV

Paper: [SnapKV](https://arxiv.org/abs/2404.14469)

Core idea:

Attention heads reveal what they will need from the prompt during an observation window near the end of the prompt. SnapKV uses this to select clustered important positions for each head.

Why it mattered:

- strong prompt-aware KV selection
- targets long prompts before generation
- practical for long-context workloads

Compression object:

- prompt KV cache

Best fit:

- long-context QA
- retrieval-heavy prompts
- tasks with long prefill and shorter decode

Risk:

- depends on prompt observation being predictive

## PyramidKV

Paper: [PyramidKV](https://arxiv.org/abs/2406.02069)

Core idea:

Attention information funnels across layers. Lower layers need wider context, while higher layers focus more. Allocate cache budget non-uniformly across layers.

Why it mattered:

- layer-wise cache compression rather than uniform budgets
- strong long-context benchmark performance at small cache fractions

Compression object:

- layer-specific KV cache size

Best fit:

- long-context models
- cache budget constrained inference

Risk:

- model architecture and layer behavior may affect transferability

## InfiniGen

Paper: [InfiniGen](https://arxiv.org/abs/2406.19707)

Core idea:

For offloading-based inference, do not fetch all KV entries from host memory. Speculate which entries matter for the next layer and prefetch only essential cache entries.

Why it mattered:

- connects compression with offloading and memory hierarchy
- important for systems that spill KV cache outside GPU memory

Compression object:

- fetched KV entries rather than stored entries only

Best fit:

- long generation with CPU/GPU memory offload
- memory-tiered serving systems

Risk:

- wrong prefetch decisions hurt quality or latency

## TurboQuant

Paper: [TurboQuant](https://arxiv.org/abs/2504.19874)

Core idea:

Randomly rotate high-dimensional vectors, then use scalar quantization with near-optimal distortion properties. For inner products, use a residual correction based on quantized Johnson-Lindenstrauss ideas.

Why it mattered:

- unifies vector quantization for KV cache and nearest-neighbor search
- data-oblivious and online-friendly
- strong theory-to-systems bridge

Compression object:

- high-dimensional vectors
- KV cache
- embedding vectors

Best fit:

- long-context KV cache
- vector search
- online compression where calibration is hard

Risk:

- implementation and kernel integration decide real serving wins

## eOptShrinkQ

Paper: [eOptShrinkQ](https://arxiv.org/abs/2605.02905)

Core idea:

KV cache has low-rank shared context plus residual structure. Extract shared low-rank structure with spectral denoising, then quantize residuals more effectively.

Why it mattered:

- connects random matrix theory to KV cache compression
- treats cache as structured signal, not just arbitrary vectors
- very recent direction for near-lossless low-bit KV

Compression object:

- KV cache structure and residuals

Best fit:

- research into near-lossless KV compression
- long-context retrieval tasks

Risk:

- early paper; needs broad reproduction

## Prompt Compression

Prompt compression reduces input tokens before model execution.

### LLMLingua

Paper: [LLMLingua](https://arxiv.org/abs/2310.05736)

Core idea:

Coarse-to-fine token pruning guided by smaller language models and budget control.

Why it mattered:

- made prompt compression practical for API cost and latency
- showed high compression ratios can preserve task performance

### LongLLMLingua

Paper: [LongLLMLingua](https://arxiv.org/abs/2310.06839)

Core idea:

Long context performance depends on where key information sits. Compress prompts to preserve key information density and reduce position bias.

Why it mattered:

- prompt compression can improve quality, not only reduce cost
- useful for RAG and long-document QA

### LLMLingua-2

Paper: [LLMLingua-2](https://arxiv.org/abs/2403.12968)

Core idea:

Train a smaller bidirectional model for token classification using distilled compression labels, making compression faster and more task-agnostic.

Why it mattered:

- moved prompt compression from expensive LM scoring to a learned lightweight compressor
- improved generalization across tasks and LLMs

### Selective Context

Paper: [Selective Context](https://arxiv.org/abs/2310.06201)

Core idea:

Remove redundant context to reduce memory and latency while preserving the useful information.

Why it mattered:

- simple framing for context pruning
- practical for documents, news, and conversations

## RAG Compression

RAG systems often retrieve too much text. Compression can improve both cost and answer quality.

### RECOMP

Paper: [RECOMP](https://arxiv.org/abs/2310.04408)

Core idea:

Compress retrieved documents into summaries before putting them into the prompt. The compressor can also return empty output when retrieval is irrelevant.

Why it mattered:

- selective augmentation is important
- not all retrieved text deserves prompt budget

### xRAG

Paper: [xRAG](https://arxiv.org/abs/2405.13792)

Core idea:

Use dense retrieval embeddings directly as compressed retrieval features, bridged into the LLM representation space, instead of passing retrieved text.

Why it mattered:

- extreme context compression
- suggests RAG can become multimodal fusion between vector retrieval and language model input
- potentially large FLOP reduction

Risk:

- requires bridge training
- less transparent than text evidence
- production debugging and citation are harder

## Learned Memory Tokens

### Gist Tokens

Paper: [Gist Tokens](https://arxiv.org/abs/2304.08467)

Core idea:

Train models to compress prompts into reusable gist tokens.

Use case:

- repeated system prompts
- task prompts
- agents with reusable instructions

### ICAE

Paper: [In-context Autoencoder](https://arxiv.org/abs/2307.06945)

Core idea:

Compress long context into compact memory slots that an LLM can condition on.

Use case:

- long-document memory
- repeated context reuse
- learned context compression

### LLM As Token Compressor and Decompressor

Paper: [Large Language Model as Token Compressor and Decompressor](https://arxiv.org/abs/2603.25340)

Core idea:

Fine-tune an LLM to encode long text into compact latent Z-tokens and reconstruct/decompress text exactly or near-exactly.

Why it matters:

- points toward token-efficient reasoning and generation in compressed latent spaces
- very recent direction

Risk:

- early research; needs robust evaluation on factuality, exactness, and safety

## Token Merging and Sequence Compression

### Token Merging

Paper: [Token Merging](https://arxiv.org/abs/2210.09461)

Core idea:

Merge similar transformer tokens instead of pruning them. Merging preserves more information than dropping tokens.

Use cases:

- vision transformers
- video transformers
- audio transformers
- diffusion models

### Token Merging for Stable Diffusion

Paper: [Token Merging for Stable Diffusion](https://arxiv.org/abs/2303.17604)

Core idea:

Apply token merging inside diffusion transformer components to reduce computation and memory.

Why it matters:

- training-free acceleration
- stacks with efficient attention implementations

### DynamicViT and A-ViT

Papers:

- [DynamicViT](https://arxiv.org/abs/2106.02034)
- [A-ViT](https://arxiv.org/abs/2112.07658)

Core idea:

Adaptively prune or halt tokens in vision transformers depending on input complexity.

Why it matters:

- establishes dynamic token sparsification as an input-adaptive compression family

## Practical Decision Table

| Problem | Best Starting Method |
| --- | --- |
| long prompt cost | LLMLingua, LongLLMLingua, LLMLingua-2 |
| long RAG context | RECOMP, xRAG, Selective Context |
| long chat memory | StreamingLLM, H2O, Scissorhands |
| decode memory pressure | KIVI, TurboQuant, QuaRot-style KV quantization |
| long prompt KV pressure | SnapKV, PyramidKV |
| offloaded long generation | InfiniGen |
| multimodal token overload | ToMe, DynamicViT, audio token compression |

## Strong Project Idea

Build a long-context compression benchmark:

```text
methods:
  full context
  LLMLingua-style prompt compression
  Selective Context
  H2O-style KV eviction
  KIVI-style KV quantization, if available
  SnapKV/PyramidKV-style selection, if available

tasks:
  long QA
  summarization
  needle retrieval
  multi-hop RAG

metrics:
  accuracy
  faithfulness
  prefill latency
  decode latency
  max concurrency
  KV memory
  cost per request
```

The key is to show when input compression beats KV compression and when the reverse is true.

