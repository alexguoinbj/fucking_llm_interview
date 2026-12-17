# 14.8 Mixed Practical Questions 2026-12-17 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. For a Support-Summary Task (Read Tickets, Classify, Generate a Report), How Many Agents Would You Use? Wouldn't Calling a Few Functions in Order Work Just Fine?**

<details>
<summary>💡 Show Answer</summary>

This question tests a key judgment: **multi-agent is not the default — it is an architectural decision with real costs**. The answer: for tasks like this, a single agent (or even zero agents) with sequential function calls is enough.

#### 1. Analyze the Task First (Read Tickets → Classify → Report)

- The three steps have **strictly linear dependencies**: classification needs ticket content, the report needs classifications;
- Each step's capability requirement is simple: read = tool call, classify = one LLM call (or none if rules suffice), report = one generation;
- The path is fully deterministic — there is no point where the model must autonomously decide what to do next.

Conclusion: **one agent (or zero) + sequential function calls** is the right design — calling a few functions in order doesn't just "work", it is the better solution.

#### 2. When Multi-Agent Is Actually Justified

Only three reasons justify splitting; check them against this task:

- **Context isolation**: a subtask's intermediate data is huge and unrelated to the main line (e.g., reading 5000 tickets for statistics — fan-out sub-agents each seeing only their shard);
- **True parallelism**: independent, slow subtasks (here the steps are serially dependent — no parallelism to exploit);
- **Role specialization**: independent perspectives that cross-check each other (a "report writer" and a separate "report auditor").

Only step one could possibly trigger (when ticket volume is huge); the rest have no case for splitting.

#### 3. The Cost of Multi-Agent (Why It Is Not the Default)

- Each agent re-reads shared context — tokens and latency multiply;
- Communication protocols, result merging, and error-propagation handling — coordination code exceeds business logic;
- Debugging shifts from one trace to distributed tracing;
- More failure modes (see the banked question on sub-agent failures).

#### 4. A Reusable Decision Framework

Ask three questions: linear dependencies or parallelizable? Would any subtask blow up a single context? Are there specialized roles needing isolation? All "no" → single agent + function calls; any "yes" → split only that dimension. "How many agents" is decided by task structure, not architectural fashion.

</details>

**2. In a Long Claude Code Session, Does Switching to a Cheaper Model Always Lower Total Cost? How Do You Account for Cache Scope, Input/Output Volumes, and Subsequent Success Rates?**

<details>
<summary>💡 Show Answer</summary>

No — **switching to a cheaper model does not always save money**, because of a commonly ignored coupling: the prompt cache is bound to the model. The ledger has four items:

#### 1. Cache Mechanics (the Prerequisite for the Math)

- Prompt cache hits require a byte-identical prefix: system prompt + tool definitions + history must match exactly;
- **Cache hits are model-bound**: switching to another model (even a different parameter version of the same one) invalidates the whole cache;
- Price structure (Claude-style): cache reads ≈ 10% of base input price, cache writes ≈ 125%, output is the most expensive.

#### 2. The Hidden Cost of Switching

The moment a long session switches models: **the entire context's cache is wiped**, and the next request re-reads all input at full price (thousands to hundreds of thousands of tokens × 100%), plus fresh cache-write fees. This one-time cost often exceeds the per-token savings — the larger the context and the more mid-session the switch, the bigger the loss.

#### 3. The Full Accounting Framework

For each option (stay / switch), compute total cost to session end:

- Σ(cache-read tokens × 10% + uncached input × 100% + output × output price + cache-write × 125%) × model unit price
- Key variables: **remaining session length** (the more turns left, the more the rebuild amortizes), **current context size** (bigger = harsher invalidation penalty), **unit-price gap** (bigger gap favors switching);
- Simplified rule: switch at **task boundaries** (a new subtask rebuilds cache anyway — zero extra penalty), never mid-session.

#### 4. The Most-Omitted Item: Success Rate

The cheaper model's hidden cost is not unit price but **quality**:

- Lower success rate → more retries per task (each retry pays full cost);
- Wrong results flow downstream → human-fix cost plus rework LLM calls;
- Use "effective cost = call cost ÷ task success rate": a model 50% cheaper but 30% less successful is effectively more expensive.

#### 5. Practical Advice

- Replay real session token statistics to simulate both options — never eyeball it;
- Design model tiering into the architecture: start new subtasks on the cheap model, escalate complex ones — task boundaries as switch points;
- Monitor post-switch success rates as a dynamic input to the ledger, not a static assumption.

</details>

**3. When a Browser Agent Processes Web Pages, How Do You Stop Huge DOM Content from Blowing Up the Context?**

<details>
<summary>💡 Show Answer</summary>

Modern pages serialize to several MB of DOM; stuffing it into the context is a guaranteed overflow. The solution matches the filesystem-workspace philosophy: **keep navigation indexes and the current viewport in context, never the full data**.

#### 1. Don't Feed Raw HTML: Use Semantic Representations

- **Accessibility tree instead of DOM**: element roles (button/link/textbox) + names + states — one to two orders of magnitude smaller and more directly useful for decisions (the agent needs "there is a clickable Submit button", not 300 lines of styling markup);
- Strip noise: hidden elements, ads, script/style nodes, decorative SVG are all filtered before entering context.

#### 2. Viewport and Interactivity Filtering

- Inject only **viewport-visible** or **interactive** elements; update incrementally on scroll;
- For long pages, provide "section TOC + current position" so the agent scrolls purposefully.

#### 3. Element-Number References (Compress the Interaction Representation)

- Assign numbers to interactive elements: `[42] button "Submit order"`; the model outputs "click [42]" instead of element paths or selectors — extremely short actions, and it sidesteps selector-drift failures.

#### 4. Retrieval-Style Access: DOM as a Queryable Resource

- Keep the DOM tree outside the context behind structured query tools (subtree lookup by CSS selector / semantics / text grep); the model reads local parts on demand;
- Same philosophy as the agent filesystem workspace: pointers in context, data on disk.

#### 5. Deltas and Compression

- **State diffs**: after each action, send only what changed (added/removed/modified elements), not the whole page;
- **Summarize huge static regions** into placeholders, expanding details locally when needed;
- In multi-step tasks, evict stale page snapshots promptly — keep the latest state plus key historical conclusions.

#### 6. Engineering Details

- iframes / Shadow DOM need recursive expansion or explicit marking;
- SPA dynamic rendering: snapshot after navigation/network idle to avoid half-rendered pages;
- Context-budget monitoring: single-snapshot token count is a first-class metric for browser agents; on breach, escalate compression automatically (viewport filter → summary → retrieval-style access).

</details>

**4. An Agent Task Sometimes Succeeds and Sometimes Fails — Which Run Does the Evaluation Report? How Do You Evaluate a Nondeterministic Agent? Does One Passing Run Count as Passing?**

<details>
<summary>💡 Show Answer</summary>

A single run has no statistical meaning for a nondeterministic system. The answer: **report the distribution, not a single run**; one passing run is not a pass. The protocol:

#### 1. Why the Nondeterminism Exists

- Sampling: decoding randomness at temperature > 0; even at temperature=0, provider-side parallel compute can inject nondeterminism;
- Environment: tool data changes (live prices, web content), external service jitter;
- Multi-agent: parallel subtask scheduling order affects shared state.

#### 2. What to Report: Three Complementary Metrics over N Runs

- **pass@1 (mean ± std / CI)**: average success rate — the direct proxy for user experience;
- **pass^k (all-k-pass rate)**: the reliability metric — for "must succeed every time" scenarios (payments, ticketing);
- **pass@k (at least one pass in k)**: the capability ceiling — whether a retry-capable system eventually completes.
- The three together are complete: high pass@1 with low pass^k means "capable but unreliable"; the reverse, "reliable but mediocre". Set N by variance: success rates near 0.5 have maximal variance — start with N=10–30 and give confidence intervals for key conclusions.

#### 3. Control What Can Be Controlled

- Uniform decoding settings (temperature, seed where supported), documented in the report;
- **Freeze the environment**: mock or snapshot external dependencies (same pages/API responses) to separate "model instability" from "environment instability" — only cases still flaky on a fixed environment are the model's fault;
- Stub time-sensitive data (fixed clock).

#### 4. Classify Flaky Cases Separately

Build a dedicated flaky set for "sometimes passes, sometimes fails": re-run on a fixed environment to sort "environment noise" from "genuine model variance"; the model-variance class is the direct input for reliability work (which task types, which failure modes).

#### 5. Version Comparison and Regression Calls

Version comparisons require significance testing (same tasks, same N, paired comparison) — "60% → 65%" at N=20 may be pure noise. Reports must disclose: run count, decoding settings, environment versions, statistical methodology. Production task acceptance may use majority voting or retry policies (echoing pass^k), but **the evaluation report itself always reports statistics** — single-run passes are meaningful only for deterministic systems.

</details>

**5. How Do You Handle a Failed Sub-Agent? On Network Timeouts or LLM Call Failures, How Many Retries and How Long a Wait? If Retries Still Fail, Does the Whole Task Fail?**

<details>
<summary>💡 Show Answer</summary>

Sub-agent fault tolerance is about **grading failures by type**, not a uniform "retry three times then error out". Four layers:

#### 1. First Classify the Failure: Retryable vs Not

- **Transient (retryable)**: network jitter, 429 rate limits, provider timeouts, temporary 5xx — retrying makes sense;
- **Deterministic (not retryable)**: argument validation failure, permission denial, content blocked by safety policy, an inherently uncompletable task — retrying only repeats the failure; escalate immediately;
- Judge by the **error type** (HTTP status, error codes), not by the bare fact "it failed".

#### 2. Retry Policy

- **Exponential backoff**: 1s → 2s → 4s (with jitter to avoid synchronized retries hammering the service), **capped at 3–5 attempts** — beyond that it isn't transient;
- **Timeout budgets**: each subtask has a wall-clock ceiling; cancel on breach (cancellable calls) and return partial artifacts — unbounded waiting is worse than failed retries;
- **Idempotency precondition**: retries are only safe if the sub-agent's side effects are idempotent (idempotency keys — see the banked question on concurrent creation and unique constraints);
- For rate limits, honor server hints (Retry-After).

#### 3. Retries Exhausted: Does the Whole Task Fail? — Not Necessarily; Each Subtask Has a Declared Failure Semantics

The orchestrator declares failure semantics **at task dispatch**, not ad hoc at runtime:

- **Critical**: failure fails the whole task — but end gracefully with "completed parts + failure reason", never a silent crash;
- **Skippable**: degrade — leave the section empty/default/marked "unavailable" and continue (e.g., an "extra statistics" subtask);
- **Retryable-with-alternative**: retry once via a different tool/model/prompt (counted as a fresh budget);
- The parent agent runs an **impact assessment** on subtask failure: does this block downstream steps?

#### 4. Resilience Infrastructure

- **Checkpoint and resume**: completed subtasks are persisted; recovery re-runs only the incomplete;
- **Budget isolation**: retry budgets (count/time/tokens) are accounted per subtask so one looping agent cannot burn the whole allocation;
- **Observability**: retry counts and failure-type distributions are first-class metrics — a sudden retry-rate spike on one error class signals upstream changes (service or prompt);
- **Human escalation**: exhausted critical subtasks go to humans — better than infinite retries or total abandonment.

</details>

**6. When an LLM's Output Is Guided by OCR Results, What Role Does the Rule Engine Play During Decoding?**

<details>
<summary>💡 Show Answer</summary>

Scenario: structured extraction from OCR text (invoices, forms, IDs). During decoding, the rule engine acts as a **dynamic constraint** — using what OCR has already recognized so that the model can only choose from legal candidates at every step.

#### 1. Concrete Mechanism

- **Constraints built from OCR output**: recognized field values, formats, and enum items form the "legal answer set" (invoice type restricted to recognized enums, amount forced to match the OCR digit string);
- **Stepwise candidate pruning**: at each next-token prediction, the rule engine combines with the model's logits to filter out token_ids violating the current constraint — the model doesn't generate freely, it chooses within the legal subspace;
- **Dynamic advancement**: as new tokens are emitted, the rule engine's state machine advances ("amount field has emitted the decimal point → next must be digits"), continuously steering later decoding;
- **Not a replacement**: the model still decides which field to fill and how to structure the output; rules only enforce that chosen values are legal.

#### 2. Difference from Static Constrained Decoding

Plain constrained decoding uses a fixed grammar (JSON Schema); here constraints **come from this input's OCR content** — each document has a different legal-value set: sample-level dynamic constraints.

#### 3. The Value

Extraction errors are intercepted at the decoding layer: every emitted field value must come from OCR results or a legal enum — hallucinated values become impossible. Accuracy improves not by a stronger model but by a cleaner candidate space.

#### 4. Limitations and Companions

- **Lock-in on OCR errors**: if OCR misrecognized something, the constraint locks the model onto the wrong value — low-confidence OCR fields should relax constraints (free model judgment) or emit an "uncertain" marker;
- **Constraint construction can itself err**: incomplete enum extraction excludes correct answers from candidates;
- **Pair with confidence tiers**: OCR confidence + constraint strength + model freedom as a three-level tiered design is the standard architecture for such extraction systems.

</details>

**7. What Are the Core Steps in the Typical Forward Flow of a Vision Transformer (ViT)?**

<details>
<summary>💡 Show Answer</summary>

ViT hands the image to a standard Transformer encoder as "a string of visual tokens". The forward flow has five steps:

#### 1. Patch Embedding: Cut the Image into Tokens

The input image is divided into fixed-size patches (commonly 16×16); each patch is flattened and linearly projected into a D-dim token — analogous to NLP embedding lookup, except the "words" come from image crops. Token count = (H/16)×(W/16) (a 224×224 input yields 196 tokens).

#### 2. Positional Encoding

The patch sequence carries no order information, so positional encodings are added (learnable 1D embeddings, or 2D sine encodings — 2D better expresses spatial structure).

#### 3. [CLS] Token (for Classification)

A learnable [CLS] token is prepended to aggregate global information after encoding (CLS-free variants instead average-pool all patch tokens).

#### 4. L Layers of Transformer Encoder

Standard encoder stacks: multi-head self-attention (global, all-pairs interaction) + FFN, each block with residual connections and LayerNorm. Image tokens use no causal mask — unlike NLP decoding, ViT is a purely bidirectional encoder.

#### 5. Globalization + Head

Take the final [CLS] representation (or global average pooling) and attach a linear head (a classification head in pretraining; swapped for detection/segmentation necks downstream).

#### 6. Key Differences from NLP Transformers

- The "tokenizer" is crop + linear projection, not BPE;
- Positional encoding is 2D-structure-aware;
- No decoder, no causal mask;
- Diverse pretraining objectives (supervised classification, MAE-style masked reconstruction, CLIP-style image-text contrastive).

#### 7. Where Efficiency Modifications Plug In

Standard ViT global attention is O(N²) with token count growing quadratically with resolution — exactly the bottleneck addressed by the banked Qwen2.5-VL window-attention question: mostly-local windows plus a few global layers.

</details>

**8. In FP16 Training, Why Does Data Preprocessing Also Affect Overflow Problems?**

<details>
<summary>💡 Show Answer</summary>

#### 1. First, the Numeric Constraints of FP16

FP16 (half precision) has a narrow dynamic range: max ≈ 65504, smallest normal ≈ 6×10⁻⁵ — orders of magnitude tighter than FP32. Overflow (>65504 → inf) and underflow (gradients below ~6e-8 → 0) are both easy to hit, and **inf/NaN propagate along the computation graph, poisoning the whole network**.

#### 2. Why Preprocessing Affects Overflow "Layers Away"

- **Unnormalized inputs**: pixel values 0–255 or huge business features enter the network directly — layer one already computes "big numbers × big weights"; activations can approach the ceiling immediately, and residual accumulation plus multi-layer amplification keeps growing them until something crosses 65504;
- **Distorted feature distributions**: unstandardized long-tail features shift activation distributions, amplifying fp16's boundary effects;
- **Target magnitude**: large-valued regression targets (e.g., revenue prediction) produce huge losses and overflowing gradients — loss design is part of preprocessing;
- **Multiplicative paths**: gradients are products of per-layer Jacobians; an input-scale problem biases the whole chain toward overflow (and underflow in the opposite direction — which is why loss scaling exists).

#### 3. Preprocessing-Side Countermeasures

- Standardize/normalize inputs (beyond BN/LN — do it in the data pipeline too);
- Clip outliers, transform long-tail features (log/binning);
- Scale regression targets to comparable magnitudes (or use relative losses);
- Training-side companions: dynamic loss scaling (magnify loss so small gradients avoid underflow), gradient clipping (against overflow), or switch to BF16 (same exponent width as FP32 — wide range, usually no loss scaling needed, at the cost of fewer precision bits).

#### 4. Diagnosis

Monitor activation/gradient histograms per layer (max/std over steps); when inf/NaN first appears, trace upstream — most fp16 overflows trace back to "some layer's input distribution", whose upstream is usually the data preprocessing.

</details>

**9. How Do RAG and Agent Differ in Technical Core, Knowledge-Update Approach, Reasoning Mechanism, and Typical Architectures?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Technical Core

- **RAG**: a retrieve-then-generate pipeline — the core problem is "how to put the right knowledge into the context at the right time" (chunking, retrieval, reranking, injection);
- **Agent**: an autonomous decision loop — the core problem is "how to make the model plan, act, and self-correct from feedback" (planning, tool calls, memory, reflection).

#### 2. Knowledge-Update Approach

- **RAG**: knowledge lives in an **external index**; updating = updating the knowledge base (rebuild/incremental indexing), model untouched — its biggest advantage in knowledge freshness;
- **Agent**: the supposed "autonomous evolution" actually rests on three things — in-session context (short-term), a memory system (cross-session), and parameter updates (training, costly and rare); in practice an agent's knowledge updates also rely mainly on external storage (memory/tool returns), so this dimension is more "the same strategy, differently packaged" than a fundamental opposition.

#### 3. Reasoning Mechanism

- **RAG**: typically single-pass (retrieve once, generate once); advanced forms (query rewriting, multi-route recall, iterative retrieval) are still **limited, predefined loops**;
- **Agent**: multi-step decision chains — step count, order, and tool usage decided by the model at runtime (ReAct loops, Plan-and-Execute), strongly nondeterministic.

#### 4. Typical Architectures

- **RAG**: Naive RAG (vector recall → stuff context → generate) → Advanced RAG (query rewriting, hybrid retrieval, rerank) → Modular RAG (composable components);
- **Agent**: LLM + planner + tools + memory (ReAct / Plan-and-Execute / multi-agent collaboration).

#### 5. The Modern View: Fusion, Not Opposition

The boundary is dissolving — **Agentic RAG** turns retrieval into one of the agent's tools, with the agent deciding when to retrieve, what to query, and how many rounds; Deep-Research-style systems are Agentic RAG in full form. Selection returns to the task: **fixed Q&A, frequently updated knowledge, controllable and cheap → RAG; open-ended tasks, multi-system collaboration, unpredefinable paths → Agent (with RAG embedded as one capability)**.

</details>

**10. In Batched Image-Text Contrastive Training, Why Can the Labels Simply Be Sequential Indices from 0 to batch_size−1?**

<details>
<summary>💡 Show Answer</summary>

This is the standard implementation trick of CLIP-style contrastive learning — in essence, **the diagonal of the similarity matrix is exactly where the positive samples sit**.

#### 1. Building the Matrix

A batch holds N paired (image, text) samples: stack image embeddings into I (N×d) and text embeddings into T (N×d). The similarity matrix S = I·Tᵀ (N×N), where S[i][j] is the cosine similarity between image i and text j.

#### 2. Why the Diagonal Is the Correct Answer

The data is arranged so "the i-th image pairs with the i-th text" (this is the dataloader's duty: both must share the same shuffle indices), therefore:

- Row i of S: the correct match is column i (the diagonal), and the other N−1 entries are negatives;
- Row i of Sᵀ: same logic — both directional losses (image→text and text→image) can **share the same labels = arange(N)**, applying cross-entropy over S and Sᵀ respectively.

#### 3. Preconditions (Where Bugs Live)

- **Pair alignment**: the image and text batches must be strictly same-ordered — an unsynchronized shuffle in the data pipeline mislabels everything (the loss looks normal while the model silently learns wrong pairings);
- **In-batch dedup**: if the batch contains semantically identical samples (one text paired with two images), diagonal labels punish true positives as negatives — dedupe or use multi-positive handling.

#### 4. Connection to Distributed Training (see the banked all-gather question)

Across GPUs, all-gather turns S into a (kN)×(kN) global matrix; labels remain the globally diagonal arange(kN) — provided every GPU's pairing indices are consistently aligned within the full batch.

#### 5. Additional Details

- Scale the similarity matrix by temperature τ before cross-entropy (temperature shapes sharpness);
- Datasets with "one image, many texts" (or vice versa) cannot use plain diagonal labels — positives form blocks, not a diagonal; use block labels or multi-positive losses.

</details>

