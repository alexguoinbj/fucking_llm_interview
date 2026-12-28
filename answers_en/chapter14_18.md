# 14.18 Mixed Practical Questions 2026-12-28 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. In Agent Graph Orchestration, How Large Should a Single Node Be? How Do You Trade Off Node Granularity?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Two Ends of the Granularity Trade-off

- **Too large**: one node does everything — a black box, hard to debug (failures unlocatable internally), non-reusable, untestable;
- **Too small**: every step of every LLM call becomes a node — orchestration overhead, an unmaintainable graph, costly state passing, and overly fine retry granularity.

#### 2. The Right Principle: a Node Is an Independently Acceptable Semantic Unit

- **One node = one step with clear inputs, outputs, and a success criterion**: "retrieve relevant documents" is a node (input query, output document list, recall-judgeable); "format as a table" is another;
- **Node boundaries = retry and recovery boundaries**: failures inside a node retry the whole node (given idempotency); state between nodes is checkpointed — granularity determines recovery precision;
- **Separate change frequencies**: frequently-changing logic (prompts, rules) lives inside nodes; the stable process skeleton lives in the graph structure — stable flow, iterable nodes.

#### 3. The Litmus Test (Is the Division Right?)

- Can failures be quickly localized to a specific node? (yes → right granularity)
- Can each node be tested independently (given inputs, assert outputs)? (yes → boundaries are clear)
- Any node that "does everything" (black box) or "does one meaningless micro-step" (over-split)?

#### 4. Anti-Patterns

- **Whole-agent-in-one-node**: no orchestration at all — failures unlocatable, unrecoverable;
- **Over-splitting**: prompt assembly and response parsing of one LLM call as separate nodes — graph explosion, maintenance cost exceeding benefit;
- **Uneven granularity**: some nodes enormously complex, others trivial — retry granularity and budget allocation fall out of balance.

</details>

**2. How Do You Set Evaluation Thresholds for Each Module Node of an LLM Application, and What Are the Standards for Degradation and Circuit Breaking?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Per-Module Thresholds: Each Derived from a Calibration Set

Every module in a multi-module pipeline (retrieve → rerank → generate → accept) has a quality threshold whose **source must be traceable** (echoing the banked threshold-derivation question):

- **Retrieval module**: a recall@k red line (below → alert + backup retrieval) — derived from a labeled query set's distribution;
- **Rerank module**: a top-score threshold (below → rewrite/refuse) — derived from the cost curve over relevant/irrelevant score distributions;
- **Generation module**: faithfulness / citation-hit-rate thresholds (below → mark low-confidence or refuse);
- **Acceptance module**: task acceptance assertions (hard pass/fail — no threshold, just pass or fail).

#### 2. Degradation Chain Design

- **Main path → backup path → last resort**: primary retrieval source fails/underperforms → switch to backup source → still bad → default knowledge + explicit "not based on the knowledge base"; primary model unavailable → backup model → final backstop (refuse + escalate to human);
- Every degradation is **explicitly marked** (the response notes the degraded state) — silent path switching is forbidden;
- Degradation is **ordered**: presets by "backup capability strength", not random switching.

#### 3. Circuit Breaker Standards

- **Trigger conditions**: a dependency's error rate/latency exceeds thresholds (e.g., external search API error rate > 20% for 1 minute) → trip that dependency;
- **Trip behavior**: route directly to the degradation chain, stop calling the failing dependency (preventing retry storms from amplifying the outage);
- **Recovery probing**: half-open state probes periodically; auto-restore on recovery;
- **Tiered breaking**: by dependency importance — enhancement dependencies (search augmentation) can be broken; core dependencies (the main model) can only be switched, never broken.

#### 4. Governance

- Every threshold/breaker parameter has a provenance (calibration set + business-cost analysis), versioned;
- Drift monitoring in production: sudden changes in threshold-trigger rates signal query-distribution or dependency-health changes;
- Periodic recalibration (old thresholds die with distribution drift — echoing the banked threshold-derivation question).

</details>

**3. What Is the Difference Between a Tool and a Skill?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Essential Difference: Capability vs Methodology

- **Tool**: an **executable deterministic capability** — a function that queries databases, calls APIs, or performs calculations. The model invokes it with parameters; results are deterministic (same input, same output);
- **Skill**: a **methodology knowledge package** — guidance teaching the agent "how to combine capabilities to complete this class of task" (workflow, best practices, companion scripts). It works by being "read and followed by the model"; outcomes depend on the model's judgment.

Analogy: **a Tool is a calculator; a Skill is the tutorial "how to solve this class of problem with the calculator"**.

#### 2. Multi-Dimension Comparison

- **Form**: Tool = API/function (schema + runtime); Skill = document + scripts package (markdown + resources);
- **Invocation**: Tool invoked by the model with parameters (function calling); Skill read and followed by the model;
- **Determinism**: Tool execution is deterministic (predictable input→output); Skill effect varies (depends on model comprehension and compliance);
- **Context footprint**: Tool occupies signature + description (resident, tiny); Skill body loads on demand (larger, read only when triggered);
- **Reliability**: Tool results are trustworthy (deterministic execution); Skills are guidance (compliance varies by model).

#### 3. How They Collaborate: Skills Direct Tools

Skills teach the model "when to call which tool and how to combine results" — tools provide execution, skills provide usage method. Example: a database tool provides query capability; a "data analysis" skill instructs "look at schema first, query stepwise, cross-validate results".

#### 4. Relation to Banked Questions

- The hook-vs-skill question: hooks (deterministic enforcement) vs skills (methodology guidance) — this question's tool-vs-skill is "capability vs methodology"; the two axes are orthogonal;
- The MCP-vs-FC question: how tools are接入 (standardized access) — tools are the concept, MCP/FC the access method;
- The full picture: tools/skills are "what exists", MCP/FC is "how it connects", hooks are "how it's enforced".

</details>

**4. What Does Lost in the Middle Describe? How Do You Verify Position Sensitivity on Your Own Model, Task, and Context Length Before Deciding Evidence Ordering or Compression Strategies?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Phenomenon: Mid-Position Utilization Collapse

Lost in the Middle (Liu et al., 2023): in long contexts, models use information at **middle positions** markedly worse than at the beginning or end — key evidence placed mid-context degrades answer quality. Causes include attention dilution, positional biases of causal LMs, and training-data habits (important info concentrated at start/end).

#### 2. Why Re-Verify in Your Own Scenario

Paper conclusions hold for "that model on that task" — **position sensitivity varies by model, task, and length**: architectures and training data differ; tasks tolerate positional errors differently; effective ranges shift with context length. Making engineering decisions from paper conclusions directly is unreliable.

#### 3. The Verification Method (Position-Sensitivity Probes)

- **Multi-position needles (needle-in-a-haystack variants)**: place one key piece of evidence at **different positions** (10%, 25%, 50%, 75%, 90% of the context) with identical filler, and measure answer accuracy;
- **Length × position grid**: repeat across total context lengths (8k/32k/128k) — draw a "position-length-accuracy" heatmap;
- **Realistic tasks**: probes use real business queries and documents (not toy tasks), so failure modes are comparable;
- **Statistical rigor**: multiple runs per cell (echoing the banked nondeterministic-evaluation question), reported with confidence intervals.

#### 4. Turning Results into Engineering Decisions

- **Evidence ordering**: put critical evidence in the measured "high-sensitivity zones" (usually start/end); middle holds auxiliary info only;
- **Compression strategy**: if measured mid-position utilization is low → compress middle content preferentially (summarize), keep start/end details; if the model is position-robust → compress by information value instead;
- **Length decisions**: if mid-context collapse worsens beyond some length → keep effective context within that range, or switch to retrieval-style (only relevant fragments);
- **Re-verify after model upgrades**: position sensitivity changes with model versions — the heatmap must be redrawn; probe tests belong in the standard acceptance checklist for model upgrades.

</details>

**5. What Is the Difference Between Session and Memory? (Session Is the Log; Memory Is the Notes)**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Substance Behind the Metaphor

- **Session (the log)**: raw interaction records — the complete dialogue sequence, appended chronologically, unrefined, immutable. Answers "what was said at the time";
- **Memory (the notes)**: distilled structured knowledge — user preferences, facts, conclusions, organized by topic/entity, updatable and cleanable. Answers "what I know".

#### 2. Differences Across Four Dimensions

- **Content form**: raw dialogue sequence (including small talk, retries, dead ends) vs distilled essentials (only surviving conclusions);
- **Lifecycle**: session-scoped (archived when the session ends) vs cross-session persistent (continuously accumulated and updated);
- **Organization**: chronological (order of occurrence) vs topical/entity-based (knowledge structure);
- **Purpose**: retrospection and forensics ("what exactly was said") vs guiding the present ("what I know about the user").

#### 3. How They Collaborate: Notes Come from Logs

- Memory's raw material is the session: key information is periodically **distilled** from session logs into memory (see the banked memory-compression question — the Session→Memory distillation);
- Both must be kept: logs for **retrospection and forensics** (restoring original context in disputes), notes for **efficient reuse** (no rereading all logs every time);
- Session-only problems: stuffing full history into context — noisy, expensive, overflowing; Memory-only problems: no original context to check when memory is disputed.

#### 4. Common Mistakes

- **Using logs as notes**: stuffing full dialogue history into every request as long-term memory — noise crowds the window and cost explodes (the right way is distillation);
- **Notes without logs**: when memory is wrong, there's no original dialogue to reconcile against;
- Concept conflation: mixing in-session short-term context (working memory) with cross-session long-term memory — completely different mechanisms and cost structures (see the banked memory-implementation and context-control questions).

</details>

**6. What Is the AdamW Optimizer, and What Is Its Key Difference from Traditional Adam?**

<details>
<summary>💡 Show Answer</summary>

#### 1. What AdamW Is

AdamW = Adam + **decoupled weight decay**: it uses Adam's first/second moment adaptive updates, but the weight decay is separated from the gradient and applied directly to the weights.

#### 2. Adam's L2 Problem (AdamW's Motivation)

- In traditional Adam, L2 regularization is **mixed into the gradient** (grad += λ·w), then scaled by the adaptive learning rate (divided by √v);
- Consequence: parameters with large gradient histories have their regularization **diluted** (large √v → small λ·w/√v) — regularization strength becomes inconsistent across parameters, and "large weights that should be suppressed aren't";
- This is why Adam's generalization often lagged equivalent SGD+momentum settings (the classic observation on vision tasks).

#### 3. AdamW's Fix

- Weight decay as an **independent step**: w ← w − lr·λ·w (not through the gradient, not adaptively scaled) — uniform regularization strength across all parameters;
- The L2 term no longer pollutes the gradient: gradients contain only the data-driven part;
- Effect: regularization behaves consistently with SGD theory; generalization improves — the core contribution of Loshchilov & Hutter's paper.

#### 4. Why LLM Training Standardizes on AdamW

- Regularization consistency matters at scale (preventing unconstrained growth of a few parameters);
- **Decoupled hyperparameters**: the decay coefficient (λ, e.g., 0.1) tunes independently of the learning rate — changing lr no longer changes regularization strength;
- Practice details: LayerNorm/embedding/bias are typically **excluded from weight decay** (decaying them is harmful); mainstream models (LLaMA etc.) all use AdamW.

#### 5. Conceptual Distinction

AdamW ≠ "Adam + L2": the former applies decay to the weights themselves (decoupled); the latter mixes it into the gradient (coupled) — the difference matters significantly under large learning rates and adaptive optimization.

</details>

**7. What Is the 4D Parallel Training Mentioned in LLaMA 3.1, and What Does Each of the Four Parallelism Dimensions Split?**

<details>
<summary>💡 Show Answer</summary>

#### 1. 4D = TP + PP + DP + CP

Four dimensions split different objects of training, combined to support 405B-class training:

- **TP (tensor parallelism)**: splits **single-layer weight matrices** — one layer's computation spread across GPUs (needs high-bandwidth interconnect, within NVLink domain);
- **PP (pipeline parallelism)**: splits **the model's layers** — different GPUs own different layer segments; micro-batches relay along the pipeline (cross-node friendly);
- **DP (data parallelism)**: splits **the data** — each full model replica processes different batches, with gradient synchronization;
- **CP (context parallelism)**: splits **sequence length** — long-sequence activations distributed across GPUs (ring-passing the KV needed by attention), enabling ultra-long contexts.

#### 2. Why All Four Dimensions Are Needed

- Each single dimension has a ceiling: TP is limited by interconnect bandwidth; PP by the "shallowest stage" and pipeline bubbles; DP by per-replica memory; CP only solves the sequence dimension;
- Only the combination satisfies everything: the model is too large (TP+PP split the model), data is massive (DP splits data), contexts are long (CP splits sequences) — 405B parameters + 15T tokens + 128k context uses all four.

#### 3. Combination Constraints and Trade-offs

- **Different communication patterns**: TP communicates most frequently (twice per layer) and must stay within NVLink domains; PP communicates less and can cross nodes; DP gradient sync overlaps with compute;
- **Topology mapping**: the four dimensions map onto physical topology (e.g., TP+CP within an 8-GPU node, PP+DP across nodes);
- **Bubbles and efficiency**: PP has pipeline bubbles; DP has sync waits — scheduling strategies (interleaved schedules) reduce waste.

#### 4. Echoing Banked Content

The banked "Transformer vs RNN parallelism" question covers **why parallelization is possible** (self-attention's whole-sequence parallel nature); this question covers **how it's organized** (what each of the four dimensions splits) — pairing with the banked GPU-selection question (A100/H100/H20 interconnect and bandwidth differences) to form the algorithm-hardware mapping.

</details>

**8. What Is Prompt-Tuning, and How Does It Differ from Handcrafted Discrete Prompts in Representation and Training?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

Prompt-Tuning is a parameter-efficient fine-tuning (PEFT) method: a segment of **trainable continuous prompt vectors** (soft prompts) is prepended to the input, the **entire model stays frozen**, and only these prompt vectors are optimized.

#### 2. Two Differences from Discrete Prompts

- **Representation**:
  - Traditional prompts: natural-language text (discrete tokens), human-written and readable;
  - Prompt-Tuning: continuous embedding vectors (each "virtual token" is a free d-dim vector), machine-optimized and unreadable;
- **Training**:
  - Traditional prompts: manual design and trial-and-error (change the wording, observe);
  - Prompt-Tuning: the prompt is a learnable parameter optimized by gradient descent on the downstream task loss — "the prompt became a parameter".

#### 3. Family Position and Characteristics

- Family: Prompt-Tuning / P-Tuning(v1/v2) / Prefix-Tuning are all "continuous prompt" methods (P-Tuning uses a small reparameterization network to generate prompt embeddings; Prefix-Tuning adds per-layer prefix key-values);
- Parameter count: tiny (e.g., 20 virtual tokens × d dims, usually under one ten-thousandth of model parameters);
- Performance profile: **strong scale effects** — the larger the model (10B+), the closer prompt-tuning gets to full fine-tuning; small models show clear gaps (the practical difference vs LoRA, which is stable even on small models);
- Deployment advantage: multi-task serving needs one shared base + a lightweight soft prompt per task — switching tasks means switching prompt vectors, saving memory and cost.

#### 4. Limitations

- Underperforms LoRA on small models/hard tasks; continuous prompts are uninterpretable (their "content" can't be human-reviewed); out-of-distribution generalization is usually weaker than full fine-tuning.

</details>

**9. What Is a log prob, and How Do You Obtain the log prob of a Generated Token from the Logits?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

log prob (logarithmic probability) = the log of the probability the model assigns to a token: log p(token | context). It is the base quantity of RLHF/GRPO training, perplexity computation, and speculative-sampling verification (echoing the banked PPO log-ratio and PPL questions).

#### 2. Computation Steps (from logits to the target token's log prob)

1. **Forward to logits**: the model outputs a vocabulary-sized logits vector per position (unnormalized scores);
2. **log_softmax normalization**: apply log_softmax to the logits — numerically stable (subtract max, then log) — yielding the log probability of every vocabulary token;
3. **Gather**: index the log-probability vector by the actual generated token id — that value is the token's log prob at that position.

Pseudocode: `log_probs = log_softmax(logits)[token_id]`.

#### 3. Why the Log Space

- **Prevents underflow**: the product of probabilities over long sequences underflows (FP16/FP32) — in log space, products become sums;
- **Numerical stability**: log_softmax's stable implementation (subtract the max) avoids exponential overflow;
- Training needs log-domain quantities: PPO's ratio uses exp(log π difference) (numerically stable — see the banked PPO log-ratio question), and sequence NLL is a sum of per-token negative log probs.

#### 4. Where It Sits in Training Frameworks

verl / TRL GRPO-PPO implementations: one forward each for the policy and reference log_probs → difference, exponentiate for the ratio → into the clipped objective and the k3 KL estimate. **log-prob extraction is the first step of the whole RLHF training pipeline** — its numerical stability directly determines training stability.

</details>

**10. What Is Cross Attention, and How Does It Differ from Self Attention in the Sources of Query, Key, and Value?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

Cross Attention models **relations between two different sequences**: the Query comes from one sequence (e.g., the decoder's current state), while the Keys and Values come from another (e.g., the encoder's output) — the Q "queries" the other sequence's K to "fetch information" from it.

#### 2. The Difference from Self Attention

- **Self Attention**: Q, K, V all come from the **same sequence** — modeling dependencies among elements within one sequence (every position attends to others in the same sequence);
- **Cross Attention**: Q is **from a different source** than K/V — one sequence's "questions" query another sequence's "content".

#### 3. Typical Scenarios

- **Encoder-decoder translation**: each decoder layer cross-attends to the encoder output, "looking at" the source language while generating;
- **Multimodal fusion**: the text stream cross-attends to image features (ALBEF's multimodal encoder; Flamingo's gated cross-attention — echoing the banked ALBEF question: image-text fusion is text Queries querying image KVs);
- **Controllable generation**: text conditions as K/V steering image/video generation (Stable Diffusion's text cross-attention).

#### 4. Structural Details

- The K/V projections belong to the "queried side" — their output needs **computing once and caching** when the source sequence is unchanged (the encoder output is reused every decoding step);
- The Q projection belongs to the "querying side", updating per decoding step;
- Parameters and compute are isomorphic to self-attention — only the sources of Q and K/V are decoupled.

#### 5. Fitting the Banked Content

The self/cross distinction systematizes banked multimodal questions: ALBEF's fusion (cross-attention), Qwen2.5-VL's window attention (self-attention efficiency), Prefix LM's mask design (self/bidirectional mixing) — "where QKV comes from, what they see, and how to save compute" is the through-line.

</details>

