# ML Compression Research Guide

A detailed guide to recent compression research that matters for modern ML systems, infrastructure, and applications.

This guide focuses on papers from roughly 2021-2026, with extra weight on the 2023-2026 wave around LLMs, long-context inference, diffusion systems, neural codecs, retrieval, and on-device deployment. It is written for engineers who want to use compression research to build better systems, not just collect paper titles.

Current through: **June 16, 2026**.

## Why Compression Matters Now

Compression is no longer just "make the model smaller." In modern ML, compression is how we:

- fit larger models onto limited devices
- increase batch size and serving throughput
- reduce inference latency
- reduce memory bandwidth pressure
- lower cost per request
- extend context windows
- improve retrieval and vector search scalability
- make speech, audio, image, and video generation usable in real products
- turn large teachers into deployable students
- trade bandwidth for computation
- build private/on-device AI

The key shift of the last few years:

```text
compression moved from static model-size reduction
to dynamic systems optimization across weights, activations, KV cache, tokens, context, embeddings, and generated modalities.
```

## What This Guide Covers

Compression research is split into eight practical families:

1. **Weight quantization**: compress model parameters for cheaper inference.
2. **Activation and full-stack quantization**: compress intermediate values, not only weights.
3. **KV cache compression**: reduce memory and bandwidth during autoregressive inference.
4. **Pruning and sparsity**: remove weights, channels, dimensions, tokens, or structures.
5. **Prompt, context, and RAG compression**: shorten input context while preserving task-relevant information.
6. **Token and sequence compression**: reduce the number of tokens processed by transformers.
7. **Distillation and small-model transfer**: move capabilities from large models to smaller ones.
8. **Modality compression**: neural codecs, diffusion acceleration, embeddings, audio tokens, and generative compression.

## Recommended Reading Order

Start with the mental model, then read by application area.

1. [Compression Taxonomy](docs/01-compression-taxonomy.md)
2. [LLM Weight and Activation Compression](docs/02-llm-weight-activation-compression.md)
3. [KV Cache, Context, and Token Compression](docs/03-kv-context-token-compression.md)
4. [Pruning, Sparsity, and Structural Compression](docs/04-pruning-sparsity-structural-compression.md)
5. [Distillation and Small Models](docs/05-distillation-and-small-models.md)
6. [Multimodal, Diffusion, Audio, and Embedding Compression](docs/06-multimodal-diffusion-audio-embedding-compression.md)
7. [Application Playbooks](docs/07-application-playbooks.md)
8. [Paper Index](docs/08-paper-index.md)
9. [Reading Plan](docs/09-reading-plan.md)
10. [Deep Paper Notes](docs/10-deep-paper-notes.md)
11. [Evaluation Protocols](docs/11-evaluation-protocols.md)
12. [Implementation Notes](docs/12-implementation-notes.md)
13. [Research Opportunities](docs/13-research-opportunities.md)

Useful quick reference:

- [Compression Method Cheat Sheet](cheatsheets/method-cheatsheet.md)

## The Big Mental Model

Every compression method answers four questions:

```text
What object is being compressed?
  weights, activations, KV cache, tokens, prompts, embeddings, audio latents, diffusion steps

What constraint matters?
  memory capacity, memory bandwidth, latency, throughput, cost, storage, network, energy

What quality must survive?
  perplexity, task accuracy, factuality, retrieval recall, image quality, audio intelligibility, speaker identity

Where is the decompression or approximation paid?
  offline preprocessing, runtime dequantization, extra kernels, teacher model, receiver-side generative model
```

A compression paper is useful only if its savings hit the real bottleneck.

For example:

- Weight-only 4-bit quantization helps if model weights dominate memory or bandwidth.
- KV cache compression helps if long-context decode or high-concurrency serving is memory-bound.
- Prompt compression helps if input tokens dominate API cost or prefill latency.
- Token merging helps if transformer sequence length dominates compute.
- Distillation helps if you can accept task-specific or domain-specific behavior.
- Neural codec compression helps if raw signal tokens are too dense for language-model-style processing.

## Compression Axes

| Axis | Examples | Main Benefit | Main Risk |
| --- | --- | --- | --- |
| Parameter precision | GPTQ, AWQ, SmoothQuant, QuaRot | lower model memory, faster inference | quality loss, kernel support |
| Runtime state | KIVI, H2O, SnapKV, PyramidKV, TurboQuant | longer context, higher batch size | lost long-range evidence |
| Structure | SparseGPT, Wanda, SliceGPT, LLM-Pruner | less compute or memory | hardware may not exploit sparsity |
| Input context | LLMLingua, Selective Context, RECOMP, xRAG | lower prompt cost and prefill | factual omission |
| Token count | ToMe, DynamicViT, TLDR, VALL-E 2 grouped code modeling | less transformer compute | spatial/temporal detail loss |
| Generative steps | LCM, SDXL-Lightning, consistency models | faster image/video generation | diversity/quality tradeoff |
| Representation size | Matryoshka, Product Quantization, TurboQuant | cheaper retrieval/storage | recall loss |
| Teacher-to-student | MiniLLM, Distilling Step-by-Step | smaller deployable model | teacher bias, task narrowness |

## The Papers That Changed The Shape Of The Field

If you only have time for a compact starting set, read these:

### LLM Quantization

- [GPTQ](https://arxiv.org/abs/2210.17323): one-shot second-order weight quantization for GPT-scale models.
- [SmoothQuant](https://arxiv.org/abs/2211.10438): migrates activation outlier difficulty into weights for W8A8 LLM inference.
- [AWQ](https://arxiv.org/abs/2306.00978): activation-aware weight-only quantization, protecting salient channels.
- [QuaRot](https://arxiv.org/abs/2404.00456): uses rotations to remove outliers and enable 4-bit weights, activations, and KV cache.
- [AQLM](https://arxiv.org/abs/2401.06118): additive quantization for extreme 2-3 bit LLM compression.

### KV Cache and Long Context

- [H2O](https://arxiv.org/abs/2306.14048): heavy-hitter KV cache eviction.
- [StreamingLLM](https://arxiv.org/abs/2309.17453): attention sinks for streaming long sequences.
- [KIVI](https://arxiv.org/abs/2402.02750): asymmetric 2-bit KV cache quantization.
- [SnapKV](https://arxiv.org/abs/2404.14469): prompt-observation-window-based KV selection.
- [PyramidKV](https://arxiv.org/abs/2406.02069): layer-wise cache budget allocation.
- [TurboQuant](https://arxiv.org/abs/2504.19874): vector quantization with near-optimal distortion, useful for KV cache and vector search.

### Prompt and Context Compression

- [LLMLingua](https://arxiv.org/abs/2310.05736): coarse-to-fine prompt compression.
- [LongLLMLingua](https://arxiv.org/abs/2310.06839): prompt compression for long-context scenarios.
- [LLMLingua-2](https://arxiv.org/abs/2403.12968): task-agnostic prompt compression via distilled token classification.
- [Selective Context](https://arxiv.org/abs/2310.06201): context pruning for cheaper inference.
- [xRAG](https://arxiv.org/abs/2405.13792): extreme RAG compression using retrieval embeddings as input features.

### Pruning and Structural Compression

- [SparseGPT](https://arxiv.org/abs/2301.00774): one-shot pruning of massive GPT models.
- [Wanda](https://arxiv.org/abs/2306.11695): simple activation-aware pruning.
- [LLM-Pruner](https://arxiv.org/abs/2305.11627): structural pruning with light recovery.
- [SliceGPT](https://arxiv.org/abs/2401.15024): removes rows/columns to create smaller dense models.

### Diffusion and Multimodal Compression

- [Token Merging](https://arxiv.org/abs/2210.09461): merge similar ViT tokens.
- [Token Merging for Stable Diffusion](https://arxiv.org/abs/2303.17604): token merging for faster image generation.
- [DeepCache](https://arxiv.org/abs/2312.00858): cache and reuse diffusion features across denoising steps.
- [Latent Consistency Models](https://arxiv.org/abs/2310.04378): few-step diffusion inference.
- [SDXL-Lightning](https://arxiv.org/abs/2402.13929): progressive adversarial distillation for few-step SDXL.
- [SVDQuant](https://arxiv.org/abs/2411.05007): 4-bit diffusion quantization with low-rank outlier absorption.

### Audio and Tokenized Signals

- [SoundStream](https://arxiv.org/abs/2107.03312): neural audio codec with residual vector quantization.
- [EnCodec](https://arxiv.org/abs/2210.13438): high-fidelity neural audio compression.
- [Descript Audio Codec / Improved RVQGAN](https://arxiv.org/abs/2306.06546): universal high-fidelity audio codec.
- [WavTokenizer](https://arxiv.org/abs/2408.16532): fewer acoustic tokens for audio language modeling.
- [TLDR](https://arxiv.org/abs/2606.09019): patch-level compression of audio tokens for AR TTS.
- [Generative Audio Compression](https://arxiv.org/abs/2602.00648): ultra-low bitrate audio using generative priors.

## What To Build From This

Strong project directions:

- KV cache compression benchmark for long-context inference.
- Prompt compression evaluator for RAG pipelines.
- Quantization comparison suite across GPTQ, AWQ, SmoothQuant, and QuaRot-style ideas.
- Token merging benchmark for image/audio/video transformers.
- Diffusion acceleration lab comparing DeepCache, LCM, token merging, and quantization.
- Audio-token compression benchmark for speech language models.
- Embedding compression evaluator for vector search recall vs memory.
- Compression-aware serving simulator that connects memory savings to concurrency and cost.

The highest-signal public projects combine:

- paper implementation or reproduction
- real workload
- profiler evidence
- quality metric
- cost/memory/latency metric
- clear failure cases

## Repository Topics

```text
ml-compression
model-compression
llm-compression
quantization
kv-cache
prompt-compression
token-compression
pruning
distillation
diffusion-models
audio-codecs
vector-search
ml-infra
mlsys
inference
```

## License

MIT.
