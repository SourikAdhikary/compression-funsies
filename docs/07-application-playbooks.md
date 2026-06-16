# Application Playbooks

This section converts research families into practical project and product directions.

## Playbook 1: LLM Local Inference

Goal:

Run a useful LLM on limited hardware.

Start with:

- AWQ
- GPTQ
- AQLM for extreme compression
- BitNet-style models if choosing an architecture from scratch

Measure:

- memory footprint
- load time
- tokens/sec
- prefill latency
- decode latency
- perplexity
- instruction-following benchmark
- long-context degradation

Common mistake:

Assuming 4-bit model size means 4x faster inference. Low-bit speed depends on kernels and whether the workload is weight-bandwidth-bound.

## Playbook 2: High-Concurrency LLM Serving

Goal:

Serve many users per accelerator.

Start with:

- weight quantization for model memory
- KV cache compression for concurrency
- paged KV cache management
- batching policy

Relevant papers:

- KIVI
- H2O
- SnapKV
- PyramidKV
- TurboQuant
- StreamingLLM

Measure:

- max concurrent requests
- TTFT
- inter-token latency
- total tokens/sec
- KV memory per request
- p95 latency
- quality on long context tasks

Common mistake:

Only measuring a single request. KV compression is most valuable under concurrency and long context.

## Playbook 3: RAG Cost Reduction

Goal:

Reduce tokens sent to the generator while preserving answer quality.

Start with:

- retrieval filtering
- RECOMP-style document compression
- LLMLingua / LongLLMLingua
- Selective Context
- xRAG for more experimental work
- embedding compression for vector DB scale

Measure:

- answer exact match or task score
- faithfulness
- citation correctness
- prompt tokens
- prefill latency
- cost per query
- retrieval recall

Common mistake:

Compressing context by summarization but losing exact facts, numbers, names, or citations.

## Playbook 4: Long-Context Agents

Goal:

Keep useful memory across long interactions.

Start with:

- prompt compression for old conversation
- memory summarization
- StreamingLLM for sink/recent cache behavior
- KV cache compression
- retrieval memory
- learned memory tokens for research

Measure:

- long-horizon task success
- recall of old facts
- hallucination rate
- context length
- memory cost
- latency over time

Common mistake:

Using summarization as memory without testing whether specific facts survive.

## Playbook 5: Image Generation Latency

Goal:

Make diffusion generation faster or cheaper.

Start with:

- Latent Consistency Models
- SDXL-Lightning
- DeepCache
- Token Merging for Stable Diffusion
- SVDQuant

Measure:

- time per image
- VRAM
- CLIP score or task-specific metric
- FID if possible
- human preference
- prompt adherence
- diversity

Common mistake:

Only showing cherry-picked images. Need grids, seeds, and failure cases.

## Playbook 6: Audio and Speech Systems

Goal:

Reduce token rate or bitrate while preserving intelligibility, speaker identity, and naturalness.

Start with:

- SoundStream
- EnCodec
- DAC
- SpeechTokenizer
- WavTokenizer
- TLDR
- Generative Audio Compression

Measure:

- tokens/sec
- bitrate
- ASR WER
- speaker similarity
- MOS or listening ratings
- latency
- real-time factor
- downstream TTS/ASR quality

Common mistake:

Evaluating only waveform reconstruction when the downstream use is language modeling or voice agents.

## Playbook 7: Vector Search and Embedding Stores

Goal:

Reduce storage and memory for embeddings without losing retrieval quality.

Start with:

- product quantization
- Matryoshka embeddings
- TurboQuant
- Block-Sphere Quantization
- binary or low-dimensional embeddings

Measure:

- recall@k
- MRR/NDCG
- index size
- query latency
- build time
- memory residency
- reranker impact

Common mistake:

Optimizing vector recall without measuring final RAG answer quality.

## Playbook 8: Edge and Mobile AI

Goal:

Run useful models locally under memory, power, and latency constraints.

Start with:

- AWQ
- MobileLLM
- BitNet / low-bit architectures
- small-model distillation
- neural codecs for audio
- prompt compression

Measure:

- memory
- battery/power proxy
- cold start
- p95 latency
- offline quality
- privacy properties

Common mistake:

Choosing a compressed model that fits memory but fails latency because kernels are unsupported on the target device.

## Playbook 9: Compression-Aware Benchmarking

Every compression project should report:

```text
baseline:
  uncompressed model/system

compression:
  method and ratio

resource metrics:
  memory
  latency
  throughput
  cost
  energy if possible

quality metrics:
  task score
  generation quality
  retrieval recall
  human eval if needed

systems metrics:
  batch size
  sequence length
  hardware
  kernels/backend
  concurrency
```

## Playbook 10: Choosing A Research Project

High-signal public projects:

1. KV cache compression benchmark across long-context tasks.
2. Prompt compression for RAG with faithfulness/citation checks.
3. Diffusion compression lab comparing LCM, DeepCache, token merging, and quantization.
4. Audio token compression benchmark for voice agents.
5. Embedding compression evaluator for vector DBs.
6. Quantization deployment study: memory win vs actual latency win.
7. Compression-aware serving simulator connecting KV memory to concurrency and cost.
8. Small-model distillation pipeline for one real business workflow.

The best project format:

```text
I read paper X.
I reproduced its core idea on workload Y.
I measured quality, memory, and latency.
I found it works in cases A/B and fails in cases C/D.
Here is what a production engineer should take away.
```

