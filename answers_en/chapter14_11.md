# 14.11 Mixed Practical Questions 2026-12-20 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. With a Reranker in Place, Do You Still Need to Optimize Embeddings? How Should Their Relationship Be Understood?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Core Conclusion: Yes — Rerank Is Precision Ranking, Not a Substitute for Recall

The reranker can only pick and order candidates **already in the recalled pool**; embeddings (and chunking) decide whether the correct document **enters the pool at all**. They are serial multipliers:

Final quality ≈ recall quality (embeddings/chunking) × precision quality (rerank)

A low value in either drags the whole system down — this is "upstream defects cannot be fixed downstream" made concrete in RAG's layers (same principle as the banked index-effectiveness question).

#### 2. Why "Rerank Means Skip Embedding Work" Is an Illusion

- **Coverage has no fix**: recall is a hard ceiling. If the correct document was never recalled, the reranker cannot conjure it — the pool contains no right answer, and even the best reranker picks the tallest dwarf;
- **Latency and cost penalties**: compensating weak embeddings with "larger top-k + stronger rerank" pushes more candidates into precision ranking — cross-encoder reranking costs far more per candidate than recall, so this path is cost-unsustainable;
- **Rerankers degrade on noisy pools**: when the pool's garbage density is high, even the reranker gets confused by "similar-but-irrelevant" chunks — ranking quality falls as the pool worsens.

#### 3. Acknowledge Rerank's Mitigation, Though

- With a moderately larger pool (say top-50), correct documents recalled by a mediocre embedding are probably in the pool, and the reranker can lift them — so weak embeddings are not unusable, just **capped and expensive**;
- The realistic trade-off: ship a reranker first for quick relief, then plan embedding optimization (model swap/domain fine-tuning/query rewriting).

#### 4. Decision Method: Measure First, Then Choose the Layer

- **recall@k insufficient** (correct document missing from top-k) → optimize the recall layer: embedding model, chunking, query rewriting;
- **recall fine but precision poor** (correct document in the pool but ranked low) → optimize the rerank layer: swap reranker, train with hard negatives;
- Both layers need their own metrics to locate the bottleneck — end-to-end accuracy alone cannot distinguish "never recalled" from "never ranked well".

</details>

**2. What Is the Purpose of Chunk Overlap in Document Chunking, and How Should the Overlap Ratio and chunk_size Be Determined?**

<details>
<summary>💡 Show Answer</summary>

#### 1. What Overlap Does: Insurance for Cutting Boundaries

A chunk boundary can cut right through the sentence that contains the answer — the retrieved chunk holds half a sentence, evidence incomplete. Overlap gives neighboring chunks a shared stretch of text: **boundary content exists as a complete copy in both chunks**, so whichever side is retrieved, the evidence is intact.

#### 2. Determining the Overlap Ratio

- Empirical range: **10%–20%** of chunk_size (e.g., 50–100 tokens of overlap for 512-token chunks);
- Lower bound rationale: the overlap must cover **at least one complete sentence/semantic unit** — half a sentence of overlap is pointless;
- Cost of too large: storage and index bloat (the same content indexed repeatedly), duplicate candidates (several near-identical chunks hit together, wasting top-k slots and context budget);
- Cost of too small: boundary breakage persists and the overlap is decorative.

#### 3. Determining chunk_size

- **Lower bound**: big enough to hold one complete semantic unit (a paragraph / a subsection / one full Q&A pair);
- **Upper bound**: retrieval precision and generation budget — oversized chunks dilute the embedding across multiple topics (the vector loses focus, semantic matching degrades) and crowd the generation context window;
- Empirical range: 256–1024 tokens for prose; adjust by content type — narrative text runs larger, code/tables/FAQs smaller;
- **Grid-search on an eval set**: with recall@k / MRR as the target, experiment across the (chunk_size × overlap) grid — parameters come from experiments, not guesses.

#### 4. Relation to Chunking Strategy: Overlap Is a Patch, Not the Plan

- Fixed-size chunking + overlap is a remedy for "cutting anywhere"; **structure-aware chunking** (by heading hierarchy, sentence boundaries, semantic completeness) reduces the dependence on overlap at the source;
- Special content shouldn't be hard-cut with overlap: tables by row groups, code by function, markdown by heading (see the banked parent-child chunking question);
- Engineering note: changing chunk_size or overlap requires a **full index rebuild** (old vectors no longer correspond to the new chunks) — a real cost item to schedule.

</details>

**3. Claude Code Already Has Auto Mode for Automatic Approval — Why Is a Sandbox Still Necessary?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Essential Difference: Approval Is a Judgment; a Sandbox Is a Boundary

- **Auto Mode (automatic approval)** solves "humans don't click confirm for every action" — it is a **judgment layer**: a model/rules decide "is this operation safe" and let safe ones through;
- **A sandbox** solves "how big is the blast radius when something goes wrong" — it is a **physical boundary**: filesystem isolation, network isolation, process isolation, limiting what operations can reach.

Key insight: **they are orthogonal**. Approval answers "should this be done"; the sandbox answers "if it's done, how bad can it get".

#### 2. Why Auto Approval Cannot Replace the Sandbox

- **Approval judgments err**: automatic approval relies on models/rules; misjudgment is a probability, not an impossibility — dangerous commands will occasionally be judged safe;
- **Prompt injection can fool the approver too**: malicious content (web pages, code comments, documents) steering the model toward dangerous operations deceives the same model making the approval — the judgment layer can be bypassed as a whole;
- **Defense in depth**: security architecture demands layers that do not depend on each other — permission rules (allowlist/denylist) are the logical boundary, the sandbox the final physical boundary; no single layer failing should cause catastrophe;
- **The math of blast radius**: an approval mistake costs the operation's true destructive power (deleting a database, exfiltrating data, irreversible overwrite); inside a sandbox the cost is confined to an isolated, disposable, rebuildable environment.

#### 3. The Analogy

A plane has autopilot (auto approval) yet still needs physical engine redundancy and a black box (sandbox) — automation lowers the probability of human error; the sandbox lowers the scale of any single disaster. **Probability protection and magnitude protection are two different dimensions**.

#### 4. Practice: Layers from Logical to Physical

1. **Approval layer**: confirmation for dangerous operations (human or automatic judgment);
2. **Permission layer**: allowlist/denylist rules (e.g., permissions.deny for specific paths/commands);
3. **Sandbox layer**: filesystem/network/process isolation (writable paths limited, egress blocked, resource quotas);
4. **Backstop layer**: backups and rollback (last resort).

Each layer guards against a different class of mistake — Auto Mode and the sandbox are not either/or; they are two links in one defense chain.

</details>

**4. The First Retrieval Returns Five Chunks That Are All Noise — What Should Happen Next in the System?**

<details>
<summary>💡 Show Answer</summary>

This question tests **behavior design on retrieval failure** — it decides whether the system is a "reliable product" or a "hallucination machine". What should and shouldn't happen when all five chunks are noise is very concrete.

#### 1. What Should Happen (a Well-Designed Behavior Chain)

- **Step 1 — detect "no valid evidence"**. Signals come from the rerank layer: overall low rerank scores (top score below an absolute threshold), small gaps between top results (no significantly relevant one), low keyword overlap between query and candidates;
- **Step 2 — query-level self-rescue** (bounded):
  - Query rewriting: synonym expansion, colloquial-to-formal, splitting complex questions into sub-queries;
  - HyDE-style supplement: generate a hypothetical answer first and re-retrieve with its embedding;
  - Path switch: change hybrid-retrieval weights, widen the recall range;
- **Step 3 — still no evidence → refuse and explain**: "No relevant information found in the knowledge base", plus constructive guidance (add context, rephrase, escalate to human/external search).

#### 2. What Should NOT Happen (Two Failure Modes)

- **Feeding the noise to the LLM and forcing an answer**: the model will fluently fabricate over irrelevant context — a direct hallucination production line;
- **A silent empty result**: just "no results found" — the user cannot tell "the system is broken" from "it truly doesn't exist".

#### 3. Designing the Detection Signals (How to Judge "All Noise")

- **Absolute threshold**: rerank top score < τ (calibrated on a labeled set);
- **Relative signals**: top-1 ≈ top-5 scores (no standout), flat score distribution;
- **Support verification**: faithfulness of a preliminary answer against the candidates below threshold — one more check after generation;
- Fuse multiple signals; a single threshold over-punishes legitimate queries that naturally score low.

#### 4. Engineering: the Retrieval Quality Gate

Make "was retrieval effective" a **branch node** in the pipeline: pass → normal generation; fail → rewrite → re-retrieve (bounded rounds) → still failing, route to refusal/human escalation. The traffic share of each branch is a first-class metric — a sudden spike in refusal rate usually means the index or the query distribution broke.

#### 5. Evaluation

Build a dedicated "answer-not-in-corpus" eval subset and measure **refusal accuracy** (rightly refusing unanswerable queries) and **false-refusal rate** (wrongly refusing answerable ones) — these two directly characterize behavior quality at the retrieval-failure boundary.

</details>

**5. How Do You Know Your Agent's Memory System Is Correct? How Should It Be Evaluated?**

<details>
<summary>💡 Show Answer</summary>

"Correct" must be measurable. Memory-system evaluation has four dimensions — writing, retrieval, updating, and end-to-end — each with its own test methods.

#### 1. Four Evaluation Dimensions and Metrics

- **Write quality**:
  - Key-information extraction recall — did it remember what should be remembered (preferences, facts, commitments extracted into memory)?
  - Mis-write rate — did it avoid remembering what shouldn't be (transient remarks or jokes treated as lasting preferences)?
  - Write accuracy — extracted memories semantically match the original (no extraction hallucination);
- **Retrieval quality**:
  - Relevant-memory hit rate — was the needed memory recalled (new session on a related topic, past preferences injected)?
  - Noise contamination rate — were irrelevant memories stuffed into context (crowding the window and misleading answers)?
- **Update correctness**:
  - Conflict handling — after user info changes (kids: 2 → 3), old memory is updated rather than coexisting;
  - Forgetting and dedup — the store doesn't bloat unboundedly; TTL/down-weighting works as expected;
- **End-to-end behavior**:
  - Cross-session consistency — a preference stated last session actually applies now;
  - Net memory benefit — task success rate with memory vs without (memory is a costly asset; retrieval noise is negative yield).

#### 2. Test Methods

- **Golden session sets**: scripted multi-turn sessions with per-step memory-state assertions — "after this turn the store should contain X and not Y"; new-session openings assert "Z should be injected";
- **Trajectory replay**: replay real historical sessions against human-annotated memory expectations (write/skip/update);
- **Adversarial tests**: deliberately construct conflicting info, similar-but-different preferences, time-varying facts — verify update and conflict-resolution logic;
- **A/B comparison**: run the same eval set with memory on vs off — quantify the net benefit and expose "errors introduced by memory".

#### 3. Common Failure Modes (What Evaluation Must Catch)

- **Written but unused**: writes fine, retrieval never wired into the context;
- **Used wrongly**: stale memory overrides the user's new input (old preference beating a new instruction);
- **Written wrongly**: extraction hallucinations (memories of things never said).

#### 4. Long-Term Operations

Two online monitors: memory hit rate (retrieval side) and "memory-related negative feedback" (user corrections like "that's not what I said") — the latter is the direct signal of memory errors; plus store-size and entry-age distributions to watch bloat.

</details>

**6. What Core Modules Make Up ALBEF's Architecture, and What Is Each Module's Responsibility?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Three Core Modules

ALBEF (ALIGN before Fuse, 2021) consists of three parts:

- **Unimodal encoders**: an image encoder (ViT-B/16) and a text encoder (BERT-base) extract unimodal features and global representations — the foundation of the "align" stage;
- **Multimodal encoder**: a 6-layer Transformer using **cross-attention** (image tokens injected as Keys/Values into the text stream) to fuse the modalities, modeling fine-grained image-text interaction and carrying tasks like image-text matching (ITM);
- **Momentum encoders**: slowly-updated (EMA) copies of the unimodal encoders, producing steadier features and **pseudo-labels** for momentum distillation.

#### 2. The Core Idea: ALIGN Before Fuse

- Fusion-first architectures (stuffing image tokens straight into BERT) perform cross-modal attention on low-quality representations — before the modalities are aligned, fusion is inefficient;
- ALBEF's order: **first align the unimodal representations into one semantic space via contrastive learning**, then let the multimodal encoder fuse on top of that aligned basis — cross-attention now operates on already-similar features, so it learns more easily and effectively.

#### 3. Why Momentum Distillation

Weak image-text annotations (alt-text often mismatches the image) are the pain point — training ITM as hard classification on noisy labels teaches the model wrong. The momentum encoders (slowly updated, stable predictions) produce pseudo-labels as **soft targets** with less noise — a targeted design for the "web data annotations are inherently noisy" reality.

#### 4. Legacy

The trio "contrastive alignment → cross-modal fusion → momentum distillation" became the base paradigm for subsequent multimodal models — the BLIP/BLIP-2 line directly inherits and extends it (BLIP adds caption generation; BLIP-2 adds Q-Former bridging to frozen LLMs).

</details>

**7. What Are the Core Steps in the Implementation Flow of Window Attention?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Seven-Step Implementation Flow

1. **Linear projection**: the input sequence maps through W_Q/W_K/W_V into Queries, Keys, Values;
2. **Window partitioning**: the sequence is split into S/w local windows of size w (for vision, a 2D grid: H/wh × W/ww);
3. **In-window attention scores**: each window computes Q·Kᵀ/√d independently — no interaction across windows;
4. **In-window masking**: masks over padding positions (or cross-window positions in shifted-window variants) block invalid interactions;
5. **In-window softmax**: normalize to attention weights (softmax within each window is equivalent to zero weight outside it);
6. **Weighted aggregation**: the weights sum the window's Values;
7. **Concatenate/write-back**: window outputs are placed back at their original positions to form the full output sequence.

#### 2. The Complexity Ledger

Global attention O(N²) → window attention O(N·w) (N sequence length, w window size; linear in N for fixed w); memory likewise drops from an N×N matrix to N×w.

#### 3. Key Variants and Details

- **Shifted windows (Swin-style)**: fixed partitioning isolates windows completely (no cross-window dependencies learned); shifting the grid by half a window each layer lets information flow across windows;
- **Global tokens as backstop**: a few layers or special tokens ([CLS], register tokens) keep global attention for whole-sequence integration (Qwen2.5-VL's "few global layers" design);
- **2D partitioning**: visual tokens are windowed by spatial grid, not 1D order — preserving spatial locality.

#### 4. Relation to FlashAttention: Orthogonal and Stackable

Window partitioning is a **logical-layer** optimization (restricting who attends to whom); FlashAttention is an **implementation-layer** optimization (the same computation, faster and leaner) — they stack (FlashAttention kernels inside each window).

#### 5. Limitation

In-window isolation means cross-window dependencies are built only indirectly via shifts/global layers/depth — tasks needing direct head-to-tail interaction over very long ranges still require global attention supplements.

</details>

**8. When Evaluating a Coding Agent, Beyond Whether the Final Tests Pass, Which Process Dimensions Should Supplement the Evaluation?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Why "Tests Pass" Is Not Enough

- Incomplete coverage: the code may merely **overfit the known test cases** (hardcoded boundaries, pinned expected values) and break on new data;
- Quality is invisible: tests don't check code quality — bad smells, security holes, and performance traps all hide behind "tests pass";
- The process is invisible: detours, duplicated effort, and dangerous moves (editing unrelated configs to make a test pass) happen mid-flight;
- Maintainability: code that runs today but nobody can maintain is also a failure.

#### 2. Two Supplementary Process Dimensions

#### Dimension One: Static Code Quality (Rule-Engine Automated)

- **Complexity**: cyclomatic complexity, function length/nesting depth;
- **Duplication**: copy-paste-style implementations (a common agent bad habit);
- **Conventions and readability**: naming, comments, style consistency (lint rules);
- **Security**: SAST static security scanning (injection, hardcoded secrets, unsafe dependencies);
- **Performance anti-patterns**: obvious O(n²) misuse, N+1 queries, etc.

#### Dimension Two: Model-Based Behavior-Trajectory Evaluation (LLM-as-Judge)

- **Tool-use reasonableness**: are tool choices and ordering sensible, is there excessive trial-and-error;
- **Process efficiency**: step count and token spend relative to task complexity;
- **Spec compliance**: intermediate artifacts meet task requirements (not surface-correct via detours);
- **Risky-action review**: modifications or dangerous commands outside the task scope.

#### 3. Organizing the Metrics

- Compute **Result score + Process score** separately and report both — preventing the "good outcome hides everything" masking effect;
- When weighting process dimensions into a single process score, weights follow business priorities (security > conventions > style);
- Combine with the banked 12-17 nondeterministic-evaluation protocol: process scores also need multiple runs and distributions.

#### 4. The General Lesson

The coding-agent evaluation matrix spans two axes — "execution result (Result) × execution process (Process)". Evaluating only Result systematically rewards implementations that "pass tests but are unmaintainable and unsafe" — which in production is more dangerous than a failing test.

</details>

**9. When Fine-Tuning with LoRA, Why Can't the Learning Rate Simply Reuse the Pretraining Setting?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Mechanism: A Completely Different Optimization Target

Pretraining updates **all parameters** (billions, adjusted by tiny steps), with the learning rate (e.g., 1e-5) designed for "massive parameters × small steps". LoRA trains only the **newly added low-rank matrices A/B** (typically 0.1%–1% of all parameters) while the base model stays frozen — the optimization geometry is entirely different:

- LoRA parameters start from zero/small init (B is zero-initialized, so initial output is zero) and must build the adaptation from scratch;
- With few trainable parameters, the same learning rate produces a **much smaller total update per step**;
- Reusing 1e-5: the low-rank parameters move too slowly, the task adaptation is insufficient (underfitting) — training loss drops slowly and gains are muted.

#### 2. Practical Values

- Common LoRA learning rates: **1e-4 ~ 3e-4** — roughly one order of magnitude above full-parameter SFT (1e-5 ~ 2e-5);
- Values interact with rank and the alpha scaling: alpha/r is the effective scale factor, equivalent to changing output magnitude — tune one at a time;
- Too high: the low-rank parameters overfit small datasets and worsen catastrophic forgetting (the frozen base is still indirectly affected via shifted activation distributions).

#### 3. Related Details

- **Per-module learning rates**: attention vs FFN LoRA branches and embedding-adjacent modules differ in sensitivity;
- **Warmup and scheduling**: small-parameter optimization is more sensitive to warmup (unstable early gradient directions);
- **Quantized bases (QLoRA)**: 4-bit base weights add gradient noise — learning rate and rank usually need further adjustment.

#### 4. The General Conclusion

**PEFT hyperparameters cannot be copied from full-parameter training** — the trainable subset differs in scale, initialization, and objective. For any parameter-efficient method (LoRA/Prefix/Prompt Tuning), re-search the learning rate (a small grid scan suffices; LoRA tuning costs far less than full fine-tuning).

</details>

**10. What Is a Code Reasoning Task, and How Does It Differ from Common Code Generation or Completion Tasks?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

Code Reasoning is inference around **code execution logic**, in typical forms:

- **Forward execution simulation**: given code + input, predict the output ("what does this program print");
- **Backward reasoning**: given code + output, infer a satisfying input ("what input makes it return True");
- Intermediate forms: predicting intermediate variable states, judging boundary-condition behavior, locating the root cause of a bug.

#### 2. Differences from Generation/Completion

- **Opposite direction**: generation/completion goes "natural-language intent → code", testing syntax mastery and pattern matching; Code Reasoning goes "code → execution result", testing **step-by-step simulation** of control flow, data flow, and boundary conditions;
- **Different capability nature**: generation can ride on "seen patterns" (idioms from training corpora); Code Reasoning must **precisely simulate execution state in context** (variables changing per line, loop unrolling, recursion stacks) — no pattern shortcut exists;
- **Different error modes**: generation errors are "the written code is wrong" (catchable by tests); reasoning errors are "an intermediate state was computed wrong" and they **cascade** (one step wrong, everything after is wrong).

#### 3. Why It Matters

- It is the **reasoning foundation** of code ability: test generation (predicting execution outcomes), bug localization (simulating where behavior diverged), and code review (understanding actual behavior, not surface syntax) all require execution-logic simulation;
- Benchmarks (CRUXEval-style input/output prediction) use it to measure a model's **depth of code understanding** — closer to real engineering ability than "can generate plausible-looking code".

#### 4. Difficulty and Training

- Hard parts: state tracking through loops/recursion, interleaved multi-variable data flow, implicit type conversions, boundary conditions — longer simulation chains mean higher mid-chain error and cascade probability;
- Relation to CoT: naturally suited to chain-of-thought (explicitly simulating execution state step by step, "after loop i, x = …");
- RL connection: results are verifiable (run it and see), making it an ideal domain for verifiable-reward RL (echoing the banked DAPO/long-CoT RL question — the training signal for long reasoning chains serves exactly such tasks).

</details>

