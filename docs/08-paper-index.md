# Paper Index

This index is organized by compression family. Dates are based on arXiv posting dates where available.

## LLM Quantization

| Paper | Year | Compression Target | Why It Matters |
| --- | ---: | --- | --- |
| [GPTQ](https://arxiv.org/abs/2210.17323) | 2022 | weights | one-shot second-order PTQ for GPT-scale models |
| [SmoothQuant](https://arxiv.org/abs/2211.10438) | 2022 | weights + activations | activation outlier smoothing for W8A8 |
| [AWQ](https://arxiv.org/abs/2306.00978) | 2023 | weights | activation-aware W4A16 deployment |
| [SpQR](https://arxiv.org/abs/2306.03078) | 2023 | weights + outliers | sparse-quantized near-lossless low-bit compression |
| [QuIP](https://arxiv.org/abs/2307.13304) | 2023 | weights | incoherence processing for 2-bit quantization |
| [OmniQuant](https://arxiv.org/abs/2308.13137) | 2023 | weights + activations | learned clipping and equivalent transforms |
| [AQLM](https://arxiv.org/abs/2401.06118) | 2024 | weights | additive quantization for 2-3 bit LLMs |
| [QuaRot](https://arxiv.org/abs/2404.00456) | 2024 | weights + activations + KV | rotation-based outlier removal |
| [BitNet](https://arxiv.org/abs/2310.11453) | 2023 | low-bit architecture | train 1-bit transformer-style models |
| [BitNet b1.58](https://arxiv.org/abs/2402.17764) | 2024 | low-bit architecture | ternary weight LLM scaling direction |

## KV Cache Compression

| Paper | Year | Method Type | Why It Matters |
| --- | ---: | --- | --- |
| [Scissorhands](https://arxiv.org/abs/2305.17118) | 2023 | KV eviction | persistence of token importance |
| [H2O](https://arxiv.org/abs/2306.14048) | 2023 | heavy-hitter retention | dynamic KV eviction for efficient generation |
| [StreamingLLM](https://arxiv.org/abs/2309.17453) | 2023 | sink + recent window | stable streaming beyond training context |
| [KIVI](https://arxiv.org/abs/2402.02750) | 2024 | 2-bit KV quantization | per-channel keys and per-token values |
| [SnapKV](https://arxiv.org/abs/2404.14469) | 2024 | prompt-aware KV selection | compress prompt KV using observation window |
| [PyramidKV](https://arxiv.org/abs/2406.02069) | 2024 | layer-wise cache budget | non-uniform KV allocation across layers |
| [InfiniGen](https://arxiv.org/abs/2406.19707) | 2024 | offload-aware KV fetch | prefetch only important KV entries |
| [FastCache](https://arxiv.org/abs/2503.08461) | 2025 | MLLM serving framework | batching and memory pool for KV compression overhead |
| [TurboQuant](https://arxiv.org/abs/2504.19874) | 2025 | vector quantization | near-optimal online vector quantization for KV/search |
| [eOptShrinkQ](https://arxiv.org/abs/2605.02905) | 2026 | low-rank + quantized residual | spectral denoising plus quantization for KV |
| [Block-Sphere Vector Quantization](https://arxiv.org/abs/2605.19972) | 2026 | vector quantization | spherical block quantization for embeddings and KV |

## Prompt, Context, and RAG Compression

| Paper | Year | Compression Target | Why It Matters |
| --- | ---: | --- | --- |
| [Gist Tokens](https://arxiv.org/abs/2304.08467) | 2023 | prompts into tokens | reusable compressed prompt representations |
| [ICAE](https://arxiv.org/abs/2307.06945) | 2023 | long context into memory slots | learned context compression |
| [RECOMP](https://arxiv.org/abs/2310.04408) | 2023 | retrieved documents | selective compression for RAG |
| [LLMLingua](https://arxiv.org/abs/2310.05736) | 2023 | prompts | coarse-to-fine prompt compression |
| [Selective Context](https://arxiv.org/abs/2310.06201) | 2023 | context | prune redundant context |
| [LongLLMLingua](https://arxiv.org/abs/2310.06839) | 2023 | long prompts | compression for long-context tasks |
| [LLMLingua-2](https://arxiv.org/abs/2403.12968) | 2024 | prompts | distilled token classifier for task-agnostic compression |
| [xRAG](https://arxiv.org/abs/2405.13792) | 2024 | retrieved text into embeddings | extreme RAG context compression |
| [AMR Concept Distillation for RAG](https://arxiv.org/abs/2405.03085) | 2024 | retrieved documents | concept-level context compression |
| [LLM as Token Compressor and Decompressor](https://arxiv.org/abs/2603.25340) | 2026 | text into latent Z-tokens | compressed latent language representation |

## Pruning and Structural Compression

| Paper | Year | Compression Target | Why It Matters |
| --- | ---: | --- | --- |
| [SparseGPT](https://arxiv.org/abs/2301.00774) | 2023 | weights | one-shot pruning for massive LLMs |
| [LLM-Pruner](https://arxiv.org/abs/2305.11627) | 2023 | structures | structural pruning with recovery |
| [Wanda](https://arxiv.org/abs/2306.11695) | 2023 | weights | simple activation-aware pruning |
| [SliceGPT](https://arxiv.org/abs/2401.15024) | 2024 | rows/columns/dimensions | dense smaller LLMs via slicing |
| [MobileLLM](https://arxiv.org/abs/2402.14905) | 2024 | architecture | efficient sub-billion model design |
| [TinyLlama](https://arxiv.org/abs/2401.02385) | 2024 | small model training | compact LLM baseline with modern recipe |

## Distillation

| Paper | Year | Target | Why It Matters |
| --- | ---: | --- | --- |
| [Progressive Distillation](https://arxiv.org/abs/2202.00512) | 2022 | diffusion steps | few-step diffusion sampling |
| [Consistency Models](https://arxiv.org/abs/2303.01469) | 2023 | diffusion generation | one-step/few-step generative models |
| [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301) | 2023 | reasoning/task behavior | rationales as supervision |
| [MiniLLM](https://arxiv.org/abs/2306.08543) | 2023 | generative LLM behavior | reverse-KL distillation for LLMs |
| [Latent Consistency Models](https://arxiv.org/abs/2310.04378) | 2023 | latent diffusion | practical few-step image generation |
| [LLM KD Survey](https://arxiv.org/abs/2402.13116) | 2024 | LLM distillation | broad map of LLM distillation |
| [SDXL-Lightning](https://arxiv.org/abs/2402.13929) | 2024 | SDXL generation | one-step/few-step SDXL distillation |

## Vision, Diffusion, and Token Compression

| Paper | Year | Target | Why It Matters |
| --- | ---: | --- | --- |
| [DynamicViT](https://arxiv.org/abs/2106.02034) | 2021 | visual tokens | dynamic token sparsification |
| [A-ViT](https://arxiv.org/abs/2112.07658) | 2021 | visual tokens | adaptive token halting |
| [Token Merging](https://arxiv.org/abs/2210.09461) | 2022 | transformer tokens | training-free token merging |
| [Q-Diffusion](https://arxiv.org/abs/2302.04304) | 2023 | diffusion weights | timestep-aware diffusion PTQ |
| [Token Merging for Stable Diffusion](https://arxiv.org/abs/2303.17604) | 2023 | diffusion tokens | fast Stable Diffusion token merging |
| [EfficientViT](https://arxiv.org/abs/2305.07027) | 2023 | vision architecture | memory-efficient ViT design |
| [PTQD](https://arxiv.org/abs/2305.10657) | 2023 | diffusion quantization | quantization noise correction |
| [DeepCache](https://arxiv.org/abs/2312.00858) | 2023 | diffusion features | cache features across denoising steps |
| [Importance-based Token Merging for Diffusion](https://arxiv.org/abs/2411.16720) | 2024 | diffusion tokens | preserve important tokens during merging |
| [SVDQuant](https://arxiv.org/abs/2411.05007) | 2024 | diffusion weights + activations | low-rank outlier absorption for 4-bit diffusion |

## Audio and Speech Compression

| Paper | Year | Target | Why It Matters |
| --- | ---: | --- | --- |
| [SoundStream](https://arxiv.org/abs/2107.03312) | 2021 | audio waveform | neural codec with RVQ |
| [EnCodec](https://arxiv.org/abs/2210.13438) | 2022 | audio waveform/tokens | high-fidelity neural audio codec |
| [VALL-E](https://arxiv.org/abs/2301.02111) | 2023 | codec-token TTS | codec language modeling for TTS |
| [Improved RVQGAN / DAC](https://arxiv.org/abs/2306.06546) | 2023 | audio codec | high-fidelity universal audio codec |
| [SpeechTokenizer](https://arxiv.org/abs/2308.16692) | 2023 | speech tokens | unified speech tokenizer for speech LMs |
| [VALL-E 2](https://arxiv.org/abs/2406.05370) | 2024 | codec-token TTS | grouped code modeling and robust sampling |
| [WavTokenizer](https://arxiv.org/abs/2408.16532) | 2024 | audio tokens | lower token-rate acoustic tokenizer |
| [ALMTokenizer](https://arxiv.org/abs/2504.10344) | 2025 | audio tokens | low-bitrate semantic-rich audio tokenizer |
| [HH-Codec](https://arxiv.org/abs/2507.18897) | 2025 | speech tokens | high-compression speech codec |
| [Generative Audio Compression](https://arxiv.org/abs/2602.00648) | 2026 | audio transmission | ultra-low bitrate generative reconstruction |
| [TLDR](https://arxiv.org/abs/2606.09019) | 2026 | AR TTS audio tokens | patch-level audio token compression |

## Embedding and Vector Compression

| Paper | Year | Target | Why It Matters |
| --- | ---: | --- | --- |
| [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147) | 2022 | embeddings | adaptive dimensionality embeddings |
| [Optimal Adaptive Vector Quantization](https://arxiv.org/abs/2402.03158) | 2024 | vectors | efficient adaptive vector quantization |
| [TurboQuant](https://arxiv.org/abs/2504.19874) | 2025 | vectors | online vector quantization for KV/search |
| [SMEC](https://arxiv.org/abs/2510.12474) | 2025 | retrieval embeddings | sequential Matryoshka embedding compression |
| [Block-Sphere Vector Quantization](https://arxiv.org/abs/2605.19972) | 2026 | vectors | spherical block quantization |

