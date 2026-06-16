# Reading Plan

This plan turns the guide into a study program.

## Week 1: Compression Mental Model

Read:

- Compression Taxonomy
- GPTQ
- SmoothQuant
- AWQ

Write notes answering:

- What object is compressed?
- What system bottleneck is targeted?
- What quality metric is used?
- What hardware assumption is made?

Build:

- a table comparing FP16, 8-bit, 4-bit, and 2-bit model memory
- a small script estimating weight memory for common model sizes

## Week 2: LLM Quantization Deep Dive

Read:

- SpQR
- OmniQuant
- QuIP
- AQLM
- QuaRot

Focus:

- outliers
- rotations
- additive/codebook quantization
- activation quantization
- full-stack quantization

Build:

- reproduce or summarize one quantization method on a small model
- measure memory, latency, and quality

## Week 3: KV Cache Compression

Read:

- Scissorhands
- H2O
- StreamingLLM
- KIVI
- SnapKV
- PyramidKV
- TurboQuant

Focus:

- cache eviction vs quantization
- prompt KV vs generated KV
- layer-wise budgets
- attention sinks
- vector quantization

Build:

- KV cache memory calculator
- long-context benchmark plan

## Week 4: Prompt and RAG Compression

Read:

- LLMLingua
- LongLLMLingua
- LLMLingua-2
- Selective Context
- RECOMP
- xRAG

Focus:

- token removal vs summarization vs learned memory
- faithfulness risk
- RAG answer quality
- citation preservation

Build:

- prompt compression evaluator for 50-100 QA examples
- compare answer quality vs token savings

## Week 5: Pruning and Structural Compression

Read:

- SparseGPT
- Wanda
- LLM-Pruner
- SliceGPT
- MobileLLM

Focus:

- unstructured vs structured pruning
- dense smaller models
- sparse kernel reality
- architecture as compression

Build:

- pruning-vs-quantization comparison notes
- explain where each method produces real speedups

## Week 6: Distillation

Read:

- Distilling Step-by-Step
- MiniLLM
- LLM KD Survey
- Progressive Distillation
- Consistency Models
- Latent Consistency Models
- SDXL-Lightning

Focus:

- behavior compression
- task specificity
- teacher-generated data
- diffusion step reduction

Build:

- teacher-student compression design for one workflow
- estimate cost to generate training data and savings at inference

## Week 7: Diffusion and Vision Compression

Read:

- Token Merging
- Token Merging for Stable Diffusion
- DeepCache
- Q-Diffusion
- PTQD
- SVDQuant
- EfficientViT

Focus:

- token redundancy
- temporal redundancy in denoising
- timestep-aware calibration
- low-rank outlier handling

Build:

- image generation compression benchmark design
- include quality and latency metrics

## Week 8: Audio and Embedding Compression

Read:

- SoundStream
- EnCodec
- DAC
- SpeechTokenizer
- WavTokenizer
- TLDR
- Generative Audio Compression
- Matryoshka Representation Learning
- TurboQuant

Focus:

- discrete tokens for continuous signals
- token rate vs semantic information
- retrieval recall vs vector size
- generative reconstruction

Build:

- audio-token or embedding-compression project proposal

## Final Capstone

Pick one:

1. KV cache compression benchmark.
2. Prompt compression for RAG.
3. Diffusion acceleration comparison.
4. Audio-token compression benchmark.
5. Embedding compression for vector search.
6. Quantization deployment study.

Deliver:

- README
- reproducible benchmark
- paper summaries
- metrics
- charts
- limitations

## How To Read Each Paper

Use this template:

```text
Paper:
Year:
Compression object:
Method:
Quality metric:
Resource metric:
Hardware/backend:
Main result:
Failure mode:
Production relevance:
Follow-up project idea:
```

## Signs A Paper Is Production-Relevant

- reports wall-clock latency, not only FLOPs
- reports memory under realistic sequence lengths/batches
- has kernels or serving integration
- includes quality metrics beyond perplexity
- compares against strong baselines
- discusses overhead of compression/decompression
- releases code
- includes failure cases

## Signs To Be Skeptical

- only reports compression ratio
- no latency or memory measurement
- no hardware details
- no downstream quality metric
- synthetic-only workload
- ignores batch size and sequence length
- ignores decompression overhead
- compares against weak baselines

