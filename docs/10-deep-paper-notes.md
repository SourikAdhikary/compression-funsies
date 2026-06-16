# Deep Paper Notes

This file gives more detailed paper cards than the high-level survey. Use it when deciding what to implement, reproduce, or use in a project.

Each card follows this structure:

```text
Problem:
Method:
Why it works:
What it buys:
What it costs:
Where it fails:
How to reproduce:
Production relevance:
```

## LLM Quantization Papers

### GPTQ

Paper: [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323)

Problem:

Large transformer weights dominate memory footprint and make inference require expensive hardware. Simple round-to-nearest low-bit quantization damages quality because errors compound through layers.

Method:

GPTQ quantizes weights one layer at a time using an approximate second-order objective. It uses calibration activations to estimate how weight rounding affects layer outputs, then chooses quantized values that minimize reconstruction error under a Hessian-like approximation.

Why it works:

Not all weight errors matter equally. Errors along sensitive input directions hurt more. GPTQ uses input statistics to allocate quantization error more intelligently than naive rounding.

What it buys:

- 3-4 bit weight compression
- much lower model memory
- practical local inference for larger models
- a strong baseline for post-training quantization

What it costs:

- calibration pass
- quantization preprocessing
- specialized kernels for real speedups
- possible quality loss on sensitive tasks

Where it fails:

- extreme 2-bit settings
- models/tasks sensitive to small logit shifts
- serving setups where KV cache, not weights, dominates
- hardware without efficient low-bit matmul/dequantization

How to reproduce:

1. Pick a 1B-7B open model.
2. Collect a calibration set of representative text.
3. Quantize to 4-bit and 3-bit.
4. Measure perplexity, task accuracy, load time, memory, prefill latency, and decode latency.
5. Compare against FP16/BF16 and AWQ.

Production relevance:

High. GPTQ-style quantization remains a standard reference point for memory-constrained LLM deployment.

### SmoothQuant

Paper: [SmoothQuant](https://arxiv.org/abs/2211.10438)

Problem:

Weight-only quantization leaves activation bandwidth and compute mostly untouched. But activations are difficult to quantize because LLMs have large activation outliers.

Method:

SmoothQuant applies a mathematically equivalent scaling transformation. It scales down activation outliers and scales weights up correspondingly, shifting quantization difficulty from activations to weights.

Why it works:

Weights are static and easier to calibrate. Activations are dynamic and outlier-heavy. Moving outlier burden into weights makes W8A8 quantization practical.

What it buys:

- INT8 weights and activations
- better hardware utilization when INT8 kernels exist
- lower activation bandwidth
- more complete inference compression than weight-only methods

What it costs:

- calibration
- choosing smoothing strength
- INT8 kernel support
- possible degradation if activation distribution shifts

Where it fails:

- very low bit settings
- workloads with poor INT8 kernel availability
- models whose outlier behavior differs from calibration

How to reproduce:

1. Choose a model and calibration corpus.
2. Quantize with W8A8.
3. Sweep smoothing alpha.
4. Compare activation histograms before and after smoothing.
5. Measure layer output error and end-task metrics.

Production relevance:

High for serving systems with strong INT8 support.

### AWQ

Paper: [AWQ: Activation-aware Weight Quantization](https://arxiv.org/abs/2306.00978)

Problem:

Low-bit weight quantization damages a small number of important channels. Mixed precision can protect them, but mixed precision is often hardware-unfriendly.

Method:

AWQ uses activation statistics to identify salient channels. It scales those channels to reduce quantization error while keeping a hardware-friendly weight-only format.

Why it works:

Activation magnitude reveals which weight channels matter most for actual inputs. Protecting a small set of salient channels preserves quality disproportionately well.

What it buys:

- practical 4-bit weight-only inference
- good generalization to instruction-tuned and multimodal models
- strong on-device relevance

What it costs:

- calibration activations
- scaling search
- reliance on W4A16 kernels for speed

Where it fails:

- if task distribution differs strongly from calibration
- if activation quantization is required
- if serving is KV-cache-bound

How to reproduce:

1. Quantize model using AWQ.
2. Compare calibration domains: generic text, code, math, chat.
3. Measure whether domain-specific calibration helps or overfits.
4. Evaluate memory and latency across batch sizes.

Production relevance:

Very high. AWQ-style quantization is one of the most practical deployment families.

### SpQR

Paper: [SpQR](https://arxiv.org/abs/2306.03078)

Problem:

Uniformly quantizing all weights to 3-4 bits loses quality because outlier weights create large reconstruction errors.

Method:

SpQR separates outlier weights into a sparse high-precision representation and quantizes the remaining dense weights.

Why it works:

Most weights are easy to quantize. A small number of outliers are responsible for a large fraction of error. Isolating them avoids forcing the whole matrix into a worse quantization regime.

What it buys:

- near-lossless compression at low bitwidths
- better quality for smaller models where quantization is harder
- conceptual bridge between quantization and sparsity

What it costs:

- sparse side structure
- more complex kernels and memory layout
- possible runtime overhead

Where it fails:

- when sparse outlier handling overhead exceeds savings
- hardware without efficient sparse-plus-quantized kernels

How to reproduce:

1. Quantize with and without outlier isolation.
2. Sweep outlier budget.
3. Measure reconstruction error by layer.
4. Measure runtime overhead of sparse outlier path.

Production relevance:

Medium to high. Very useful conceptually; production value depends on implementation.

### OmniQuant

Paper: [OmniQuant](https://arxiv.org/abs/2308.13137)

Problem:

Hand-designed clipping and transformation parameters are brittle, especially for very low-bit weight-activation quantization.

Method:

OmniQuant makes clipping and equivalent transformation parameters learnable and optimizes them with block-wise reconstruction.

Why it works:

Quantization error is not uniform across layers or tensors. Small learned calibration can find better quantization parameters than fixed heuristics without full retraining.

What it buys:

- strong PTQ quality across W4A4, W6A6, W4A16, W3A16, W2A16
- better low-bit behavior than simple calibration

What it costs:

- more expensive quantization pipeline
- calibration optimization time
- deployment still needs low-bit kernels

Where it fails:

- production teams needing very simple turn-key quantization
- cases where calibration data is unavailable

How to reproduce:

1. Select a small model.
2. Run W4A16 and W4A4 settings.
3. Compare learned clipping vs fixed clipping.
4. Evaluate calibration cost vs quality improvement.

Production relevance:

Medium. Strong for research and aggressive compression; production adoption depends on pipeline complexity.

### QuIP

Paper: [QuIP: 2-Bit Quantization of Large Language Models With Guarantees](https://arxiv.org/abs/2307.13304)

Problem:

At 2 bits, ordinary quantization breaks because weight and Hessian structures align with coordinate axes in harmful ways.

Method:

QuIP uses incoherence processing through random orthogonal transformations plus adaptive rounding.

Why it works:

Quantization works better when important directions are spread evenly across coordinates. Orthogonal rotations make weights and sensitivity directions more quantization-friendly.

What it buys:

- viable 2-bit quantization direction
- theoretical framing for LLM quantization
- influence on rotation-based compression methods

What it costs:

- more mathematical and implementation complexity
- transform overhead or integration complexity

Where it fails:

- deployment simplicity
- workloads where 2-bit quality is not acceptable

How to reproduce:

1. Implement or use QuIP on a small model.
2. Compare 2-bit against GPTQ/AQLM.
3. Report layer-wise error and downstream quality.
4. Analyze whether rotation overhead appears at runtime.

Production relevance:

Medium. Important research direction; extreme low-bit production still needs careful validation.

### AQLM

Paper: [Extreme Compression of Large Language Models via Additive Quantization](https://arxiv.org/abs/2401.06118)

Problem:

Scalar quantization struggles in the 2-3 bit regime.

Method:

AQLM represents weight blocks using additive combinations of learned codebook entries.

Why it works:

Multiple codebooks can approximate high-dimensional weight blocks better than independent scalar bins at the same bit budget.

What it buys:

- strong accuracy-size tradeoff below 3 bits
- practical GPU and CPU implementations
- better extreme compression Pareto frontier

What it costs:

- codebook lookup/decode complexity
- specialized inference path
- more complex quantization pipeline

Where it fails:

- when simpler 4-bit methods already fit and are faster
- when codebook kernels are unavailable

How to reproduce:

1. Quantize a small LLM at 2-bit, 3-bit, and 4-bit equivalent budgets.
2. Compare against GPTQ/AWQ.
3. Measure whether memory savings compensate for decode overhead.

Production relevance:

Medium to high for local/edge inference where memory is the binding constraint.

### QuaRot

Paper: [QuaRot: Outlier-Free 4-Bit Inference in Rotated LLMs](https://arxiv.org/abs/2404.00456)

Problem:

Activation and KV cache outliers block end-to-end 4-bit inference.

Method:

QuaRot uses rotations that preserve computation but spread outlier energy across dimensions, making weights, activations, and KV cache easier to quantize.

Why it works:

The model function can remain unchanged under certain paired transformations. If the representation basis changes, outlier-heavy coordinates can become more uniform.

What it buys:

- 4-bit weights
- 4-bit activations
- 4-bit KV cache
- calibration-free 6/8-bit possibilities

What it costs:

- model surgery
- runtime transform handling
- careful kernel integration

Where it fails:

- if rotations are not fused efficiently
- if deployment stack assumes ordinary tensor layouts

How to reproduce:

1. Apply rotation-based quantization to a small decoder model.
2. Compare hidden-state outlier distributions before/after.
3. Evaluate W4A4 and KV quantization separately.
4. Measure overhead of rotation operations.

Production relevance:

High concept value. Practical deployment depends on backend integration.

## KV Cache Papers

### H2O

Paper: [H2O: Heavy-Hitter Oracle](https://arxiv.org/abs/2306.14048)

Problem:

KV cache grows linearly with sequence length and batch size. Keeping all tokens limits serving throughput.

Method:

Retain tokens that receive high cumulative attention, plus recent tokens. This creates a cache eviction policy balancing persistent importance and recency.

Why it works:

Attention is often concentrated on a small subset of tokens. Dropping low-contribution tokens preserves most of the useful context.

What it buys:

- lower KV memory
- higher batch capacity
- lower latency under memory pressure

What it costs:

- attention score tracking
- cache management overhead
- risk of dropping rare evidence

Where it fails:

- needle retrieval tasks where a low-attention token becomes crucial later
- workloads with shifting relevance

How to reproduce:

1. Run long-context QA with full KV.
2. Implement heavy-hitter plus recent retention.
3. Sweep cache budgets from 5% to 50%.
4. Measure answer accuracy and KV memory.

Production relevance:

High for long-running generation if quality holds on target tasks.

### StreamingLLM

Paper: [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453)

Problem:

Sliding-window attention fails beyond the training context because models rely on early attention sink tokens.

Method:

Keep initial sink tokens and recent tokens while discarding middle context.

Why it works:

Initial tokens function as attention anchors even when not semantically important.

What it buys:

- stable streaming behavior
- bounded cache for long sessions
- no fine-tuning

What it costs:

- old semantic facts are still lost unless separately stored
- sink selection is structural rather than semantic

Where it fails:

- long-range factual recall
- tasks needing arbitrary old evidence

How to reproduce:

1. Run language modeling over streams longer than training context.
2. Compare full context, sliding window, and sink-plus-window.
3. Measure perplexity stability over time.

Production relevance:

High for chat streams, moderate for knowledge-heavy agents.

### KIVI

Paper: [KIVI](https://arxiv.org/abs/2402.02750)

Problem:

KV cache memory and bandwidth bottleneck high-concurrency inference.

Method:

Quantize keys per-channel and values per-token with a 2-bit asymmetric scheme.

Why it works:

Keys and values have different distribution structures. Treating them symmetrically wastes bits or hurts quality.

What it buys:

- lower peak memory
- larger batch size
- higher throughput on real inference workloads

What it costs:

- low-bit KV kernels
- possible dequantization overhead
- quality validation across long-context tasks

Where it fails:

- if attention score fidelity is highly sensitive
- if low-bit cache implementation is slow

How to reproduce:

1. Implement or use KV quantization.
2. Compare 16-bit, 8-bit, 4-bit, and 2-bit KV.
3. Measure max concurrency and quality on LongBench/RULER-like tasks.

Production relevance:

Very high for LLM serving.

### SnapKV

Paper: [SnapKV](https://arxiv.org/abs/2404.14469)

Problem:

Long prompts produce huge KV caches before generation begins.

Method:

Use an observation window at the end of the prompt to infer which prompt tokens each attention head will need, then cluster/select important KV positions.

Why it works:

Attention behavior during prompt processing can predict generation-time attention needs.

What it buys:

- prompt KV compression
- faster generation after long prefill
- memory reduction for long-context inference

What it costs:

- observation/selection logic
- head-specific cache management
- possible misses when generation asks for unexpected details

Where it fails:

- prompts with multiple latent tasks
- generation paths that shift focus away from observed attention

How to reproduce:

1. Use long QA and summarization prompts.
2. Compare full KV vs selected prompt KV.
3. Evaluate retrieval accuracy under varying observation windows.

Production relevance:

High for long prompt, medium/short generation workloads.

### PyramidKV

Paper: [PyramidKV](https://arxiv.org/abs/2406.02069)

Problem:

Uniform KV budgets across layers are inefficient.

Method:

Allocate more cache to lower layers and less to higher layers based on pyramidal information funneling.

Why it works:

Lower layers distribute attention more broadly; higher layers consolidate onto important tokens.

What it buys:

- better quality at small cache budgets
- layer-aware compression

What it costs:

- model-specific layer policy
- more complex cache scheduler

Where it fails:

- architectures without similar information funneling
- tasks whose evidence needs high-layer broad access

How to reproduce:

1. Measure attention entropy by layer.
2. Allocate cache budgets uniformly and pyramidally.
3. Compare long-context QA accuracy at same total cache size.

Production relevance:

High if integrated with serving engines.

### TurboQuant

Paper: [TurboQuant](https://arxiv.org/abs/2504.19874)

Problem:

KV cache and embedding vectors need online compression with low distortion, but many vector quantizers require data-dependent training, codebooks, or overhead.

Method:

Randomly rotate vectors, apply scalar quantization under favorable high-dimensional distributions, and correct inner-product bias with a one-bit residual projection.

Why it works:

Random rotation spreads vector mass across coordinates. High-dimensional concentration makes simple scalar quantization near-optimal. Inner-product correction targets attention and retrieval use cases.

What it buys:

- online vector compression
- KV cache compression
- embedding/vector search compression
- strong theoretical framing

What it costs:

- rotation/projection computation
- implementation complexity
- need to prove real workload latency wins

Where it fails:

- small dimensions where concentration assumptions are weaker
- hardware paths where transform overhead dominates

How to reproduce:

1. Compress embeddings or KV vectors at different bitrates.
2. Measure MSE and inner-product error.
3. Run retrieval recall or long-context attention tasks.
4. Compare against scalar quantization and product quantization.

Production relevance:

Potentially high. Especially interesting because it spans KV cache and vector search.

## Prompt and RAG Compression Papers

### LLMLingua

Paper: [LLMLingua](https://arxiv.org/abs/2310.05736)

Problem:

Long prompts increase inference cost and latency.

Method:

Use a coarse-to-fine budget controller and token-level iterative compression to remove less useful prompt tokens.

Why it works:

Natural language has redundancy. Smaller language models can estimate token importance well enough to preserve task-critical information.

What it buys:

- lower prompt token count
- lower API cost
- lower prefill latency

What it costs:

- compression pass
- risk of dropping important evidence

Where it fails:

- exact quotation
- legal/medical contexts where small omissions matter
- tasks requiring every detail

How to reproduce:

1. Use QA and summarization datasets.
2. Compress prompts at 2x, 4x, 8x.
3. Measure answer accuracy, faithfulness, and cost.

Production relevance:

High for RAG and agent systems if evaluated carefully.

### LongLLMLingua

Paper: [LongLLMLingua](https://arxiv.org/abs/2310.06839)

Problem:

Long-context LLMs suffer from cost, latency, and position bias.

Method:

Compress long prompts while preserving key information density and position-sensitive evidence.

Why it works:

Relevant information is sparse and placement matters. Compression can make useful evidence easier for the model to attend to.

What it buys:

- lower cost
- lower latency
- sometimes better accuracy

What it costs:

- compressor overhead
- need task-specific validation

Where it fails:

- broad summarization where global coverage matters
- tasks where relevance is unknown until generation

How to reproduce:

1. Use long-context QA.
2. Compare full context, truncation, and compressed context.
3. Test evidence positions: beginning, middle, end.

Production relevance:

High for long RAG and document QA.

### LLMLingua-2

Paper: [LLMLingua-2](https://arxiv.org/abs/2403.12968)

Problem:

LM-scoring-based prompt compression can be slow and task-specific.

Method:

Distill compression decisions into a bidirectional token classification model.

Why it works:

Bidirectional context captures token importance better than unidirectional entropy, and a smaller encoder makes compression cheaper.

What it buys:

- faster compression
- task-agnostic behavior
- cross-model generalization

What it costs:

- training/distillation data
- classifier deployment

Where it fails:

- domains unlike compression training data
- high-stakes exact-recall tasks

How to reproduce:

1. Compare LLMLingua vs LLMLingua-2 speed/quality.
2. Evaluate on out-of-domain prompts.
3. Track missing-evidence failures.

Production relevance:

High if prompt compression is on the hot path.

### RECOMP

Paper: [RECOMP](https://arxiv.org/abs/2310.04408)

Problem:

Retrieved documents often contain redundant or irrelevant text.

Method:

Train extractive or abstractive compressors to summarize retrieved documents before augmentation. Allow empty output for irrelevant retrievals.

Why it works:

Retrieved text is noisy. Compression can reduce distractors and cost simultaneously.

What it buys:

- lower prompt length
- less irrelevant context
- better selective augmentation

What it costs:

- compressor training
- possible summarization hallucination
- citation traceability issues

Where it fails:

- exact evidence/citation tasks
- when abstractive summaries distort facts

How to reproduce:

1. Build a RAG QA benchmark.
2. Compare raw retrieved chunks, extractive compression, abstractive compression, and no retrieval.
3. Measure answer quality and citation support.

Production relevance:

Very high for RAG products.

### xRAG

Paper: [xRAG](https://arxiv.org/abs/2405.13792)

Problem:

Putting retrieved text into context is expensive.

Method:

Use dense retrieval embeddings directly as compressed features, projected into the LLM representation space through a learned bridge.

Why it works:

Retrieval embeddings already encode document information. If fused correctly, they can replace many text tokens.

What it buys:

- extreme compression
- lower FLOPs
- possible plug-in retrieval embedding reuse

What it costs:

- bridge training
- less transparent evidence
- harder debugging and citation

Where it fails:

- tasks requiring exact wording
- regulated settings needing auditable source text

How to reproduce:

1. Use a frozen retriever and frozen LLM.
2. Train only a bridge.
3. Compare raw text RAG vs embedding-fused RAG.
4. Evaluate faithfulness and citation ability.

Production relevance:

Research-high, production-medium until observability improves.

## Diffusion and Audio Papers

### DeepCache

Paper: [DeepCache](https://arxiv.org/abs/2312.00858)

Problem:

Diffusion repeatedly computes similar features across adjacent denoising steps.

Method:

Cache high-level features and reuse them across steps while updating lower-level details cheaply.

Why it works:

The denoising trajectory changes gradually. High-level semantic structure is temporally redundant.

What it buys:

- training-free speedup
- compatibility with existing samplers

What it costs:

- cache management
- possible quality loss when stale features matter

Where it fails:

- prompts requiring fine-grained changes across timesteps
- very aggressive reuse

How to reproduce:

1. Generate image grids with fixed seeds.
2. Sweep cache interval.
3. Measure latency, CLIP score, FID if possible, and human preference.

Production relevance:

High for interactive image generation if quality is acceptable.

### SVDQuant

Paper: [SVDQuant](https://arxiv.org/abs/2411.05007)

Problem:

4-bit diffusion quantization is hard because both weights and activations have sensitive outliers.

Method:

Move outliers into weights, absorb them with a high-precision low-rank branch using SVD, quantize the main path, and fuse kernels so the low-rank branch does not create excessive memory traffic.

Why it works:

Low-rank branches capture structured outliers more efficiently than forcing all values into low-bit quantization.

What it buys:

- 4-bit diffusion models
- lower memory
- faster inference when fused well
- LoRA compatibility angle

What it costs:

- low-rank branch storage
- fused engine complexity
- calibration/transform steps

Where it fails:

- if low-rank branch overhead is not fused
- if outliers are not low-rank enough

How to reproduce:

1. Quantize a diffusion model with naive W4A4 and SVDQuant-like handling.
2. Compare activation outlier statistics.
3. Measure image quality and memory.
4. Profile whether low-rank branch adds memory traffic.

Production relevance:

High for large local image/video generation models.

### WavTokenizer

Paper: [WavTokenizer](https://arxiv.org/abs/2408.16532)

Problem:

Audio language models inherit very long token sequences from neural codecs.

Method:

Design an acoustic tokenizer with fewer quantizers and lower temporal token rate while preserving reconstruction quality and semantic information.

Why it works:

Codec design can directly optimize for language model usefulness, not only audio reconstruction.

What it buys:

- fewer tokens per second
- lower transformer cost
- better audio LM scalability

What it costs:

- tokenizer training
- possible loss of fine acoustic detail
- downstream model adaptation

Where it fails:

- tasks requiring exact waveform fidelity
- speaker/prosody preservation under aggressive token reduction

How to reproduce:

1. Compare EnCodec, DAC, and WavTokenizer token rates.
2. Reconstruct speech/music/audio.
3. Measure ASR WER, speaker similarity, MOS proxy, and token rate.

Production relevance:

High for speech/audio language models.

### TLDR

Paper: [TLDR: Compressing Audio Tokens for Efficient Autoregressive Text-to-Speech](https://arxiv.org/abs/2606.09019)

Problem:

Codec-based AR-TTS models process long speech-token sequences, causing slow causal computation and large KV caches.

Method:

Group codec tokens into latent patches, model patch sequences with the AR backbone, and reconstruct fine-grained tokens within patches.

Why it works:

Global causal dependencies may not require every fine-grained audio token. Fine details can be reconstructed locally within patches.

What it buys:

- shorter global sequence length
- lower KV cache
- faster AR-TTS inference

What it costs:

- patch compressor/extractor modules
- potential quality loss in prosody or speaker details

Where it fails:

- highly expressive speech requiring fine temporal control
- music-like or non-speech audio if designed for TTS

How to reproduce:

1. Start with EnCodec/DAC token sequences.
2. Patch tokens by size 2, 4, 8.
3. Measure token reduction, ASR WER, speaker similarity, and runtime.

Production relevance:

High for voice agents and TTS systems if quality is preserved.

## Embedding Compression Papers

### Matryoshka Representation Learning

Paper: [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147)

Problem:

Fixed-dimensional embeddings are overkill for many retrieval/classification settings.

Method:

Train embeddings so prefixes of the vector remain useful at multiple dimensions.

Why it works:

The representation is organized coarse-to-fine, allowing smaller prefixes to preserve the most important semantic information.

What it buys:

- adaptive vector size
- cheaper retrieval
- memory reduction
- coarse-to-fine search

What it costs:

- training objective change
- need compatible embedding model

Where it fails:

- if downstream task needs information in truncated dimensions
- if using off-the-shelf embeddings not trained this way

How to reproduce:

1. Train or use Matryoshka embeddings.
2. Index prefixes of 64, 128, 256, 512 dims.
3. Measure recall@k, latency, and storage.

Production relevance:

Very high for vector DBs and RAG.

