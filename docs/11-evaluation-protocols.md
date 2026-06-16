# Evaluation Protocols

Compression research is only useful if evaluation connects resource savings to quality. This file gives concrete protocols for different compression families.

## Universal Reporting Standard

Every compression experiment should report:

```text
method:
baseline:
model:
dataset/task:
hardware:
software/backend:
compression target:
compression ratio:
memory before/after:
latency before/after:
throughput before/after:
quality before/after:
calibration data:
runtime overhead:
failure cases:
```

Do not report compression ratio alone.

## Protocol 1: LLM Weight Quantization

Use for:

- GPTQ
- AWQ
- SmoothQuant
- OmniQuant
- AQLM
- QuaRot

### Workload Matrix

Test at least:

| Dimension | Values |
| --- | --- |
| prompt length | 128, 1024, 4096 |
| output length | 64, 256 |
| batch size | 1, 4, 16 if memory allows |
| dtype baseline | BF16 or FP16 |
| quant setting | W8A8, W4A16, W4A4, W3/W2 if applicable |

### Quality Metrics

Minimum:

- perplexity on a held-out corpus
- 3-5 downstream tasks
- instruction-following regression set

Better:

- code
- math
- long-context QA
- safety/refusal behavior
- domain-specific eval

### Systems Metrics

Measure separately:

- model load time
- peak model memory
- prefill latency
- decode latency
- tokens/sec
- max batch size
- GPU memory bandwidth if available

### Required Ablations

- calibration set size
- calibration domain
- group size
- bitwidth
- per-channel vs per-group
- with/without outlier handling

### Failure Analysis

Look for:

- repeated tokens
- formatting drift
- math/code degradation
- instruction-following regressions
- long-context failures
- calibration overfit

## Protocol 2: KV Cache Compression

Use for:

- H2O
- StreamingLLM
- KIVI
- SnapKV
- PyramidKV
- TurboQuant

### Workload Matrix

| Dimension | Values |
| --- | --- |
| context length | 4K, 16K, 32K, 64K if possible |
| output length | 128, 512, 2048 |
| concurrency | 1, 8, 32, max feasible |
| task type | needle retrieval, QA, summarization, chat |
| cache budget | 5%, 10%, 20%, 50%, 100% |

### Quality Metrics

- Needle-in-a-Haystack retrieval
- LongBench/RULER-style tasks
- exact match for QA
- summary factuality
- multi-hop consistency
- degradation over long chat turns

### Systems Metrics

- KV memory per request
- peak memory under concurrency
- TTFT
- inter-token latency
- total tokens/sec
- max concurrent sequences
- cache eviction/quantization overhead
- cache fragmentation if visible

### Required Ablations

- recent-window size
- sink-token count
- heavy-hitter ratio
- quant bitwidth
- key/value quantization granularity
- layer-wise cache budgets
- prompt length vs output length

### Failure Analysis

Create adversarial tests:

- relevant fact appears once in the middle
- multiple needles
- old instruction conflicts with recent instruction
- tables and numbers
- source citation requirement

## Protocol 3: Prompt and RAG Compression

Use for:

- LLMLingua
- LongLLMLingua
- LLMLingua-2
- Selective Context
- RECOMP
- xRAG

### Workload Matrix

| Dimension | Values |
| --- | --- |
| compression ratio | 2x, 4x, 8x, 16x |
| documents | short, medium, long |
| evidence position | beginning, middle, end |
| retrieval quality | clean, noisy, irrelevant |
| task | QA, summarization, extraction, citation |

### Quality Metrics

- exact match / F1
- faithfulness
- citation correctness
- evidence recall
- hallucination rate
- answer completeness

### Systems Metrics

- compressor latency
- prompt tokens saved
- end-to-end latency
- LLM API cost
- prefill latency
- compression overhead vs savings

### Required Ablations

- extractive vs abstractive compression
- smaller vs larger compressor
- compression before vs after retrieval
- top-k retrieval size
- query-aware vs query-agnostic compression

### Failure Analysis

Track:

- deleted numbers
- deleted names
- deleted negation
- paraphrase changed meaning
- citation no longer supported
- model answers from parametric memory instead of evidence

## Protocol 4: Pruning and Structural Compression

Use for:

- SparseGPT
- Wanda
- LLM-Pruner
- SliceGPT
- token pruning

### Workload Matrix

| Dimension | Values |
| --- | --- |
| sparsity | 10%, 25%, 50%, 60% |
| structure | unstructured, semi-structured, structured |
| recovery | none, LoRA, fine-tune |
| hardware | sparse-capable vs dense baseline |

### Quality Metrics

- perplexity
- classification/generation tasks
- domain-specific regression set
- robustness to long prompts

### Systems Metrics

- actual model size
- dense-equivalent FLOPs
- real latency
- throughput
- memory
- sparse kernel utilization

### Required Ablations

- magnitude pruning
- activation-aware pruning
- second-order pruning
- structured vs unstructured
- with/without recovery tuning

### Failure Analysis

Look for:

- speedup not matching sparsity
- sparse format overhead
- degraded rare knowledge
- degraded instruction following
- layer sensitivity

## Protocol 5: Diffusion Compression

Use for:

- LCM
- SDXL-Lightning
- DeepCache
- Token Merging for Stable Diffusion
- Q-Diffusion
- PTQD
- SVDQuant

### Workload Matrix

| Dimension | Values |
| --- | --- |
| resolution | 512, 768, 1024 |
| steps | 1, 2, 4, 8, 20, baseline |
| prompt type | simple, detailed, text-heavy, style-heavy |
| seed count | at least 50 for quantitative runs |
| method strength | cache interval, merge ratio, bitwidth |

### Quality Metrics

- CLIP score
- FID if dataset-based
- aesthetic score if used carefully
- prompt adherence
- human preference
- artifact rate
- diversity

### Systems Metrics

- time per image
- peak VRAM
- images/sec
- compile/load time
- memory bandwidth if available

### Required Ablations

- step count
- quant bitwidth
- token merge ratio
- cache reuse frequency
- guidance scale
- resolution

### Failure Analysis

Look for:

- hands/text artifacts
- missing prompt objects
- style collapse
- diversity loss
- repeated compositions
- small detail loss

## Protocol 6: Audio Token and Codec Compression

Use for:

- SoundStream
- EnCodec
- DAC
- SpeechTokenizer
- WavTokenizer
- ALMTokenizer
- HH-Codec
- TLDR
- GAC

### Workload Matrix

| Dimension | Values |
| --- | --- |
| domain | clean speech, noisy speech, music, environmental audio |
| sample rate | 16k, 24k, 44.1k if relevant |
| bitrate/token rate | multiple levels |
| duration | short clips, long clips |
| downstream task | reconstruction, ASR, TTS, voice conversion |

### Quality Metrics

- ASR WER
- speaker similarity
- MOS or MUSHRA if possible
- STOI/PESQ where appropriate
- UTMOS or other proxy
- downstream TTS naturalness
- semantic preservation

### Systems Metrics

- bitrate
- tokens/sec
- encode latency
- decode latency
- real-time factor
- memory
- transformer sequence length

### Required Ablations

- quantizer count
- token rate
- bitrate
- semantic vs acoustic layers
- patch size
- speaker conditioning

### Failure Analysis

Listen for:

- phoneme deletion
- speaker drift
- prosody flattening
- music timbre loss
- noise hallucination
- temporal artifacts

## Protocol 7: Embedding Compression

Use for:

- Matryoshka embeddings
- product quantization
- TurboQuant
- BlockQuant
- binary embeddings

### Workload Matrix

| Dimension | Values |
| --- | --- |
| dimensions | 32, 64, 128, 256, 512, full |
| quant bits | 1, 2, 4, 8 |
| corpus size | 100K, 1M, larger if possible |
| task | semantic search, RAG, recommendation |

### Quality Metrics

- recall@k
- MRR
- NDCG
- downstream answer quality
- reranker recovery

### Systems Metrics

- index size
- memory residency
- build time
- query latency
- QPS
- cache hit rate

### Required Ablations

- dimension truncation
- scalar quantization
- product quantization
- learned embeddings
- reranking depth

### Failure Analysis

Look for:

- rare entity retrieval loss
- semantic drift
- degradation in tail queries
- lower recall hidden by reranker

## Compression Result Card

Use this exact structure in public reports:

```text
Compression target:
Method:
Baseline:
Compressed setting:
Compression ratio:
Quality delta:
Latency delta:
Memory delta:
Throughput delta:
Overhead:
Best-case workload:
Worst-case workload:
Recommendation:
```

