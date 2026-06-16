# Distillation and Small Models

Distillation compresses capability rather than tensors.

The question is:

```text
Can a smaller model learn enough of the teacher's behavior to replace it for a target workload?
```

Distillation is often the most practical compression method when:

- the task is narrow
- latency matters more than broad generality
- the teacher is too expensive for production
- labeled data is limited but teacher outputs are cheap enough
- you can tolerate domain-specific behavior

## Distillation Types

### Logit Distillation

Student learns from the teacher's probability distribution.

Useful because:

- soft probabilities carry information beyond hard labels
- student learns teacher uncertainty

Risk:

- expensive if teacher logits are large
- teacher errors are inherited

### Sequence Distillation

Student learns from teacher-generated outputs.

Useful for:

- instruction following
- summarization
- translation
- domain-specific assistants

Risk:

- may learn teacher style but not reasoning
- output filtering matters

### Rationale Distillation

Student learns from teacher explanations or intermediate reasoning.

Useful for:

- reasoning tasks
- low-data regimes
- interpretable task supervision

Risk:

- rationales may be unfaithful
- chain-of-thought policies and privacy constraints may matter

### Preference Distillation

Student learns preferences or ranking behavior.

Useful for:

- alignment
- helpfulness/safety behavior
- response style

Risk:

- reward hacking
- distribution mismatch

### Step Distillation For Generative Models

Teacher is a slow iterative model; student learns to produce similar output in fewer steps.

Useful for:

- diffusion image generation
- video generation
- audio generation

Risk:

- diversity loss
- quality drop
- prompt adherence issues

## Distilling Step-by-Step

Paper: [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301)

Core idea:

Use LLM-generated rationales as additional supervision so smaller models can outperform larger prompted models with less data.

Why it mattered:

- distillation can reduce both model size and data requirements
- rationales act as a useful intermediate training signal

Compression object:

- behavior and reasoning path

Best fit:

- task-specific NLP models
- reasoning/classification tasks with limited labels

Limitations:

- rationale quality matters
- task-specific, not a universal LLM compressor

What to learn:

- rationales as supervision
- multi-task objective with labels and explanations
- distillation as data efficiency

## MiniLLM

Paper: [MiniLLM](https://arxiv.org/abs/2306.08543)

Core idea:

For generative LLMs, reverse KL can be more suitable than standard forward KL because it avoids overestimating low-probability regions.

Why it mattered:

- directly targets distillation of generative LLMs
- showed objective choice matters
- applies across model scales

Compression object:

- generative behavior

Best fit:

- smaller instruction-following models
- white-box teacher settings

Limitations:

- still requires training infrastructure
- student capacity limits remain

What to learn:

- forward vs reverse KL
- exposure bias
- calibration in generative students

## Knowledge Distillation Survey

Paper: [A Survey on Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2402.13116)

Why read it:

- organizes distillation by algorithm, skill, and vertical application
- useful map for what to distill: reasoning, instruction following, safety, domain expertise
- discusses data augmentation and legal/ethical constraints

Key practical lesson:

Distillation is not only a compression technique. It is also a data generation and specialization technique.

## Diffusion Distillation

Diffusion models are expensive because they require many denoising steps. Distillation compresses the sampling trajectory.

### Progressive Distillation

Paper: [Progressive Distillation](https://arxiv.org/abs/2202.00512)

Core idea:

Train a student sampler to take half as many steps as the teacher, repeatedly halving the step count.

Why it mattered:

- early strong recipe for few-step diffusion
- direct compute reduction

### Consistency Models

Paper: [Consistency Models](https://arxiv.org/abs/2303.01469)

Core idea:

Learn a model that maps points on the same probability-flow trajectory to a consistent output, enabling one-step or few-step generation.

Why it mattered:

- reframes fast generation around consistency
- can be distilled or trained directly

### Latent Consistency Models

Paper: [Latent Consistency Models](https://arxiv.org/abs/2310.04378)

Core idea:

Distill latent diffusion models for high-quality few-step generation.

Why it mattered:

- practical few-step Stable Diffusion-style generation
- large real-world latency implications

### SDXL-Lightning

Paper: [SDXL-Lightning](https://arxiv.org/abs/2402.13929)

Core idea:

Progressive adversarial distillation for one-step/few-step SDXL generation.

Why it mattered:

- high-quality few-step 1024px image generation
- available as LoRA and full UNet weights

## Small Models As Compression

Not every compressed system comes from compressing a large model. Sometimes the right answer is a well-trained small model.

### TinyLlama

Paper: [TinyLlama](https://arxiv.org/abs/2401.02385)

Lesson:

Small open models improve when trained with enough data and modern efficiency tricks.

### MobileLLM

Paper: [MobileLLM](https://arxiv.org/abs/2402.14905)

Lesson:

Sub-billion models need architecture choices optimized for their scale.

## When Distillation Wins

Distillation is attractive when:

- task is repeated frequently
- large teacher is too expensive
- latency target is strict
- data can be generated offline
- quality can be evaluated automatically
- target domain is narrower than teacher's full capability

Examples:

- customer support intent classification
- routing
- extraction
- code repair for a narrow stack
- moderation
- retrieval reranking
- structured data transformation
- voice command understanding
- OCR correction

## When Distillation Fails

Distillation is risky when:

- broad open-ended reasoning is required
- edge cases are unknown
- teacher outputs cannot be legally reused
- generated data is low quality
- quality requires human preference evaluation
- student is too small for the task
- distribution shifts frequently

## Distillation Evaluation

Measure:

- task accuracy
- robustness
- hallucination/factuality
- latency
- memory
- cost per request
- failure cases
- calibration
- teacher-student disagreement

For generative models:

- automatic metrics
- human preference
- diversity
- prompt adherence
- safety
- regression set

## Strong Project Idea

Build a teacher-to-student compression pipeline:

```text
teacher:
  strong LLM or diffusion model

student:
  small model, LoRA, classifier, reranker, or few-step generator

pipeline:
  generate data
  filter data
  train student
  evaluate against teacher and human/ground-truth labels

metrics:
  quality
  latency
  cost
  memory
  failure cases
```

The strongest writeup includes:

- where the student matches the teacher
- where it fails
- how much cheaper it is
- whether the compression is worth the loss of generality

