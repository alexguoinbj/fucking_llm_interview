# 14.12 Mixed Practical Questions 2026-12-21 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. Does temperature=0 Guarantee Identical Outputs Every Time, and Why Is It Still "Not Deterministic Enough" for Production Audit and Compliance Scenarios?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Gap Between Theory and Reality

temperature=0 means argmax at every step (greedy decoding) — in theory, "same input → same output". But **engineering reality does not provide auditable determinism**:

- **Batching and parallel compute**: in-batch GPU parallelism and nondeterministic floating-point reduction order create tiny numeric differences that flip argmax on ties;
- **MoE routing**: mixture-of-experts routing has nondeterministic implementations;
- **Serving-side scheduling**: load balancers may route the same request to different hardware or versions; continuous batching re-forms batches constantly;
- **Cache-path divergence**: prompt-cache-hit KV vs fully recomputed KV differ at float precision, and later generation can fork.

#### 2. What This Means for Audit and Compliance

Audit and compliance require **reproducibility**: the same input must verifiably produce the same output (forensics, accountability, regulatory re-examination). Any of the above breaks that — "we set temperature to 0" only **reduces randomness** in the compliance view; it provides no guarantee of determinism.

#### 3. Engineering Countermeasures

- **Prefer provider determinism features**: seed parameters and deterministic modes (where offered — reproducible within the same deployment);
- **Application-layer logging as compensation**: since byte-level reproduction is unreliable, persist "input + full output + model version + parameters + timestamp" in audit logs — when reproduction fails, the log is the forensic record;
- **Assert semantics, not bytes**: compliance acceptance should use semantic-equivalence assertions over an eval set, not byte-for-byte comparison;
- **Reduce sources of variation**: fixed prompt prefixes (consistent cache-hit paths), pinned model versions (locked deployment version numbers).

#### 4. Conclusion

temperature=0 is the knob for "less sampling randomness", not the switch for "auditable determinism". The correct compliance posture = provider-level determinism guarantees (use when available) + complete application-layer logging (mandatory) + semantic-level assertions (the acceptance standard).

</details>

**2. For an LLM Application's Backend-Frontend Interaction, How Do You Choose Among API, SSE, and WebSocket, and What Does Each Fit?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Three Interaction Models

- **Plain HTTP API (REST)**: request-response, one round trip for the complete result;
- **SSE (Server-Sent Events)**: an HTTP-based **one-way server→client stream** (Content-Type: text/event-stream), pushing events continuously over a long-lived connection;
- **WebSocket**: a **full-duplex** long-lived connection (its own protocol, upgraded from HTTP), both sides send anytime.

#### 2. Choosing for LLM Scenarios

- **Streaming text output (typewriter effect) → SSE (the default)**:
  - LLM streaming is a one-way flow — "server pushes, client receives" — an exact match for SSE;
  - HTTP-based: reuses existing infrastructure (gateways, auth, proxy-friendly), simple reconnects (Last-Event-ID resume), low implementation cost;
- **Bidirectional real-time → WebSocket**:
  - Voice conversations (two-way audio streams), interrupting generation mid-stream, collaborative editing, real-time interactive experiences;
  - Introduce WS complexity (heartbeats, connection state, gateway WS support) only when true bidirectional low latency is a hard requirement;
- **Non-streaming / task-based → REST**:
  - Short non-streamed answers, long background tasks (submit → poll or callback), admin operations;
  - Simple, reliable, the richest tooling ecosystem.

#### 3. SSE vs WebSocket Trade-offs

| Dimension | SSE | WebSocket |
| --- | --- | --- |
| Direction | One-way (server→client) | Bidirectional |
| Protocol | Plain HTTP | Own protocol (Upgrade handshake) |
| Reconnect | Built-in auto-reconnect + Last-Event-ID | DIY |
| Infrastructure compatibility | Excellent (proxies/gateways native) | Gateway WS configuration needed |
| Best fit | The standard for LLM streaming | Bidirectional real-time |

#### 4. Engineering Points

- Design the streaming event format: distinguish event types (token deltas, tool-call status, completion/error events) instead of a bare text stream;
- A common combination: SSE streaming on the main path + a dedicated WebSocket for specific bidirectional features — choose per interaction direction, not "one protocol for everything";
- Timeouts and backpressure: mid-generation heartbeats (prevent proxy idle disconnects), backpressure strategy for slow consumers.

</details>

**3. When an Agent Discovers a "Better Plan" Mid-Execution, Should It Re-Plan Immediately? How Do You Weigh the Timing and Cost of Re-planning?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Scenario and the Intuition Trap

The agent is mid-execution and spots "a better plan" — the intuition says "better, so switch". But frequent re-planning drives the task into **thrashing**: every evaluation finds "better", the plan perpetually resets, and the task never finishes. "Better" is not "worth switching".

#### 2. Three Dimensions of the Trade-off

- **Sunk cost vs incremental gain**: executed work is unrecoverable, and the new plan's gain must be discounted by "rework cost + the new plan's own uncertainty". The gain estimate is based on **local information** — a "better" seen mid-execution may not be globally better;
- **The re-planning cost list**: discarding intermediates, re-planning compute, and re-verifying already-verified parts;
- **Decision quality**: the executing model simultaneously performs and evaluates "should I switch" — self-assessment is systematically biased toward over-optimism about its own discoveries.

#### 3. Decision Framework: Graded Triggers + Checkpoints

- **Graded triggers**:
  - Minor optimization (a different tool saves two steps) → **no replan**; log it for next time;
  - Structural discovery (new information makes the current path infeasible / an order-of-magnitude gain) → **trigger replan**;
- **Checkpoint regime**: don't evaluate replanning every step; evaluate at **predefined checkpoints** (stage boundaries, budget-consumption points) — turning "could reset anytime" into "reviewed periodically" eliminates thrashing;
- **Thresholded trigger condition**: expected new-plan gain > sunk cost × factor, AND the new plan's key assumptions are verifiable;
- **Independent evaluation**: the replan decision comes from a dedicated evaluation call carrying full state — not from the executing model in passing.

#### 4. Engineering Constraints

- **Cooldown and budget caps**: minimum interval between replans; replan counts count against the task budget — preventing infinite re-planning;
- **Preserve reusable artifacts**: replan ≠ discard everything — verified intermediate conclusions carry explicitly into the new plan;
- **Echo of banked questions**: the error-propagation question (wrong order → re-run) covers **forced** replanning; this one covers **voluntary** replanning — the shared principles are resume-from-fork, reuse valid artifacts, and control replanning frequency.

</details>

**4. What Stages Does a RAG Project's Data-Cleaning ETL Pipeline Usually Contain, and What Are the Concrete Cleaning Strategies?**

<details>
<summary>💡 Show Answer</summary>

#### 1. ETL in Three Stages: Extract → Clean → Load

- **Extract**: multi-format parsing (PDF/Word/HTML/Excel/scanned OCR) → unified intermediate format (Markdown/JSON); parse failures and degraded paths are explicitly recorded (dead-letter queue for human handling — never silently dropped);
- **Transform/Clean**: the strategy list below;
- **Load**: chunk → embed → write to the index; metadata (source, time, version, permission ACL) is written alongside the data — losing metadata is the common root cause of permission filtering failing later.

#### 2. The Cleaning Strategy List

- **Deduplication**:
  - Exact dedup (content hash);
  - Near-duplicate detection (MinHash/SimHash) — web corpora are full of "the same article reposted many times"; without dedup, retrieval results get filled with duplicates;
- **Quality filtering**:
  - Language detection (remove non-target languages or index separately);
  - Garbled/corrupted-encoding detection (character-set anomaly ratio thresholds);
  - Body extraction: strip ads, navigation, headers/footers, disclaimers;
  - Length filtering: too-short (no information) and too-long (whole unchunked books) handled separately;
- **Normalization**: whitespace/punctuation, HTML entity restoration, full/half-width unification, date formats;
- **Compliance cleaning**: PII detection and masking (phone numbers, IDs), permission labels flowing with the data (who may see this);
- **Structure preservation**: heading hierarchy to Markdown, tables to structured form, code-block protection (structure breakage is the most common parsing-stage failure — see the banked unified-parsing acceptance question).

#### 3. Quality Validation (the Cleaning Itself Must Be Accepted)

- **Stratified human sampling**: sample per source format and manually verify cleaning quality;
- **Bad-chunk-rate statistics**: the proportion of semantically incomplete/garbled/empty chunks is a first-class pipeline metric;
- **Downstream comparison**: RAG retrieval and QA metrics before vs after cleaning — the purpose of cleaning is downstream effect, not "data looks tidy".

#### 4. Incremental Updates

- Change detection via content hash → process only changed documents → incremental index update;
- Be explicit about what triggers a full rebuild (embedding upgrade, chunking-strategy change) and pair it with downtime/dual-run strategies.

</details>

**5. After a Deep Research Agent Has Crawled Twenty Web Pages, How Do You Keep the Research Path from Drifting Off Target?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Drift Mechanism: No Anchor, Inevitable Wandering

Every retrieval step of a Deep Research agent is guided by the previous step's results — one noisy web page introduces a small deviation, and deviations compound across steps into **topic drift**: from "EV battery technology" to "battery recycling policy" to "a survey of the environmental industry". Without an external anchor, drift is inevitable — at every step the model follows whatever线索 (leads) are most salient in the current context.

#### 2. Anti-Drift Mechanisms (Four Layers)

- **The anchor: a research outline / question list** — decompose the goal into an explicit list of questions to answer at task start; this list is the anchor for the whole run. After each retrieval round, check against it: **which questions remain unanswered** — retrieval serves "filling the gaps", not "following interesting links";
- **Structured state separation**: findings (per outline question) are stored separately from the browsing process — crawled pages are "raw material", not automatic conclusions; preventing noise from accumulating in context and pulling the direction;
- **Relevance gate**: every new source is scored against "relevance to the target questions" (reranker or LLM judgment); below threshold it never enters the context — noise gets no chance to steer;
- **Periodic alignment self-checks (reflection)**: every N rounds, explicitly verify "is the current direction still serving the original goal?"; on drift, fall back to the outline and re-plan the remaining steps.

#### 3. Termination and Budget

- **Search budget caps**: page count, rounds, and tokens as triple budgets against endless wandering;
- **Coverage-based termination**: done when every outline question has an answer (or a concluding statement) — "done" means outline coverage, not "searched enough";
- Outline tools (like Claude Code's todo list) are exactly this mechanism made real: the plan externalized as a checkable, comparable state instead of drifting inside the context.

#### 4. Relation to Related Mechanisms

- Complementary to context compaction: compaction manages "the window can't fit everything"; this question manages "the direction doesn't wander";
- Complementary to memory systems: cross-session research anchors historical conclusions in memory; a single research run anchors its target in the outline — **externalized anchors** is the shared philosophy.

</details>

**6. Why Does Dr. GRPO Remove the Standard-Deviation Term from the Advantage Estimator?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Background: Two Normalizations in GRPO's Advantage

Standard GRPO's advantage is (r_i − mean(r)) / std(r) — group mean-centering followed by **division by the standard deviation**. Dr. GRPO (from "Understanding R1-Zero-Like Training", an analysis of R1-Zero-style training) showed this std normalization (plus the original implementation's length normalization) introduces systematic bias.

#### 2. Why Remove the Std: Question-Level Difficulty Bias

- The std measures within-group reward dispersion, which strongly correlates with **question difficulty**: extremely hard questions are all-wrong (identical rewards → std≈0), extremely easy ones all-right (std≈0), medium questions have large std;
- Dividing by std **amplifies low-variance groups' advantages**: on a nearly-all-wrong hard question, one "slightly less wrong" response's tiny reward gap, divided by the tiny std, becomes a huge advantage — the easiest and hardest questions get unreasonably amplified training signal while medium-difficulty questions get suppressed;
- Consequence: training is dominated by the easiest and hardest questions, the difficulty distribution skews, and the training signal becomes unstable and unfair.

#### 3. Dr. GRPO's Fix

- **Advantage = r_i − mean(r)**: keep the group-mean baseline (which removes absolute reward level), **drop the std division** — questions of different difficulty now contribute same-scale training signals;
- Length bias fixed alongside: the original also normalized by response length (diluting long responses' per-token weight); Dr. GRPO sums token losses and normalizes by a constant — echoing DAPO's token-level fix (see the banked DAPO question).

#### 4. The General Lesson

Normalization terms are both stabilizers and **bias sources**: std normalization, length normalization, temperature — every normalization implicitly decides "who gets more weight". Dr. GRPO's lesson: **every normalization you introduce deserves an audit of its implicit weighting across sub-groups (difficulty, length)**.

#### 5. What Stays

The group-mean baseline, the clip mechanism, and KL regularization are all kept — Dr. GRPO removes two harmful normalizations; it does not overturn the GRPO framework.

</details>

**7. What Is the Core Difference Between 3D RoPE and 2D RoPE?**

<details>
<summary>💡 Show Answer</summary>

#### 1. RoPE Refresher

Rotary Position Embedding (RoPE) encodes position as **rotations applied to Q/K**: different dimension pairs get different rotation frequencies, and relative position falls out naturally from the rotation difference (the inner product depends only on relative position).

#### 2. The Core Difference: How Many Coordinate Dimensions Are Encoded

- **2D RoPE**: two coordinate subspaces (an image's height and width directions);
- **3D RoPE (M-RoPE, Multimodal RoPE)**: three subspaces — **temporal, height, width**. Designed for multimodal sequences: in video/multi-image input, every visual token has three positional coordinates (which frame, which row within the frame, which column).

#### 3. Mechanism Details (Qwen2-VL as the Example)

- Each token's position is a (t, h, w) triple; the three components go into three independent RoPE subspaces for rotation;
- **Pure text degenerates to 1D**: text tokens carry t = h = w = the same sequence index, so the three subspaces rotate identically — behaviorally equivalent to standard RoPE, backward-compatible with text training;
- **Video**: tokens within one frame share the temporal component (frame index increments per frame) while spatial components encode as usual — temporal and spatial positions are expressed in a decoupled way.

#### 4. Capability Gains

- **Inter-frame temporal order** in video/multi-image input gets an explicit positional signal (the model can learn "frame 3 relative to frame 1");
- In multi-image scenarios each image keeps its own 2D spatial structure plus a global frame/image index;
- Paired with window attention (the banked Qwen2.5-VL question): M-RoPE handles "correct expression of position semantics", window attention handles "computation-range pruning" — the two legs of Qwen2.5-VL's efficiency and positional modeling.

#### 5. A Detail

Frequency allocation across the three subspaces is a design decision: temporal frequencies are typically lower (frame indices change more slowly than spatial detail), so the temporal rotation period covers longer frame sequences.

</details>

**8. What Role Does CLIP Play in Multimodal RAG?**

<details>
<summary>💡 Show Answer</summary>

#### 1. CLIP's Core Capability

CLIP is a dual-tower contrastive model: the image encoder and text encoder map both modalities into **one shared vector space** — image-text similarity becomes a plain vector-distance computation. That cross-modal alignment is exactly the retrieval infrastructure multimodal RAG needs.

#### 2. Its Role in Multimodal RAG

- **Makes image assets text-searchable**: images enter the index via CLIP's image encoder, and a text query, encoded by the text encoder, scores directly against image vectors — "search images with words" becomes possible;
- **Bidirectional cross-modal retrieval**: text→image (adding figures to text hits) and image→text (attaching textual knowledge to image hits) both rely on the shared space CLIP establishes;
- **Paired with context enrichment**: after CLIP retrieves an image, its caption/OCR text is added to assemble the evidence package (see the banked context-enrichment question) — CLIP handles retrieval; enrichment assembles the evidence.

#### 3. Limitations and Evolution

- **The ceiling of a dual-tower single vector**: one image compressed into one vector loses fine-grained information (local regions, multi-object relations, embedded text) — CLIP retrieval suits whole-image semantic matching and struggles with "the detail somewhere inside the figure" queries;
- **Division of labor in the MLLM era**: image understanding is carried by MLLMs (ViT encoding + LLM); CLIP-style models retreat to the "retrieval entrance" role — coarse-filtering relevant images before the MLLM reads them closely;
- Finer-grained retrieval evolution: ColBERT-style late interaction, region-level feature retrieval.

#### 4. Engineering Points

- Precompute and index image embeddings (incremental encoding for new images);
- Retrieved images must pass through enrichment (caption/OCR/linked text) — a bare image is weak evidence for text generation;
- CLIP's zero-shot nature means no per-category image classifiers are needed — that generality is why it's the widely used retrieval foundation in multimodal RAG.

</details>

**9. In Prefix LM, What Are the Attention Modes of the Prefix and Target Parts Respectively, and What Capability Does This Division Unlock?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Structure and the Attention Mask

Prefix LM divides the input into two segments:

- **Prefix (context) part: bidirectional attention** — prefix tokens see each other, fully encoding the context (encoder-like);
- **Target (generation) part: unidirectional causal attention** — each token sees only the left side, preserving autoregressive generation (decoder-like).

Implemented as a **blockwise attention mask**: the prefix region is all-visible, the target region is lower-triangular, and the target attends to the prefix.

#### 2. The Capability Gain: Understanding and Generation Together

- Bidirectional attention in the prefix gives fuller context understanding — a purely causal model accumulates understanding left-to-right only, while prefix tokens interact globally;
- The target keeps causal generation, so autoregressive training and inference are unchanged;
- Together: **one model that both fully encodes context (understanding) and generates** — a unifying compromise of "encoder comprehension + decoder generation".

#### 3. Suitable Scenarios

- Content completion driven by context: document continuation, code infilling (FIM is exactly a Prefix-Target structure), QA (question + material as prefix, answer as target);
- Unified pretraining: T5/UL2's mixture-of-denoisers and GLM's blank-infilling objectives are variants of this "bidirectional understanding + causal generation" mixed-training idea.

#### 4. Versus the decoder-only Mainstream

- GPT-style pure causal models turn "understanding" into causal too (full lower triangle) — maximally unified, with the most mature inference ecosystem (KV cache);
- Prefix LM is more sample-efficient on understanding tasks (bidirectional view), but the blockwise mask complicates serving infrastructure;
- Terminology note: "Prefix" here is the Prefix LM structure concept, distinct from "prefix caching" in inference optimization — don't conflate them.

</details>

**10. Why Must an IVF_PQ Index Be Trained Before Adding Vectors?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Two Sets of "Learned" Parameters Inside IVF_PQ

IVF_PQ (inverted file + product quantization) is a **trained index type** — its core structure is learned from data, not configured:

- **The IVF part**: k-means learns nlist **centroids** — each added vector is assigned to an inverted list by nearest centroid;
- **The PQ part**: the d-dim vector is split into m sub-vectors, each with a learned **codebook** of 256 codewords — vectors are stored as m codeword IDs, a lossy compressed representation.

Centroids and codebooks are parameters **learned from training data**: without train, there is no bucketing rule and no encoding dictionary.

#### 2. What Happens Without train

- The centroids are undefined/empty — the add stage cannot decide which inverted list a vector belongs to (faiss raises "index not trained");
- Even bypassing the check, an empty PQ codebook cannot encode vectors — the index simply cannot work.

#### 3. Training-Data Requirements (the Key to Index Quality)

- **Representative sampling**: faiss recommends ≥ 39 × nlist training vectors (rule of thumb), sampled from the **real data distribution**;
- A skewed training set → skewed centroids (unbalanced lists: some huge, some empty) → retrieval scans uneven lists → both recall and latency degrade;
- Too few training vectors → unrepresentative codebooks → large PQ quantization error → accuracy loss.

#### 4. Engineering Points

- **Flow order**: sample training data → index.train(xb) → index.add(all vectors) → search;
- **No incremental train**: nlist/codebook structure is fixed at train time; changing it means rebuilding the index;
- **Echo of the banked index-effectiveness question**: training-data quality plus nlist/PQ parameters are exactly what determines index-layer effectiveness — skimping on train pays for it in both recall and latency.

</details>

