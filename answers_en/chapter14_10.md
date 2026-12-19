# 14.10 Mixed Practical Questions 2026-12-19 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. What Is Spec-Driven Development (SDD), and Why Is Spec Writing Gaining Importance Again as AI Coding Advances?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

SDD is a "**specification-first**" development approach: before implementation, you write what to build as a human-reviewable, machine-readable specification — requirements, behaviors, acceptance criteria — and AI coding agents generate the implementation from it. **The spec becomes the single source of truth; code is a derivative of the spec.**

A typical flow (as in GitHub Spec Kit-style practices): constitution (project-level principles and constraints) → spec (requirements and acceptance criteria) → plan (technical approach) → tasks (decomposition) → implement (per-task implementation and verification).

#### 2. Why Specs Matter More in the AI-Coding Era

- **The old spec-code drift problem disappears**: the biggest historical pain of specs was that documentation rotted away from the code; when specs directly drive generation, both share one source and cannot drift apart;
- **An efficiency revolution in conveying intent**: instead of iterating in dialogue to steer the AI (say, fix, break), write the acceptance criteria clearly once — a spec is the structured, engineering-grade upgrade of scattered prompting;
- **Verifiability**: acceptance criteria in the spec convert directly into test cases; the flood of AI-generated code is verified objectively against the spec rather than read line by line — review focus moves up from code to spec;
- **Collaboration at scale**: humans and multiple agents all work against the same spec, minimizing communication loss;
- **A shift of the trust boundary**: the more code AI writes, the more human effort concentrates on "defining the right thing" — definition is the human job, implementation is the machine's.

#### 3. Relation to TDD

Similar spirit (declare expectations first), but SDD moves "write tests first" up to "write specs and acceptance criteria first" — a spec is closer to business intent, and tests are just one executable form of acceptance criteria.

#### 4. Applicability Boundary

Biggest gains where requirements are clear and acceptance is definable; exploratory/research tasks (requirements still drifting) cannot produce specs and remain iterative-dialogue work — SDD is the best practice for "intent you can articulate", not a universal hammer.

</details>

**2. Is OCR Accuracy in RAG Pipelines Reliable, and How Should Recognition Errors Be Evaluated and Mitigated?**

<details>
<summary>💡 Show Answer</summary>

#### 1. "Is It Accurate?" — Depends on the Layer; No Single Answer

OCR accuracy depends heavily on **input quality** (clarity, resolution, scan quality) and **content type**:

- Clean printed text: modern engines reach 95%+ character accuracy — highly usable;
- Trouble spots: table structure (row/column relations misrecognized), handwriting, stamp/watermark occlusion, multi-column layouts, low-res faxes;
- "Accuracy" itself must be measured in layers: **character accuracy** (CER/WER), **layout-structure correctness** (are heading/table/paragraph relations restored), and **field-level extraction accuracy** (are key entity values right) — for downstream RAG, what matters is the last one: "is this usable as retrieval corpus".

#### 2. Mitigation (Engine Layer)

- High-resolution input + layout analysis (segment body/tables/headings before recognition);
- Cross-engine validation: agreement between engines on the same document serves as a confidence signal — disagreeing regions get flagged low-confidence;
- Domain adaptation: terminology-dense documents get domain-dictionary correction or fine-tuned models;
- Confidence-tiered handling: low-confidence regions are explicitly marked "uncertain" and routed to human review — never silently ingested.

#### 3. Mitigation (RAG Downstream Tolerance)

- **Retrieval-side tolerance**: OCR typos break exact matching — use hybrid retrieval (lexical + semantic dual-path); the semantic path routes around typos to relevant content;
- **Generation-side tolerance**: the prompt notes "text comes from OCR and may contain recognition errors", making the model cautious about suspicious spans;
- **Provenance backstop**: keep the original file alongside the parsed version with position mapping so answers can jump back to the source image — recognition errors stop being silently propagated;
- **Low-confidence down-weighting**: low-confidence chunks are down-ranked in retrieval — prefer the reliable.

#### 4. Evaluation Loop

- Build a labeled stratified sample set (by document type) and track CER/field accuracy regularly;
- Attribute badcases three ways: engine capability (swap/fine-tune), document quality (front-end preprocessing: denoise, deskew, rescan at higher DPI), layout complexity (dedicated table-recognition models);
- Downstream validation: compare RAG retrieval and QA performance against a "human-proofread corpus" baseline — quantify the real end-to-end impact of OCR errors.

</details>

**3. A Deep Research Model Trained on 2-Hop Search Data Stops Working Past Step 3 — What Is the Relation Between Training Hops and Generalization, and How Should Search Behavior Be Measured Online?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Phenomenon and Its Consequence

Multi-step agentic models (Deep Research class) are trained on trajectories of limited search depth (e.g., 2 hops), so the model learns the policy distribution of "finish within 2 steps". At inference, tasks needing a third step fall outside the training distribution — the model doesn't know "what to do when two rounds of searching found nothing", manifesting as premature termination, repetitive searching, or fabricated conclusions. **Users receive reports that look complete but have broken evidence chains** — a more dangerous failure mode than an obvious error.

#### 2. Mechanism: Trajectory Length Generalization

- Same family as context-length extrapolation: the model has no prior for "longer decision sequences";
- The training distribution of Agentic RL defines the behavior boundary — states never seen in training ("still not found after two hops") have a blank policy;
- This is why "training hop count" is a core hyperparameter of such models: it is not a performance knob but a capability-boundary parameter.

#### 3. Mitigation Routes

- **Training side**: curriculum over trajectory lengths (short to long), harder multi-hop task data, RL over longer trajectories (with longer context windows and thinking budgets);
- **Inference side (engineering backstop)**: the outer orchestrator does not rely on the model's own judgment — hop count is an explicit budget and state; when the model stops but the task isn't done, the framework continues with follow-up queries/replanning;
- **Acceptance side**: build length-stratified eval sets ("needs N hops") and state the reliable-hop limit as a product constraint — know the boundary before hitting it.

#### 4. Measuring Search Behavior Online

- **Mean search count / round distribution** (stratified by task type): simple factual queries usually 1–3 searches; comprehensive research reports 5–20+; a distribution shift upward often means retrieval quality degraded and is forcing extra searches;
- **Incremental information gain per round**: how much new evidence (new citations/entities) round k adds — near-zero gain while still searching = an ineffective loop;
- **Premature-termination rate**: tasks unfinished when the model stopped — directly measures the "broken-chain report" risk;
- **Cost linkage**: every search is an LLM call, so the hop distribution is both a quality and a cost metric — the budget-versus-completion trade-off must be explicit.

</details>

**4. What Is RRF? How Does It Relate to Hybrid Retrieval and Rerank, and What Are the Most Common Confusions Among Hybrid, RRF, and Rerank?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Their Positions: Three Stages of a Pipeline, Not Competing Alternatives

- **Hybrid retrieval** — the recall-stage strategy: multiple recall paths (BM25/inverted + vector) widen candidate coverage;
- **RRF (Reciprocal Rank Fusion)** — the **fusion algorithm**: merges the per-path rankings into one list. Each candidate's fused score = Σ 1/(k + rank_i) (k commonly 60); it looks only at ranks, never raw scores;
- **Rerank** — the precision stage: a stronger model (cross-encoder / LLM) re-scores the fused candidates and outputs the final top-k.

Read as a pipeline: **multi-path recall (Hybrid) → merge the paths (RRF) → precision-rank the merged list (Rerank)**.

#### 2. Core Properties of RRF

- Ranks only, no scores: the two paths' score scales are incomparable (unbounded BM25 vs cosine in [-1,1]); RRF is naturally immune to scale problems — the reason it beats weighted score fusion in robustness;
- The k parameter tunes the relative weight of head vs mid-tail ranks (larger k gives the tail more say);
- Robust to a single path misbehaving: rank-reciprocal weighting naturally decays a whole path's influence when it degrades.

#### 3. The Three Classic Confusions

- **Confusion 1: treating RRF as a retrieval method.** It retrieves nothing — no candidates, no RRF; it is only the "how do several ranked lists become one" algorithm;
- **Confusion 2: "with a reranker, we don't need RRF/hybrid."** The reranker's candidate pool comes from fusion — fusion quality decides what rerank gets to see. With single-path recall the correct document may never enter the rerank pool, and the reranker has nothing to work with; the three stages each own a segment (though simple scenarios can trim stages);
- **Confusion 3: equating Hybrid with RRF.** Hybrid answers "do we run multiple paths"; RRF answers "how do we merge them" — the merge could alternatively be weighted score fusion (requires normalizing incomparable scores first, which is operationally finicky).

#### 4. A Memory Frame

One sentence: **Hybrid decides "who takes the exam", RRF decides "how to merge multiple transcripts into one score", Rerank decides "who gets admitted after the interview"**. They collaborate — so evaluate them in segments (per-layer metrics), not just end-to-end.

</details>

**5. In a Multi-Agent System, How Are Each Agent's system/user/assistant/tool Messages Orchestrated, and How Is Message Ordering Guaranteed?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Essence of the Problem

Each agent's context is a message array that must satisfy API constraints (system first; tool messages must directly follow the corresponding assistant tool_call; consecutive assistant messages allowed). With multiple agents, messages scatter across threads, and orchestration bugs cause two classic accidents: **illegal role sequences within a thread** (the API rejects outright) and **cross-thread contamination** (one agent's tool messages leaking into another's thread, polluting semantics).

#### 2. Two Orchestration Patterns

- **Independent threads + structured handoff (recommended)**: each agent owns one message thread that always holds a legal role sequence; agents never share messages — the orchestrator passes **structured payloads** (task-spec JSON / result JSON) between them, wrapping A's output as a user message in B's thread. Pros: in-thread format never breaks, each context stays clean, debugging reads a single thread;
- **Shared thread**: all agents read/write one thread — cheaper to pass but risky: the tool-message pairing constraint gets interrupted by other agents' messages (API rejections), and multi-role content pollutes the context. If unavoidable, a strict protocol is required: foreign content injected only as user messages with source markers, and tool-message blocks never split across agents.

#### 3. Mechanisms That Guarantee Ordering

- **The orchestrator holds the sole write privilege**: messages are appended by the orchestrator in event order; agents never write each other's threads — a single writer is the foundation of ordering correctness;
- **Sequence numbers / timestamps / source IDs on every message**: receivers verify continuity; a gap raises an alert;
- **Declared dependencies (DAG)**: task specs declare which prior results they depend on; the orchestrator dispatches in topological order — disorder becomes structurally impossible;
- **Externalized state**: shared state (variables, files, databases) lives in external storage; threads keep only "who was asked to do what when" — state consistency and message ordering decouple, each with its own mechanism.

#### 4. Relation to Frameworks

LangGraph/AutoGen-style frameworks productize exactly this: state machines manage message flow, checkpoints persist ordering, channel abstractions isolate threads. When building your own orchestrator, the mandatory trio is "single writer + explicit dependency graph + structured handoff".

</details>

**6. In Long Chain-of-Thought RL, Why Does Sample-Level Loss Computation Weaken the Training Signal of Tokens in Long Responses?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Two Loss-Aggregation Granularities

In RL training (RLHF/GRPO/DAPO family), the policy-gradient loss averages over "all tokens in the batch" in one of two ways:

- **Sample-level**: average the token losses within each response first, then average across responses — every response weighs equally;
- **Token-level**: average all valid tokens' losses directly — every token weighs equally.

#### 2. Why Sample-Level Weakens Long Responses

Sample-level division "first divides by the response's own token count", diluting long responses: a long CoT contributes more tokens but the whole response carries only one unit of weight. Consequences:

- **Disproportionately small per-token influence**: in a 500-token reasoning chain each token's gradient contribution is 1/500, versus 1/50 in a 50-token short answer — long reasoning chains are systematically down-weighted;
- **High-quality long reasoning undertrained**: long CoT is precisely the carrier of reasoning ability (stepwise derivation, self-checking); diluting its token signal undertrains the most valuable capability;
- **Local quality signals averaged away**: "these steps were great, those were flawed" within one long response is smoothed over — neither good nor bad local patterns get precisely reinforced or suppressed;
- **Distorted implicit length incentives**: compounded with reward-level length bias, the loss granularity further distorts the incentive to write long or short.

#### 3. DAPO's Fix: Token-Level Loss

DAPO (consistent with GRPO-family practice) switches to token-level aggregation: all valid tokens weigh equally — each token's learning signal no longer depends on the length of the response it lives in, and long reasoning chains get their due training intensity.

#### 4. Implementation Notes

- Token-level averaging must pair with the **loss mask** (valid-token mask): the denominator is the count of valid tokens, not array length — otherwise padding dilutes the signal and reintroduces bias;
- Aggregation granularity and advantage estimation are orthogonal: GRPO's group normalization governs the advantage baseline; DAPO's token-level aggregation governs loss granularity — used together in practice.

</details>

**7. What Is Context Enrichment in Multimodal RAG, and What Information Is Typically Used to Augment Retrieved Results?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition and Motivation

What multimodal RAG retrieves is often fragments: an isolated text chunk, a context-free image. Fed directly to the generator, the evidence is incomplete. **Context enrichment = augmenting retrieved results with related multi-modal and structured information, assembling "fragments" into a "complete evidence package"**.

#### 2. Typical Augmenting Information

- **Text chunks**: when an image is hit, attach its OCR text, caption, and surrounding paragraphs — an image and the words describing it travel together;
- **Image markers/thumbnails**: when a text hit references a figure, attach the actual chart image (multimodal generators can read it directly) — when the text says "as shown in the figure below", the model must see the figure;
- **Structured data**: tables as Markdown/JSON, source metadata (origin, time, version, permissions) — a table hit at text level is more useful in structured form;
- **Linked extensions**: entries linked by entity, the parent section cited, neighboring chunks from the same document.

#### 3. Mechanisms

- **Entity retrieval**: extract entities from the query/hits and run another retrieval round for related assets;
- **Query rewriting**: rewrite queries to fit multimodal characteristics so results better match the task;
- The enriched evidence package then enters generation as a whole.

#### 4. Value and Engineering Points

- **Value**: multimodal evidence naturally spans "text + image + table" carriers; single-modality retrieval necessarily loses information; enrichment gives the model a complete evidence package, directly reducing fabrication driven by incomplete information;
- **Engineering points**: enrichment magnifies context length — augmented content must pass relevance filtering and dedup, under a token budget (not "the more the better" but "complete and relevant");
- **Relation to indexing**: enrichment depends on index-stage preparation (images need captions/OCR to be searchable, tables need structured extraction) — if the upstream isn't prepared, enrichment has nothing to add.

</details>

**8. What Is the Core Idea of GRPO, and How Does It Replace the Critic Network in PPO?**

<details>
<summary>💡 Show Answer</summary>

#### 1. PPO's Burden: Where the Critic Comes From and Why It's Expensive

PPO's advantage estimation needs a value baseline: Advantage ≈ r − V(s), where V(s) is predicted by a critic network of comparable scale to the policy. The critic brings three costs: memory for a policy-sized network, its own training complexity (value regression targets are hard to learn), and training noise from inaccurate value estimates.

#### 2. GRPO's Core Idea: Group-Relative Comparison Instead of Value Learning

GRPO (Group Relative Policy Optimization) samples a **group of G responses** for the same prompt and builds advantages from the group's reward statistics:

advantage_i = (r_i − mean(r_1..r_G)) / std(r_1..r_G)

**The group's mean reward is the baseline** — no value function needs to be learned. Intuition: rather than training a network to predict "how much will this response score", run a controlled comparison against the other responses to the same prompt; relative quality is itself the optimization signal.

#### 3. What Is Kept from PPO

- Kept: the clip mechanism, importance ratios, KL regularization — the policy-update stability machinery carries over;
- Removed: the critic network, GAE (advantages come directly from group normalization), and the value-loss term.

#### 4. Gains and Costs

- **Gains**: markedly lower memory and training overhead (one policy-sized network fewer), simpler pipelines (no value head to train), and more robustness to subjective rewards (group normalization naturally cancels the RM's systematic scoring bias);
- **Costs**: each prompt requires sampling G responses (inference cost traded for training cost); when all group rewards are equal the advantages are all zero (a no-signal group); sensitivity to group size G — too small means a noisy baseline, too large means expensive sampling.

#### 5. Links to Related Banked Questions

The subjective-reward question (12-10) covered why GRPO is robust to subjective rewards (group normalization cancels RM bias); the KL question (12-14) covered the k3 estimator — a full GRPO implementation uses group-normalized advantages + token-level KL (k3) + clip together.

</details>

**9. What Is the Output Form of GTE-Qwen2's Sparse Embedding, and What Scenarios Is It Suited For?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Output Form: Learned Token-Weight Sparse Vectors

GTE-Qwen2 (Alibaba Tongyi's embedding model family built on Qwen2) outputs, alongside its regular dense vector, a **sparse embedding**: a `{token_id: weight}` representation — a learned weight for each (important) token, keeping only non-zero/highly-activated items.

The essential difference from BM25-style traditional sparse vectors: **the weights are learned from context by the model, not set by TF-IDF statistics** — the same word's importance differs across contexts ("Apple" should weigh differently in tech text vs fruit corpora), making this "semantically aware sparse retrieval".

#### 2. How Retrieval Works

- Query and document each produce a sparse vector;
- Matching = weight inner-product over intersecting tokens (term-level matching, accelerated by inverted indexes);
- Runs in parallel with dense retrieval (full-vector ANN) as one path of hybrid retrieval.

#### 3. Suitable Scenarios

- **Exact-term-sensitive corpora**: professional terminology, code identifiers, product SKUs, rare-word-dense content — dense embeddings separate these poorly, while learned sparse matches exactly AND up-weights the important terms;
- **Explainability requirements**: hits can state "which term contributed the score" (term-level attribution is naturally interpretable) — fitting audit-strict scenarios;
- **One path of hybrid retrieval**: paired with dense for the dual-path setup, complementing semantic generalization with exact matching (echoing the banked hybrid-retrieval question).

#### 4. Positioning vs BM25

- BM25: weights from unsupervised statistics (TF/DF), zero training cost, but semantics-blind;
- Learned sparse (GTE-Qwen2): requires model inference to produce, weights are semantics-aware (synonym weights can be raised, stop-word weights suppressed) — higher accuracy ceiling, higher cost;
- Practical trade-off: small corpora / zero training budget → BM25; high accuracy requirements with an inference budget → learned sparse.

</details>

**10. How Does MM-RLHF Improve Data Diversity During Dataset Construction, and Why Does Diversity Matter So Much for RLHF Data?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Method: Clustering + Uniform Cross-Category Sampling

MM-RLHF (a multimodal RLHF dataset) builds its data by starting from ~10 million instruction samples, **clustering by image similarity, then uniformly sampling across categories** — forcing long-tail coverage instead of letting the head dominate.

#### 2. Why This Improves Diversity

- Raw instruction pools are naturally skewed: web data concentrates on common objects/scenarios/task formats (cat photos, simple VQA); random sampling lets the head dominate;
- Clustering by image features groups semantically close samples; uniform sampling across clusters = every visual mode gets a quota;
- The resulting dataset covers multiple task formats: multiple-choice, open dialogue, safety-related, video QA — **format diversity** and **content diversity** both matter.

#### 3. Why Diversity Matters So Much for RLHF Data

- **The RM's decision boundary is determined by its training distribution**: a reward model trained on narrow preference data misjudges long-tail inputs — and the policy will find "regions the RM never saw but scores highly" to exploit (reward hacking — see the banked question);
- The hidden cost of under-diversity: behavior outside the training distribution cannot be constrained by preference signals; generalization and safety degrade together;
- The choice of clustering features defines the dimension of "diversity": image-feature clustering preserves visual diversity; task-type stratification preserves behavioral diversity — both are needed.

#### 4. The General Lesson

"**Large pool → feature clustering → stratified sampling**" is the standard three-step for RLHF/eval data construction, and it applies to text too (cluster by task type, difficulty, topic). The essence of data diversity: make the reward signal cover the entire space the policy can reach — uncovered areas are the breeding ground of reward hacking.

</details>

