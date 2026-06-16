# Multimodal, Diffusion, Audio, and Embedding Compression

Compression research outside text LLMs is extremely important because real ML products increasingly use images, video, audio, speech, retrieval embeddings, and multimodal models.

The common theme:

```text
natural signals are dense,
but ML systems want compact discrete or continuous representations.
```

## Vision Token Compression

Vision transformers process image patches as tokens. Many tokens are redundant.

### DynamicViT

Paper: [DynamicViT](https://arxiv.org/abs/2106.02034)

Core idea:

Learn to prune unimportant visual tokens progressively through the network.

Why it mattered:

- input-adaptive token sparsification
- real throughput improvement with small accuracy drop

### A-ViT

Paper: [A-ViT](https://arxiv.org/abs/2112.07658)

Core idea:

Use adaptive halting to stop processing redundant tokens.

Why it mattered:

- reduces computation without changing hardware
- early adaptive token compute work

### Token Merging

Paper: [Token Merging](https://arxiv.org/abs/2210.09461)

Core idea:

Merge similar tokens instead of dropping them.

Why it mattered:

- training-free speedup for existing ViTs
- works for image, video, and audio
- preserves information better than pruning in many cases

## Efficient Vision Architectures

### EfficientViT

Paper: [EfficientViT](https://arxiv.org/abs/2305.07027)

Core idea:

Vision transformer speed is often limited by memory-inefficient operations. EfficientViT designs blocks around memory efficiency and attention redundancy.

Why it matters:

- compression is not only fewer parameters
- memory-efficient architecture can outperform theoretically lighter models

## Diffusion Compression and Acceleration

Diffusion models are expensive because they repeatedly run denoising networks. Compression targets:

- number of denoising steps
- UNet/DiT weights
- activations
- tokens
- cached features
- attention computation

### Token Merging for Stable Diffusion

Paper: [Token Merging for Stable Diffusion](https://arxiv.org/abs/2303.17604)

Core idea:

Merge redundant tokens in Stable Diffusion to reduce transformer computation.

Why it mattered:

- training-free
- speed and memory improvements
- stacks with optimized attention

Risk:

- fine details can degrade
- aggressive merging may harm prompt adherence

### DeepCache

Paper: [DeepCache](https://arxiv.org/abs/2312.00858)

Core idea:

Adjacent denoising steps have temporal redundancy. Cache and reuse high-level features while cheaply updating lower-level features.

Why it mattered:

- training-free acceleration
- targets diffusion-specific redundancy over time

Risk:

- feature reuse can hurt quality for prompts requiring precise changes

### Q-Diffusion

Paper: [Q-Diffusion](https://arxiv.org/abs/2302.04304)

Core idea:

Diffusion quantization needs timestep-aware calibration because activation distributions change across denoising steps.

Why it mattered:

- showed ordinary PTQ is not enough for diffusion
- introduced diffusion-specific quantization thinking

### PTQD

Paper: [PTQD](https://arxiv.org/abs/2305.10657)

Core idea:

Model quantization noise through the denoising process and correct mean/variance issues.

Why it mattered:

- diffusion quantization must account for accumulated denoising error

### SVDQuant

Paper: [SVDQuant](https://arxiv.org/abs/2411.05007)

Core idea:

Absorb activation/weight outliers into a high-precision low-rank branch, quantize the rest to 4 bits, and fuse kernels to avoid overhead.

Why it mattered:

- strong 4-bit diffusion compression direction
- combines quantization, low-rank modeling, and systems co-design
- relevant for large image/video models like FLUX-style systems

### Latent Consistency Models

Paper: [Latent Consistency Models](https://arxiv.org/abs/2310.04378)

Core idea:

Distill latent diffusion into few-step generation.

Why it mattered:

- large latency reduction
- practical interactive image generation

### SDXL-Lightning

Paper: [SDXL-Lightning](https://arxiv.org/abs/2402.13929)

Core idea:

Progressive adversarial diffusion distillation for one-step/few-step SDXL.

Why it mattered:

- production-relevant few-step generation quality

## Audio Compression and Codec Tokens

Audio is naturally high-rate. Speech language models and audio LMs need compact tokens.

### SoundStream

Paper: [SoundStream](https://arxiv.org/abs/2107.03312)

Core idea:

End-to-end neural audio codec using residual vector quantization and adversarial/reconstruction losses.

Why it mattered:

- foundational neural codec
- variable bitrate via structured dropout
- real-time mobile viability

### EnCodec

Paper: [High Fidelity Neural Audio Compression](https://arxiv.org/abs/2210.13438)

Core idea:

Streaming neural audio codec with quantized latent space, adversarial training, and optional transformer compression of representation.

Why it mattered:

- widely used codec tokenizer for audio LMs
- strong speech/music/general audio quality
- influenced codec language model pipelines

### Descript Audio Codec / Improved RVQGAN

Paper: [High-Fidelity Audio Compression with Improved RVQGAN](https://arxiv.org/abs/2306.06546)

Core idea:

Universal high-fidelity audio codec using improved vector quantization and adversarial/reconstruction losses.

Why it mattered:

- strong open audio codec
- useful for music, speech, environmental audio

### SpeechTokenizer

Paper: [SpeechTokenizer](https://arxiv.org/abs/2308.16692)

Core idea:

Unifies semantic and acoustic speech tokens through RVQ layers for speech language models.

Why it mattered:

- speech tokens should be designed for language modeling, not only reconstruction

### WavTokenizer

Paper: [WavTokenizer](https://arxiv.org/abs/2408.16532)

Core idea:

Reduce audio token rate aggressively while preserving reconstruction and semantic usefulness.

Why it mattered:

- token count is a bottleneck for audio language models
- fewer tokens per second directly reduce transformer cost

### ALMTokenizer

Paper: [ALMTokenizer](https://arxiv.org/abs/2504.10344)

Core idea:

Use query-based compression and semantic priors to produce low-bitrate, semantically rich audio tokens.

Why it mattered:

- moves audio codec design toward language-model usefulness

### HH-Codec

Paper: [HH-Codec](https://arxiv.org/abs/2507.18897)

Core idea:

High-compression speech codec with very low token rate and single-quantizer inference.

Why it matters:

- speech-to-speech systems need simpler, lower-rate token streams

### TLDR

Paper: [TLDR](https://arxiv.org/abs/2606.09019)

Core idea:

Compress codec token sequences into patches for autoregressive TTS, model the shorter patch sequence globally, and reconstruct fine token detail locally.

Why it mattered:

- directly targets AR speech-token sequence length
- reduces KV cache by patching audio tokens
- practical idea for existing codec-based TTS backbones

### Generative Audio Compression

Paper: [High-Fidelity Generative Audio Compression at 0.275kbps](https://arxiv.org/abs/2602.00648)

Core idea:

Use semantic understanding and generative synthesis at the receiver to preserve perceived audio under extreme bitrate limits.

Why it mattered:

- shifts from waveform fidelity to generative reconstruction
- important for ultra-low-bandwidth communication and audio-language systems

Risk:

- generative reconstruction may hallucinate or alter details
- not suitable where exact waveform fidelity is required

## Audio Token Compression Lessons

Audio compression research teaches:

- reconstruction quality and language-model usefulness are different objectives
- token rate directly affects transformer cost
- semantic tokens and acoustic tokens serve different roles
- codec design controls downstream model efficiency
- extreme compression may require generative priors

## Embedding and Vector Compression

Vector embeddings power retrieval, recommendation, RAG, semantic search, clustering, and memory systems.

The bottlenecks:

- storage
- RAM
- index build time
- retrieval latency
- cache locality
- network transfer

### Matryoshka Representation Learning

Paper: [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147)

Core idea:

Train embeddings so prefixes of the vector are useful at multiple dimensionalities.

Why it mattered:

- adaptive embedding size
- smaller vectors for cheaper retrieval
- coarse-to-fine retrieval strategies

Use cases:

- vector DB tiering
- mobile embeddings
- reranking pipelines

### TurboQuant

Paper: [TurboQuant](https://arxiv.org/abs/2504.19874)

Core idea:

Online vector quantization with near-optimal distortion, useful for KV cache and nearest-neighbor search.

Why it mattered:

- connects vector search and LLM KV cache compression
- strong theory and broad systems applicability

### SMEC

Paper: [SMEC](https://arxiv.org/abs/2510.12474)

Core idea:

Improves Matryoshka-style embedding compression for retrieval through sequential training and adaptive dimension selection.

Why it matters:

- retrieval embedding compression remains active research
- adaptive dimension selection can make retrieval systems cheaper

### Block-Sphere Quantization

Paper: [Block-Sphere Vector Quantization](https://arxiv.org/abs/2605.19972)

Core idea:

After random rotation, quantize blocks on a sphere rather than only coordinates, preserving geometry more faithfully.

Why it matters:

- very recent vector quantization direction
- relevant to embeddings and long-context KV compression

## Application Map

| Application | Compression Methods To Study |
| --- | --- |
| image generation | LCM, SDXL-Lightning, DeepCache, ToMeSD, SVDQuant |
| video generation | token merging, feature caching, diffusion distillation, quantization |
| ASR/TTS | neural codecs, WavTokenizer, TLDR, grouped codec modeling |
| voice agents | audio token compression, KV cache compression, prompt compression |
| RAG | LLMLingua, RECOMP, xRAG, embedding compression |
| vector DB | Matryoshka, product quantization, TurboQuant, BlockQuant |
| mobile AI | AWQ, BitNet, MobileLLM, distillation, neural codecs |
| multimodal LLMs | token pruning, KV cache compression, quantization, modality bridges |

## Strong Project Idea

Build a multimodal compression benchmark:

```text
tracks:
  image generation: latency/quality
  audio tokenization: token rate/intelligibility
  embedding retrieval: recall/memory

methods:
  token merging
  quantization
  caching
  distillation
  codec/token reduction

metrics:
  latency
  memory
  quality
  recall
  bitrate/token rate
  cost
```

This would show compression skill beyond LLM-only work.

