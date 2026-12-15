# 14.6 Mixed Practical Questions 2026-12-15 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. A Customer-Service Agent's Queue Keeps Growing; Doubling the App Servers Didn't Help — Where Is the Bottleneck Likely to Be, and How Do You Locate It?**

<details>
<summary>💡 Show Answer</summary>

Doubling servers without effect is itself the key clue: the bottleneck is not the application layer. The fundamental difference between LLM apps and traditional web apps is that **the critical path depends on external inference resources** — extra app servers just pile more requests onto the same inference bottleneck.

#### 1. The Usual Real Bottlenecks

- **LLM service rate limits**: provider RPM/TPM quotas saturated; requests queue at the gateway — adding app servers does nothing;
- **Insufficient self-hosted inference**: the GPU serving tier's concurrent batching is limited, GPU utilization near saturation;
- **Serial multi-call chains**: one support task issues 5–10 sequential LLM calls (intent → retrieval → generation → QA check); latencies stack and each request holds a slot for long;
- **Overlong contexts**: history + knowledge stuffing inflates prompt length, raising both TTFT and total time;
- **Downstream dependencies**: slow RAG retrieval or CRM APIs stall the pre-LLM phase.

#### 2. How to Locate It

- **End-to-end segmented timing**: break one request into queue wait → preprocessing → retrieval → LLM first token → LLM completion → post-processing; the bottleneck segment reveals itself;
- **Inference-layer metrics**: gateway concurrency, rate-limit rejections (429s), TTFT/TPOT distributions; for self-hosted, GPU utilization and batch occupancy;
- **Contrast experiment**: replay the same request with the LLM mocked out; if it completes instantly, the bottleneck is confirmed on the inference side.

#### 3. Fixes, Matched to the Bottleneck

- Rate limits → higher quotas / multi-provider split / self-hosted scaling;
- Serial chains → parallelize intent detection and retrieval; cut non-critical steps;
- Long contexts → session-summary compression, prefix caching (KV reuse);
- Perceived latency → streaming output + queue-position hints when queuing cannot be eliminated.

#### 4. The Right Capacity Model

Model LLM-app capacity as **"LLM calls per session × average tokens × per-call latency"**, not HTTP QPS — that is the root of why scaling intuition differs from traditional apps.

</details>

**2. When Multiple Tool Calls Have Dependencies, How Is Execution Order Guaranteed? When Are Parallel Tool Calls vs Serial Tool Chains Appropriate?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Guaranteeing Execution Order

- **Model calls as a DAG**: nodes are tool calls; edges are parameter dependencies (a later call's arguments reference an earlier call's result) — independent nodes run in parallel, dependent ones follow topological order;
- **Have the model express it**: models with parallel tool-calling can emit multiple calls in one response; the orchestrator identifies which arguments reference other calls' results (referenced → must wait);
- **Orchestrator dependency analysis**: build the argument-reference graph and validate it (referenced results exist, types match); degrade to serial when hidden dependencies are found;
- **Staged execution (fan-out/fan-in)**: parallel within a stage, serial between stages — the most common hybrid, balancing latency and correctness.

#### 2. When Parallel Calls Fit

- Independent reads: querying multiple unrelated sources simultaneously (orders, logistics, user profile), batch file reads, independent API lookups;
- Side-effect-free or idempotent operations: search, computation, format conversion;
- The payoff: total latency = the slowest call, not the sum of all calls.

#### 3. When Serial Chains Fit

- Data dependencies: look up order ID → fetch logistics for that order → decide compensation based on logistics;
- Ordered side effects: create resource then configure it; deduct inventory then create the order;
- Branching depends on prior results: retrieve → judge sufficiency → decide whether to ask the user.

#### 4. Engineering Points

- **Partial failure**: one parallel branch fails — retry the retryable, degrade the degradable, abort-and-roll-back the strongly coupled ones;
- **Idempotency**: parallel calls come with automatic retries; tools must be idempotent or retries manufacture duplicate side effects;
- **Rate and quota**: parallelism instantly multiplies downstream API pressure; watch limits and concurrency caps;
- **Deterministic merging**: inject parallel results into the context in a stable order (declaration order), otherwise the same question may get different answers due to ordering alone.

</details>

**3. What Methods Does an Agent Use for Memory Compression, and How Is the Compression Ratio Determined?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Four Forms of "Memory Compression" in the LLM Context

- **Extractive**: select and stitch key sentences/spans — high fidelity, no rewriting distortion, but low compression ratio;
- **Abstractive**: an LLM rewrites into a shorter summary — high ratio, but risks information loss and "summary hallucination" (content not present in the original);
- **Structured compression**: convert into fact entries / key-value cards ("name-content-time-confidence") — highest information density, precisely retrievable and conflict-checkable; the mainstream form for long-term memory;
- **Hierarchical compression**: turn-level → segment-level → session-level summaries, drilled into on demand — the "ratio" becomes a layer choice rather than a single number.

#### 2. Determining the Ratio: No Global Constant — It Follows the Purpose

- **Session-resume summaries**: keep goals, decisions, and open items; empirically ~5–20% of the original;
- **Long-term memory fact extraction**: not ratio-based but entry-based — each fact is a structured card of tens of tokens;
- **Rolling summaries (for continuing context)**: derived **from the window budget** — summary + last K turns + room for the response ≤ context window; the summary gets whatever budget remains;
- The acceptance criterion is not the ratio but **downstream task performance**: if tasks completed with compressed memory are not meaningfully worse than with the original, the ratio is fine.

#### 3. Quality Assurance (Compression Is Lossy)

- **Key-information retention**: annotate key facts in the original and measure their hit rate in the compressed output;
- **Task-level comparison**: run the same tasks with original context vs compressed memory and compare success rates — the final standard;
- **Distortion checks**: spot-check summaries for content absent from the original (an abstractive-specific risk);
- **Keep critical content out of compression**: key decisions, commitments, and constraints go synchronously into the state file / structured memory (the fact layer); summaries are just an index — whatever compression drops can be recovered from the fact layer.

#### 4. Practical Recommendation

Default to two layers — abstractive summary + structured fact extraction: the summary handles smooth continuity, fact cards handle accurate recall; the ratio is derived from the window budget and calibrated by downstream task performance, never picked as a bare number.

</details>

**4. A RAG System Gives Answers Without Sources, So Users Cannot Verify Them — How Should Citation Annotation and Hallucination Detection Be Implemented?**

<details>
<summary>💡 Show Answer</summary>

Unverifiable answers shift the verification cost onto users. Engineering splits into two mechanisms: citation annotation (for humans, clickable) and hallucination detection (for the system, automatic).

#### 1. Citation Annotation: From Document-Level to Claim-Level

- **Granularity choice**: document-level (list references) → paragraph-level → **claim-level** (each key assertion in the answer annotated with its source span) — finer granularity means lower user verification cost;
- **Generation-time guidance**: prompt the model to tag every assertion with a citation number [1][2], mapped to retrieved-chunk IDs;
- **Post-generation alignment**: don't rely on the model's diligence — attach answer sentences to source spans automatically via similarity/NLI (claim-source alignment), filling missed tags and correcting wrong ones;
- **UI layer**: citations expand to the source snippet on click; **sentences with no supporting source are explicitly marked "no source found"** — more honest than hiding, and it turns "looks well-sourced" into an auditable property.

#### 2. Hallucination Detection: System-Side Verification

- **Support checking (faithfulness)**: decompose the answer into atomic claims and verify each against the retrieved content (NLI model or LLM judge — the principle behind RAGAS faithfulness);
- **Factual consistency**: compare key entities, numbers, and dates against sources — numeric errors are the most common and most dangerous hallucinations;
- **Lightweight heuristics**: do proper nouns in the answer appear in the retrieved content? A fast pre-filter;
- **Confidence routing**: answers below a support threshold get flagged "low confidence", softened wording, or human escalation.

#### 3. Engineering Loop

- Failed verification → trigger retry (different retrieval, different prompt) or refusal — never ship unverified answers silently;
- Failed-verification samples flow back into the eval set automatically — they are the most authentic failure cases;
- Control cost by risk tier: full claim-level verification for medical/financial/legal answers; sampled checks for general Q&A.

#### 4. The Bottom Line

Citation annotation solves **verifiability** (can the user check?), hallucination detection solves **correctness** (does the system itself trust it?); neither substitutes for retrieval quality — if the source was never retrieved, annotation and detection can only tell you "this claim has no basis", not conjure one.

</details>

**5. Under Multi-Tenant High Concurrency, How Should an Agent's Context and Memory Services Be Designed So They Do Not Become the Bottleneck?**

<details>
<summary>💡 Show Answer</summary>

First, "will it seize up?": absolutely, if designed carelessly. The typical choke points — rebuilding the full context per request, synchronous memory writes amplifying load, vector-search latency at high QPS, repeated re-stitching of long sessions. The design goal: **stateless serving layer + cached, asynchronous state access**:

#### 1. Externalize Session State, Access Incrementally

- Context does not live in app-server memory; it lives in Redis/durable storage keyed by session_id, appended incrementally (each turn writes only the delta, never the whole);
- Stateless app servers: any instance can serve any request; horizontal scaling is unconstrained by session affinity.

#### 2. Layered Caching

- **Prompt prefix caching**: the invariant prefix (system prompt + tool definitions) is reused provider-side (KV/prefix cache), saving tokens and TTFT;
- **Session-level cache**: the assembled message array is cached and appended to each turn;
- **Hot-memory cache**: high-frequency users' profiles/memories in local or distributed caches, cutting vector searches.

#### 3. Asynchronous, Batch-Merged Memory Services

- Memory writes go through a queue (never blocking the conversational response);
- Memory extraction does not run an LLM every turn — batch and merge (every N turns or at session end), reducing write amplification from "one LLM call per turn" to "one or two per session";
- Critical state (task checklists, explicit commitments) writes synchronously for consistency; everything else is asynchronous.

#### 4. Retrieval and Inference Capacity

- Vector store horizontal scaling + per-user/tenant sharding; HNSW parameters (ef, M) tuned against QPS and recall requirements;
- LLM-gateway rate limiting and tiered queueing: per-tenant quotas so one large customer cannot saturate global capacity;
- Size the system by "context tokens per session × peak QPS" for both LLM and retrieval layers; load-test for the knee point.

#### 5. Consistency Trade-offs

- Asynchronous writes mean "this turn's memory takes effect next turn" — acceptable for memory;
- For what isn't (permission changes, explicit commitments), write synchronously;
- Monitor per-layer queue depth and P99: the bottleneck surfaces first in the extraction queue and the LLM gateway, not the app servers.

</details>

**6. In Multi-GPU Data-Parallel Training, Why Must Contrastive Image-Text Learning Gather (all-gather) Embeddings Across GPUs?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Root Cause: Contrastive Learning Needs a "Large Negative Pool"

Image-text contrastive learning (CLIP-style) uses InfoNCE: each sample forms negative pairs with all others in the batch; more and harder negatives yield more discriminative representations. Performance is highly sensitive to the effective batch size.

#### 2. The Problem Data Parallelism Creates

Data parallelism splits one global batch across k GPUs, each holding N/k samples. Computing the contrastive loss locally means each sample sees only N/k−1 negatives — the negative pool shrinks by a factor of k, effectively training with a small batch and hurting discrimination.

#### 3. What all-gather Does

Gathering image/text embeddings from all GPUs (all-gather) builds the full similarity matrix over the **global batch**: every sample contrasts against all N−1 negatives — restoring large-batch training without increasing per-GPU sample storage (only the embedding matrix is added).

#### 4. Engineering Details and Costs

- **Gradient flow**: the gathered embeddings from other GPUs participate in this card's loss, so their gradients must flow back to the owning GPU (otherwise those "negatives" are effectively frozen) — implementations keep a gradient path through the gather (or use stop-gradient variants with known trade-offs);
- **Communication cost**: all-gather moves global-batch × embedding-dim × 2 (image + text) floats; for large models/batches this becomes a bottleneck, often mitigated with gradient accumulation or chunked all-gather;
- **LR and temperature**: with the effective batch enlarged, the learning rate follows linear scaling and the temperature is retuned empirically.

#### 5. Diminishing Returns

Going from thousands to tens of thousands of negatives still helps; beyond that gains taper — which is why the MoCov3/CLIP line of work keeps caring about "enlarging the negative pool efficiently".

</details>

**7. What Mechanism Does Qwen2.5-VL Use in Its Vision Encoder to Improve Inference Efficiency, and What Is Its Core Purpose?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Mechanism: Window Attention

Most layers of Qwen2.5-VL's vision encoder (ViT) use window attention: attention is computed within local windows, with only a few layers keeping global attention — an efficiency design targeting the asymmetry that "visual tokens vastly outnumber text tokens".

#### 2. Core Purpose

- **Compute control**: global attention is O(N²) over all N visual tokens; windowing reduces per-layer attention to within-window compute. Combined with Naive Dynamic Resolution (arbitrary-resolution images become variable-length patch sequences without forced resizing), the attention cost of high-resolution images and long videos drops sharply;
- **Memory savings**: attention matrices no longer need the full N×N; the memory bottleneck of long-video inputs (thousands of frame patches) is greatly eased;
- **Accuracy retention**: visual tokens are strongly local — neighboring patches correlate highly, so mostly-local windows suffice; the few global layers integrate cross-window information, and ablations show the "mostly local + a few global" combination loses little accuracy.

#### 3. Design Logic

- The text-side LLM keeps global attention (few text tokens, important global dependencies);
- The vision encoder's tokens dominate the count (one high-resolution image can yield thousands of tokens), so efficiency wins are maximized there;
- Window attention has ViT precedent (Swin Transformer); Qwen2.5-VL applies it to dynamic-resolution and long-video inputs with a few global layers — a targeted architectural trade for multimodal input characteristics.

#### 4. Relation to Inference Efficiency

The mechanism directly cuts prefill-phase (vision encoding) compute and memory — in multimodal serving, vision encoding is often the cost bulk, so what is saved here is real serving cost.

</details>

**8. What Information Does Graph-Based Encoding Exploit in NL2SQL, and What Core Problem Does It Solve Compared with Treating the Input as a Plain Sequence?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Key Information Exploited: the Schema's Relational Structure

- **Inter-table relations**: JOIN paths formed by primary/foreign keys (which column of which table connects to which);
- **Attribution and attributes**: which table a column belongs to, column types, nullability, value constraints;
- **Semantic association**: correspondences between question entities and schema elements (schema linking), similarity between column names and question words.

This is inherently graph structure: nodes = tables/columns, edges = foreign-key joins, ownership, semantic similarity.

#### 2. The Core Problem with Sequence Encoding: Relations Diluted by Positional Distance

Flattening "question + schema" into a token sequence (the norm for LLM input) leaves relations expressed only implicitly through positional distance: in multi-table JOIN scenarios, "column X of table A joins column Y of table B via a foreign key" appears as two distant fragments, and the model must "guess" joinable columns via attention. The larger the schema (dozens to hundreds of tables), the higher the miss rate — classic errors are wrong tables, mismatched JOIN keys, and confusing similarly-named columns.

#### 3. How Graph Encoding Solves It

- **Explicit relations**: GNN message passing over the schema graph aggregates neighbor information into each table/column's representation — joinable candidate columns become naturally close in representation space, so column disambiguation and JOIN-path selection no longer depend on long-range attention;
- **Structured pruning**: relevance propagation over the graph selects a relevant subgraph (related tables + join paths) for the question, shrinking a hundred-table schema into far less context — saving tokens and cutting noise;
- **Relational inductive bias**: the graph encodes the database designer's join intent into the representations, rather than hoping the model rediscovers it from flat text.

#### 4. Integration in the LLM Era

Pure GNN decoding for NL2SQL is no longer mainstream, but graph thinking lives inside LLM solutions: keeping relation annotations when serializing DDL, schema linking and subgraph selection by graph relevance, and (research line) GNN encoders paired with LLMs. The core is unchanged: **relational structure is either given explicitly or guessed by the model** — the value of graphs is turning "guess" into "given".

</details>

**9. Why Do SFT Evaluations Need Cross-Domain Generalization Tests and Capability-Regression Checks, and What Problems Does Each Uncover?**

<details>
<summary>💡 Show Answer</summary>

SFT nearly always brings two side effects along with target-domain gains — **overfitting to the training domain** and **catastrophic forgetting of general ability**. Judging by target-domain metrics alone hides both, which is why both are mandatory SFT acceptance checks.

#### 1. Cross-Domain Generalization Tests: Finding Overfitting and Style Contamination

- **Method**: evaluate on domains/tasks not included in the SFT data (a finance-SFT'd model tested on medical/legal text; or held-out domains as controls);
- **Problems uncovered**:
  - Domain overfitting: target domain surges while others drop — the model learned surface domain patterns, not transferable capability;
  - Style contamination: target-domain formatting, tone, and jargon bleed into unrelated tasks (the medical model answers coding questions in clinical language);
  - Narrowed instruction following: sensitive only to instruction patterns seen in SFT data; performance drops on paraphrased new variants.

#### 2. Capability-Regression Checks: Finding Catastrophic Forgetting

- **Method**: run the **same** general benchmarks before and after SFT (commonsense reasoning, multi-turn dialogue, math, code, long-context), with strictly aligned decoding settings, and compare;
- **Problems uncovered**:
  - Catastrophic forgetting: systematic loss of general ability (e.g., math scores dropping 10 points after domain tuning);
  - Alignment regression: poor SFT data degrades safety and helpfulness together;
  - Long-context / instruction-following rollback: all-short training samples dilute long-context ability.

#### 3. Acceptance Criteria and Remediation

- Joint gate: target-domain gain ≥ X **and** general-capability drop ≤ Y% — passing the first alone is not a pass;
- Common remediation when failing: mix in general data during SFT (data ratio is the first lever), lower LR/epochs, switch to parameter-efficient tuning like LoRA to reduce drift, or distill base-model ability back;
- **Timing**: this check must complete before entering RLHF — hidden SFT regressions get amplified by RL optimization, and late discovery costs far more rework.

</details>

**10. How Are Transition Dynamics Formalized in Agentic RL, and What Formal Features Distinguish It from Single-Step Decision-Making?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Formal Framework: Agent RL as a (P)OMDP

- **State S**: environment state + the agent's own context (dialogue history, executed actions, intermediate artifacts) — typically partially observable to the agent;
- **Actions A**: generated text, tool calls, code execution;
- **Transition P(s'|s,a)**: the environment's response to an action (API returns, page changes, filesystem mutations) plus the agent's self-update of context — transitions are **stochastic** (the same action may yield different responses) and not fully predictable;
- **Reward R**: sparse and delayed, often given only at termination (task success/failure); intermediate steps mostly get no immediate reward.

#### 2. Formal Differences from Single-Step Decisions (Contextual Bandits)

- **Horizon T > 1**: a bandit ends after one action — no "next step"; agentic RL is sequential decision-making unfolding over many time steps, where early actions reshape the reachable state space (look up the wrong order, and every subsequent action is constrained by it);
- **Transition structure exists**: bandits have no transition dynamics to speak of (actions don't change environment state, or it doesn't matter); the core difficulty of agentic RL is exactly P(s'|s,a) — the environment is stateful, actions have consequences, and consequences branch;
- **Partial observability**: the agent sees observations (tool returns, rendered pages), not the full environment state; history folded into context forms a belief state — making context management itself part of the policy;
- **Delayed reward and credit assignment**: reward arrives at trajectory end, so credit must be assigned to intermediate steps (GAE, Monte-Carlo returns, process reward models); bandit rewards are immediate and need no assignment.

#### 3. Engineering Implications of These Features

- **Expensive rollouts**: each training trajectory requires multi-step real-environment interaction (slow, with side effects) — sandboxes with parallel rollouts and environment simulation are needed for speed;
- **Trajectories can break**: environment timeouts and tool failures truncate trajectories; the training pipeline must handle return estimation on truncated traces;
- **Non-stationarity**: updating the policy changes its own behavior distribution, which changes the interaction distribution with the environment — hence on-policy collection and importance-ratio corrections.

</details>

