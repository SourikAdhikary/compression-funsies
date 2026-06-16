# Compression Method Cheat Sheet

## Quick Choice Table

| If You Need... | Look At... |
| --- | --- |
| fit LLM on smaller GPU | GPTQ, AWQ, AQLM |
| W8A8 serving | SmoothQuant |
| compress activations too | SmoothQuant, OmniQuant, QuaRot |
| compress KV cache | KIVI, H2O, SnapKV, PyramidKV, TurboQuant |
| long streaming chat | StreamingLLM |
| cheaper RAG prompts | LLMLingua, RECOMP, Selective Context |
| extreme RAG compression | xRAG |
| dense smaller LLM | SliceGPT, MobileLLM, distillation |
| sparse LLM research | SparseGPT, Wanda |
| faster diffusion | LCM, SDXL-Lightning, DeepCache, ToMeSD |
| 4-bit diffusion | SVDQuant, Q-Diffusion, PTQD |
| fewer audio tokens | WavTokenizer, TLDR, ALMTokenizer |
| audio bitrate compression | SoundStream, EnCodec, DAC, GAC |
| smaller embeddings | Matryoshka, TurboQuant, BlockQuant |
| task-specific cheap model | MiniLLM, Distilling Step-by-Step |

## Compression Object

| Object | Typical Unit | Main Metric |
| --- | --- | --- |
| weights | bits per parameter | memory, latency, perplexity |
| activations | bits per activation | memory bandwidth, quality |
| KV cache | bits per KV element or kept token ratio | concurrency, long-context quality |
| prompt | input token count | cost, prefill latency, task quality |
| retrieved docs | text length or embedding count | faithfulness, answer quality, cost |
| visual tokens | token count | throughput, image/video accuracy |
| audio tokens | tokens/sec or bitrate | intelligibility, MOS, speaker similarity |
| embeddings | dimensions or bits/vector | recall, storage, latency |
| diffusion steps | denoising steps | generation latency, image quality |

## Quality Metrics By Domain

| Domain | Quality Metrics |
| --- | --- |
| LLM | perplexity, MMLU/task accuracy, instruction eval, long-context eval |
| RAG | exact match, faithfulness, citation accuracy, answer relevance |
| KV cache | LongBench, RULER, Needle-in-a-Haystack, task accuracy |
| diffusion | FID, CLIP score, human preference, prompt adherence |
| audio | ASR WER, MOS, speaker similarity, bitrate |
| embeddings | recall@k, MRR, NDCG, downstream RAG answer quality |
| pruning | task accuracy, latency, memory, sparsity, actual speedup |

## Common Failure Modes

- Weight quantization saves memory but not latency.
- KV compression loses rare but important facts.
- Prompt compression removes exact evidence.
- Pruning creates sparsity that hardware cannot exploit.
- Token merging harms fine details.
- Diffusion step distillation reduces diversity.
- Audio compression preserves intelligibility but loses speaker identity.
- Embedding compression preserves recall@10 but harms final answer quality.

## Evaluation Minimum Bar

Any serious compression experiment should report:

- baseline resource usage
- compressed resource usage
- compression ratio
- latency
- memory
- throughput
- quality metric
- workload shape
- hardware/backend
- failure cases

## One-Line Mental Models

- GPTQ: second-order weight rounding.
- SmoothQuant: move activation outlier difficulty into weights.
- AWQ: protect activation-salient weight channels.
- SpQR: quantize most weights, store outliers separately.
- QuIP/QuaRot: rotate representations to make quantization easier.
- AQLM: use additive codebooks for extreme weight compression.
- H2O: keep heavy-hitter and recent KV tokens.
- StreamingLLM: keep attention sinks plus recent window.
- KIVI: quantize keys and values differently.
- SnapKV: use prompt observation to choose important KV.
- PyramidKV: allocate different cache budgets by layer.
- LLMLingua: remove low-value prompt tokens.
- RECOMP: compress retrieved documents before prompting.
- xRAG: replace retrieved text with retrieval embeddings.
- SparseGPT/Wanda: prune weights post-training.
- SliceGPT: delete rows/columns to make dense smaller models.
- ToMe: merge similar tokens.
- DeepCache: reuse diffusion features across timesteps.
- LCM/SDXL-Lightning: distill diffusion into few steps.
- WavTokenizer/TLDR: reduce audio token sequence length.
- Matryoshka: make embedding prefixes useful.
- TurboQuant: rotate and quantize vectors with strong distortion behavior.

