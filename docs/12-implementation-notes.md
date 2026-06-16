# Implementation Notes

This file turns paper ideas into engineering tasks. It focuses on what usually goes wrong when moving from paper to code.

## Implementation Reality Check

A compression method has three separate layers:

```text
algorithm:
  what mathematical approximation is used?

format:
  how is the compressed object stored?

kernel/runtime:
  does the system actually execute faster or fit more work?
```

Many papers prove the algorithm and report compression ratio. Production systems care about all three.

## Weight Quantization Implementation

### Key Engineering Choices

- symmetric vs asymmetric quantization
- per-tensor vs per-channel vs per-group
- group size
- calibration set
- clipping
- outlier handling
- packing format
- dequantization strategy
- fused matmul/dequant kernels

### Common Bugs

- measuring quantized model with slow unfused dequantization
- comparing against poorly optimized FP16 baseline
- ignoring tokenizer/prompt differences
- using calibration data from the test set
- not separating prefill and decode
- reporting memory of checkpoint file but not runtime memory

### Minimal Implementation Plan

```text
1. Load FP16/BF16 model.
2. Capture calibration activations.
3. Quantize layer by layer.
4. Save compressed format.
5. Load with quantized kernels.
6. Run correctness/perplexity checks.
7. Benchmark prefill and decode separately.
8. Sweep batch size and sequence length.
```

### What To Profile

- matmul kernel time
- dequantization overhead
- memory bandwidth
- kernel launch count
- CPU overhead during generation
- model loading and conversion time

## KV Cache Compression Implementation

### Cache Layout Matters

KV cache compression is not only an algorithm. The cache layout decides whether memory access is efficient.

Important decisions:

- contiguous vs paged blocks
- block size
- per-layer allocation
- per-head allocation
- quantized storage format
- dequantization location
- eviction update cost
- integration with scheduler

### Eviction vs Quantization

Eviction:

- stores fewer tokens
- risks dropping evidence
- changes attention context

Quantization:

- stores all or most tokens with fewer bits
- risks numerical distortion
- needs efficient low-bit attention kernels

Hybrid:

- keep important tokens
- quantize retained tokens
- possibly offload cold tokens

### Minimal KV Benchmark

```text
baseline:
  full KV, FP16/BF16

variants:
  recent window
  sink + recent
  heavy hitter + recent
  quantized KV
  layer-wise budget

tasks:
  needle retrieval
  long QA
  multi-turn chat recall

metrics:
  KV memory
  TTFT
  inter-token latency
  exact match
  max concurrency
```

### Common Bugs

- only testing batch size 1
- only testing short contexts
- not measuring cache update overhead
- using tasks that do not require long-context recall
- not checking generated answer correctness
- ignoring scheduler interaction

## Prompt Compression Implementation

### Compression Placement

Prompt compression can happen:

- before retrieval
- after retrieval
- per chunk
- after reranking
- on conversation history
- on tool outputs
- on system/developer instructions, rarely and carefully

Usually:

```text
compress retrieved/contextual content,
not safety-critical instructions.
```

### Extractive vs Abstractive

Extractive:

- preserves exact text
- easier citation
- may be less compact

Abstractive:

- more compact
- can synthesize across chunks
- can hallucinate or distort

### Minimal RAG Compression Harness

```text
for each query:
  retrieve top-k chunks
  run compressor
  generate answer
  grade answer
  check citations
  record token count and latency
```

### Common Bugs

- evaluating only answer quality, not citation support
- using a judge that sees full context
- compressing away negations or numbers
- not charging compressor latency
- allowing compressor to leak answer labels

## Token Merging Implementation

### Where To Merge

Vision/diffusion transformers:

- after early layers
- periodically across blocks
- avoid merging special/class tokens
- use similarity matching

Audio/video:

- preserve temporal anchors
- avoid merging across hard boundaries
- consider semantic vs acoustic tokens

### Merge vs Prune

Pruning drops tokens.

Merging combines tokens and preserves some information.

Merging is often safer when redundancy is high but exact local detail still matters.

### Common Bugs

- only measuring FLOPs, not wall time
- merge bookkeeping overhead cancels savings
- aggressive merging hurts small details
- visual examples are cherry-picked
- no seed sweep

## Diffusion Compression Implementation

### What Can Be Compressed

- number of denoising steps
- denoiser weights
- denoiser activations
- attention tokens
- cached features
- VAE decode
- text encoder outputs

### Common Interactions

Methods stack, but not always linearly:

```text
LCM + token merging
DeepCache + efficient attention
SVDQuant + LoRA
few-step model + lower resolution
```

Always test combinations. One optimization can reduce the opportunity for another.

### Common Bugs

- comparing different samplers unfairly
- changing guidance scale accidentally
- judging only one seed
- ignoring prompt adherence
- ignoring VAE time
- ignoring compile time

## Audio Codec Implementation

### Codec Metrics Are Not Enough

For speech/audio ML, reconstruction metrics are insufficient.

Need:

- ASR WER
- speaker similarity
- subjective listening
- downstream model performance
- token rate
- real-time factor

### Tokenizer Design Questions

- semantic tokens or acoustic tokens?
- how many quantizers?
- how many tokens per second?
- streamable or offline?
- reconstruction-first or LM-first?
- does tokenization preserve speaker/prosody?

### Common Bugs

- using only clean speech
- ignoring noisy speech
- not testing long clips
- only measuring codec reconstruction
- not measuring downstream TTS/ASR
- ignoring encode latency

## Embedding Compression Implementation

### Retrieval Stack Interaction

Embedding compression interacts with:

- ANN index
- reranker
- chunking
- metadata filters
- query distribution
- cache

Compression may lower recall@k but final answer quality can remain stable if reranking recovers. Or recall may look fine while rare-entity answers fail.

### Minimal Benchmark

```text
corpus:
  at least 100K docs/chunks

queries:
  head queries
  tail queries
  rare entities
  numeric queries

variants:
  full embedding
  truncated embedding
  scalar quantization
  PQ
  binary

metrics:
  recall@k
  MRR
  query latency
  memory
  downstream answer quality
```

## Production Decision Tree

```text
Does the model fit?
  no -> weight quantization, pruning, smaller model
  yes -> continue

Is decode concurrency memory-limited?
  yes -> KV cache compression
  no -> continue

Is prefill expensive?
  yes -> prompt/context/token compression
  no -> continue

Is generation iterative and slow?
  yes -> step distillation, caching, token merging
  no -> continue

Is retrieval storage expensive?
  yes -> embedding compression
  no -> continue

Is task narrow and repeated?
  yes -> distillation/small model
```

## Implementation Checklist

- [ ] Define exact bottleneck.
- [ ] Pick compression target.
- [ ] Choose baseline.
- [ ] Verify quality metric.
- [ ] Implement compression.
- [ ] Measure compression overhead.
- [ ] Measure resource savings.
- [ ] Measure quality loss.
- [ ] Sweep workload shapes.
- [ ] Document failure cases.

