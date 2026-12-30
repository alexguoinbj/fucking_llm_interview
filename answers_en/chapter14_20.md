# 14.20 Mixed Practical Questions 2026-12-30 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. Does RAG Do Knowledge Extraction? What Is Extracted and How Is It Used for Retrieval?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition: Extracting Structured Knowledge from Documents

Knowledge extraction in RAG means pulling **structured knowledge** — entities, relations, attributes, events — from unstructured/semi-structured documents, forming a structured knowledge layer (knowledge graph, structured tables) used alongside vector retrieval.

#### 2. What Is Extracted

- **Entities**: people, organizations, products, locations, times (key objects in documents);
- **Relations**: semantic relations between entities ("Company A acquired Company B", "Product X depends on component Y") — in triple form;
- **Attributes and events**: entity attribute values (release time, version), events (who did what when);
- **Structure-preserving extraction**: tables to structured data, heading hierarchy to outline trees.

#### 3. How (the Modern Mainstream: LLM Extraction)

- **Schema design first**: define the entity types and relation types to extract (aligned with business queries — how users will search);
- **LLM extraction**: extract entities/relations/events from chunks per schema with structured-output constraints, replacing the traditional NER + relation-extraction two-stage pipeline;
- **Entity disambiguation and merging**: normalize multiple spellings ("Qwen" vs "Tongyi Qianwen") to canonical IDs; merge across documents;
- **Loading**: structured knowledge into graph/relational stores; linked by ID to vector indexes and source chunks.

#### 4. How It Serves Retrieval

- **Hybrid retrieval**: vector (semantic) + structured filtering (entity/time/type metadata) + graph traversal (multi-hop links — see the banked graph-reranking question);
- **Exact queries**: "Who did Company X acquire" — exact relational queries hit the structured knowledge instead of fuzzy vector matching;
- **Augmented generation**: hit entities' linked subgraphs are provided to the LLM as structured context.

#### 5. Trade-offs and Risks

- Extraction has costs (large LLM call volume) and quality risks (**extraction hallucination** — nonexistent entities/relations): extracted results need sampled acceptance (echoing the banked unified-parsing acceptance question);
- Not every RAG needs knowledge extraction: pure semantic QA works with vector retrieval; invest only when multi-hop and exact-relational queries dominate.

</details>

**2. Best-of-N (Run Five Times, Pick the Best) vs Multiple Agents Working in Parallel and Voting — What Scenarios Fit Each, and How Do You Choose?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Two Parallel Strategies

- **Best-of-N (pick the best)**: run the same task N times (different models/temperatures), and a **scoring mechanism** picks the best output — the key is having "a reliable judge";
- **Parallel branches + voting**: N branches independently complete the subtask; results merge by majority vote or field merging — the key is "independent branches and comparable results".

#### 2. Selection Criteria (by Task Nature)

- **Unique correct answer, machine-verifiable → Best-of-N + verifier**: code generation (run tests, keep passing ones), math (verify the answer), tasks with acceptance assertions — the verifier judges directly, no subjective comparison;
- **No unique standard, but the majority is near-correct → voting/self-consistency**: reasoning problems (majority answer), open analysis (majority conclusion direction) — the standard self-consistency usage;
- **Branches own different dimensions → field-level merging**: branches don't conflict and cover different aspects (merged per schema field ownership — see the banked conflict-merging question);
- **When the scorer is unreliable → voting beats BoN**: BoN's fatal dependency is "the judge can tell good from bad" — with a biased scorer, BoN picks what "looks good", while majority signals are more robust.

#### 3. Costs and Trade-offs

- Both cost N× tokens; BoN additionally needs scoring calls (LLM judge or test execution);
- BoN's ceiling is set by "judge quality"; voting's ceiling by "branch diversity" — overly similar branches vote alike (same model, same temperature → similar errors);
- Improving voting effectiveness: inject diversity across branches (different models, different prompt perspectives, different tool paths).

#### 4. Linking to Reasoning Models

Self-consistency (multi-sample voting) for reasoning problems remains a classic even in the reasoning-model era: for high-value decisions, "multiple reasoning paths + voting" is still more reliable than a single long inference (complementary to the banked overthinking question: N short inferences often beat one overlong one).

</details>

**3. The Scholar Tool Returned Papers — How Do You Judge Whether They Are Truly Relevant to the Question? Do You Just Use Them in Semantic Scholar's Return Order?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Core Principle: Tool Return Order ≠ Relevance to Your Question

Semantic Scholar/API return order is decided by its internal ranking (citations, time, its own matching algorithm) — **that ordering takes no responsibility for your specific question**. Adopting results in return order outsources "relevance judgment" to a third party that doesn't know your task.

#### 2. The Vetting Flow (Per Result)

- **Relevance re-evaluation**: score each candidate's title + abstract against the original question (LLM judgment or rule matching: key-concept coverage, research-question overlap, method relevance);
- **Metadata corroboration**: publication time (freshness requirements), venue authority, citation count (auxiliary signal only, not the primary criterion);
- **Authenticity checks**: DOI/ID resolvable, abstract consistent with title — guarding against wrong or hallucinated entries (APIs occasionally return nonexistent records);
- **Dedup and merge**: preprint vs published versions deduped; same-team series merged.

#### 3. Common Traps

- **The citation-count trap**: high citations ≠ relevant to your question (surveys and hot papers are heavily cited but may not contain your needed mechanism details);
- **The title-similarity trap**: keyword overlap but different research questions (same method name, different applications);
- **Freshness misalignment**: in fast-moving fields, heavily cited old papers may be superseded — combine with recent literature.

#### 4. Engineering Implementation

- Relevance filtering as a post-processing layer over tool results (score + threshold);
- Low-relevance results are **flagged, not silently dropped** (giving the model the signal "no better source exists" so it can declare limited evidence);
- The principle generalizes to all tools: **every tool result must pass a "relevance to the current task" vetting** — the tool finds candidates; the agent judges value.

</details>

**4. The Tool-Call Arguments Are Also Streamed Token by Token — How Should You Handle Them?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Problem: Parsing While Streaming Fails

In streaming function calling, the tool-call arguments (a JSON string) are also **emitted in slices** — each slice is only a fragment, so direct `json.loads` fails with incomplete JSON. Yet the product wants to show in real time "which tool the model is calling and with what arguments".

#### 2. Approaches

- **Option 1: Buffer until stream end, then parse (simple, reliable)**: accumulate all argument slices; after `finish_reason` arrives, `json.loads` and execute the tool;
  - Downside: the user doesn't see "which tool is being called" during generation — slightly worse UX;
- **Option 2: Incremental parsing (partial JSON parsing)**: use a tolerant incremental JSON parser (complete-and-repair incomplete JSON, then parse), extracting arrived fields in real time — the UI shows "querying order #123…" live; the best experience;
  - Mainstream frameworks have this built in (OpenAI streaming function-call argument deltas, partial-json-style SDK utilities);
- **Option 3: Separate display from execution**: UI display can be real-time (partial arguments are fine to show), but **tool execution must wait until the argument stream completes and passes schema validation** — executing on partial arguments is a serious error (arguments may still change).

#### 3. Key Notes

- **Slice accumulation**: arguments arrive as deltas and must be accumulated in order (SDKs usually concatenate automatically; handle it in self-implemented streaming);
- **Validation first**: pre-execution schema validation is non-negotiable — streamed concatenation can have boundary bugs;
- **Nested JSON**: when argument values contain JSON strings themselves (payload fields), incremental parsing must handle nesting and escaping correctly.

#### 4. The Principle

**Display can stream; execution must be complete** — the core principle of streaming tool calls: real-time feedback for the user, but the tool truly executes only after full validation.

</details>

**5. What Stages Does a Complete LLM API Call Go Through, from Sending the Request to Receiving the Reply?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Full-Chain Stage Decomposition

1. **Client request**: construct the call (API key, model, messages, sampling parameters) → send via HTTPS;
2. **Gateway layer**: authentication (key validation), rate limiting (RPM/TPM quota checks, 429 on excess), routing (load-balancing to inference instances), queueing (when capacity is full);
3. **Preprocessing**: prompt assembly (system + messages concatenation, prompt-cache prefix matching), tokenization (text → token id sequence);
4. **Inference Prefill**: the entire input is processed in one parallel pass, generating the KV cache — **this determines TTFT (time to first token)**; longer input, slower prefill;
5. **Inference Decode**: token-by-token autoregressive generation (each step uses the cached KV), streaming out — **this determines TPOT (time per output token)**;
6. **Post-processing**: finish_reason (stop/length), safety filtering, usage accounting (prompt/completion token counts);
7. **Return**: streaming (SSE chunk push) or a single payload; billing settles by usage.

#### 2. The Two Key Latency Metrics

- **TTFT (Time To First Token)**: dominated by queueing + prefill — longer input or longer queues, higher TTFT;
- **TPOT (Time Per Output Token)**: dominated by decode — the "typing speed" of the stream.
- Debugging framework: high TTFT → check queueing and input length; high TPOT → check model load and decode configuration.

#### 3. Why Understanding the Chain Matters

- **Cost structure**: billing = input tokens (prefill compute) + output tokens (decode compute) + cache-read discounts — optimization targets become clear;
- **Error attribution**: 429 (rate-limit layer), 400 (parameter/prompt issues), 529/503 (service overload) — different stages, different errors;
- **Architecture decisions**: prompt caching, streaming output, and batch APIs each optimize different stages — knowing the stages tells you which optimization applies.

</details>

**6. What Capabilities Does the Dyn-VQA Benchmark Evaluate, and Why Is This Kind of Dataset Challenging?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Positioning

Dyn-VQA is a dynamic VQA benchmark evaluating **multimodal RAG** — multimodal QA systems with retrieval capabilities (OmniSearch-style systems that search while answering). It examines whether the system can answer visual questions in "real dynamic scenarios requiring web retrieval", not static-knowledge QA.

#### 2. Three Classes of Challenging Questions

- **Rapidly-changing answers**: time-sensitive questions ("current specs of model X") — answers drift over time, requiring the system to **judge when fresh retrieval is needed** and fetch it;
- **Joint image-text knowledge**: answers requiring both the image content and external text knowledge — demanding fused cross-modal understanding and retrieval;
- **Multi-hop reasoning**: requiring task decomposition, stepwise retrieval, and synthesis — impossible with a single "retrieve once, then answer" round.

#### 3. Why Harder than Static VQA

- Static VQA (fixed image + fixed answer) tests perception and training-time knowledge — no retrieval involved;
- Dyn-VQA simulates the real web scenario: **retrieval-timing judgment** (whether to search, what to search), **query reconstruction** (mixed visual+text queries), **multi-source evidence fusion**, **freshness acquisition** — the real pain points of multimodal RAG;
- Multi-domain, multi-hop coverage — purely static, single-modality, single-hop benchmarks systematically overestimate multimodal RAG's true capability.

#### 4. Engineering Implications

Evaluating multimodal RAG must cover three dimensions: freshness (answers that change), cross-modality (joint image-text), and multi-hop (chained reasoning); and grading such benchmarks must tolerate some uncertainty (web retrieval itself fluctuates) — the scoring rubric should match key answer points rather than strict string equality.

</details>

**7. In a Swin Transformer Block, What Is the Relationship Between W-MSA and SW-MSA, and Why Do Blocks Usually Appear in Pairs?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Two Attention Forms

- **W-MSA (regular window multi-head self-attention)**: windows partitioned on a fixed grid; attention computed only within windows — locally efficient, but no information exchange across windows;
- **SW-MSA (shifted-window MSA)**: the window grid is **shifted by half a window** before partitioning — tokens from previously different windows now share a new window, enabling **cross-window information flow** (the cross-boundary regions created by shifting are handled with masks).

#### 2. Why They Appear in Pairs

W-MSA alone: windows are fully isolated — cross-window dependencies (relations between neighboring objects) cannot be learned;
SW-MSA alone: windows are still isolated (just partitioned differently);
**Alternating pairs** (W-MSA → SW-MSA → W-MSA…) fix this: a window neighbor from layer 1 lands in the same window at layer 2 — cross-window information flows within two layers while keeping in-window computation efficient.

#### 3. Implementation Details

- Shifting creates uneven window counts and cross-boundary regions — implemented with **cyclic shift + attention masks** (move the scattered patches to a corner, mask cross-patch attention, shift back);
- The paired design makes block counts even (one W-MSA + one SW-MSA per stage unit).

#### 4. Fitting Related Content

- Same family as the banked Qwen2.5-VL window-attention question: Qwen-VL's ViT window attention inherits the Swin idea (local windows + a few global layers);
- Complementary to the banked FlashAttention question: Swin decides "how much to compute" (sparsification), FlashAttention decides "how to compute fast" (memory access) — they stack.

</details>

**8. What Role Does the beta Parameter Play in the GRPO Loss, and What Happens When beta Is 0?**

<details>
<summary>💡 Show Answer</summary>

#### 1. beta's Role

beta controls the **weight of the KL regularization term in the total loss**. The GRPO total loss = policy loss (clipped objective) + **beta × per-token KL**(π_θ ‖ π_ref):

- beta > 0: the KL term constrains the current policy from drifting too far from the reference — the trade-off between "chasing reward gains" and "keeping basic capabilities" (see the banked KL question: too large learns nothing new, too small drifts uncontrollably);
- Larger beta: more conservative updates, closer to the reference; smaller beta: more aggressive reward optimization.

#### 2. What Happens at beta = 0

- The total loss retains only the advantage-and-clipped-ratio policy optimization — **no KL constraint at all**;
- Consequences: the policy can drift infinitely from the reference — short-term rewards may rise, but **language quality degrades, reward hacking intensifies, and catastrophic-forgetting risk rises sharply**;
- When it's tolerable: implementations where the policy is well-SFT'd, the task is very simple, or other mechanisms anchor the policy; analyses like Dr. GRPO also argue some implementations over-rely on KL — whether to zero it should be decided experimentally, not by default.

#### 3. Implementation Details (GRPO vs PPO Differences)

- **Where KL enters**: DeepSeek-style GRPO adds per-token KL into the **reward** (each token's reward is modified by the KL penalty); other implementations add KL to the **loss** — different effects on advantage estimation and tuning;
- KL is estimated with the k3 estimator (low-variance, non-negative — see the banked KL question).

#### 4. Tuning Advice

beta is one of GRPO's most sensitive hyperparameters: start from public implementations' empirical values (e.g., the 0.001–0.05 range) and monitor the ratio of "reward gain vs KL drift" — rewards rising while KL explodes means beta is too small.

</details>

**9. What Are the Inputs of sklearn's roc_auc_score When Computing AUC?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Signature and Inputs

`roc_auc_score(y_true, y_scores)`:

- **y_true**: true labels — a 0/1 array for binary classification; one-hot or label arrays for multi-class (with multi-class parameters);
- **y_scores**: the model's **positive-class scores** — probabilities (the positive column of predict_proba) or decision scores (decision_function output). Note: **scores**, not predicted classes — 0/1 predicted classes make AUC meaningless.

#### 2. What AUC Means

The area under the ROC curve: the probability that a randomly chosen positive sample scores higher than a randomly chosen negative one — a **ranking-quality** measure (threshold-independent); 0.5 equals random, 1.0 is perfect.

#### 3. Common Mistakes

- Passing predicted classes (predict's 0/1) instead of scores — AUC degenerates and the result is meaningless;
- Multi-class without specifying the averaging strategy (macro/ovr) — errors or confused semantics;
- Relying on AUC alone under extreme class imbalance — AUC is insensitive there; pair it with PR-AUC.

#### 4. Applicability and Limits

- Fits: binary ranking-quality assessment, model comparison before threshold selection;
- Limits: AUC measures global ranking and guarantees nothing about precision/recall at the business threshold — deployment thresholds still need separate cost-based selection (echoing the banked threshold-calibration question).

</details>

**10. What Are the Pros and Cons of SFT Data Synthesis, and How Is Synthetic-Data Quality Controlled in Practice?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Pros

- **Low cost, fast**: no large manual annotation effort — strong-model generation + human spot-checks is far more efficient than pure human writing;
- **Rapid scaling**: expand size and coverage on demand (long-tail scenarios and edge cases can be generated deliberately);
- **Controllable diversity**: deliberately construct difficulty gradients, format variants, and adversarial samples (hard for humans to cover systematically).

#### 2. Cons

- **Distribution bias**: synthetic distribution is decided by the generating model — it may drift from the real user distribution (wording, difficulty, topic concentration);
- **Diversity depends on generation quality**: template-based generation produces homogeneous samples (the model only learns the template); generator biases are inherited and amplified;
- **Noise and injected errors**: generated content may contain factual errors and hallucinations — **wrong answers learned by SFT become solidified**;
- **Self-reinforcement risk**: generating data with a model to train the same model family can amplify inherent biases (model-collapse risk).

#### 3. Quality Control in Practice

- **Human spot-check acceptance**: sample and verify correctness/completeness/style per batch;
- **Filtering pipeline**: rule validation (format, fact-checking), dedup, scorer/judge filtering of low-quality samples (echoing the banked pretraining-scorer isolation question — scorers need per-type calibration);
- **Truth anchoring**: factual data grounded in trusted sources (retrieval-augmented generation of data, not pure generation);
- **Ratio control**: control the synthetic-to-human ratio (excessive synthetic share risks distribution drift), with general-capability regression checks.

#### 4. The Acceptance Standard

Synthetic data's value is ultimately accepted by **downstream effect**: a model trained on synthetic data must not underperform pure-human-data training on real-task evaluation — if it passes, synthesis works; if not, raise the human-data share.

</details>

