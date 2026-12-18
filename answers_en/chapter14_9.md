# 14.9 Mixed Practical Questions 2026-12-18 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. What Is DeepAgents, and What Is Its Relationship with LangGraph?**

<details>
<summary>💡 Show Answer</summary>

#### 1. What DeepAgents Is

DeepAgents is the LangChain team's open-source "deep-task agent" framework (the `deepagents` library), inspired by systems like Claude Code and Deep Research that can work autonomously for long stretches. It pre-packages the shared capabilities of such systems:

- **Planning tools**: built-in todo write/update tools so the agent lists a plan first and maintains progress during execution (the key to not getting lost in long tasks);
- **Virtual filesystem**: built-in ls/read/write/edit file tools so intermediate artifacts land on disk instead of crowding the context;
- **Sub-agent spawning**: a built-in task tool to spawn sub-agents for isolated subtasks (context isolation);
- **A detailed system prompt**: extensive built-in instructions for long-task behavior (when to plan, when to delegate, avoid finishing prematurely).

#### 2. Relationship with LangGraph: Wrapper over Runtime

DeepAgents is **built on top of LangGraph**:

- LangGraph provides the underlying runtime — graph state machines, checkpoint persistence, human-in-the-loop interrupt/resume, streaming control;
- DeepAgents is a high-level wrapper pre-configured for the "deep task" pattern: you get a ready-made deep-agent loop (plan-execute-delegate-persist) instead of building it from scratch;
- Analogy: LangGraph is to DeepAgents what an orchestration engine is to an out-of-the-box architecture template.

#### 3. Selection Guidance

- Prototyping a deep-research/long-task agent → use DeepAgents directly (defaults cover ~80% of cases);
- Need custom control flow (complex branching, approval chains, bespoke state, non-standard loops) → drop down to LangGraph and model it directly; DeepAgents' built-in loop becomes a constraint;
- Practical path: validate the business case with DeepAgents first, then migrate/sink to LangGraph when framework assumptions conflict with the business — the dependency makes this gradual, not a rewrite.

#### 4. Limitations

DeepAgents' built-in pattern is tuned for "research + coding" long tasks; enterprise needs like deep domain tooling, industry approval flows, and multi-tenant isolation still require work at the LangGraph or application layer.

</details>

**2. When a RAG System Answers Wrong, Tweaking the Prompt, Swapping Models, or Raising Top-K Is Just Gambling — How Do You Locate Which Layer Lost the Evidence?**

<details>
<summary>💡 Show Answer</summary>

The right response to a RAG error is not parameter tweaking but **attribution first: at which layer was the evidence lost**? Probe the four-layer pipeline layer by layer:

#### 1. Layer 0: Knowledge-Base Coverage (rule this out first)

- Question: the answer simply isn't in the knowledge base — no parameter saves you; the correct behavior is refusal;
- Probe: manually confirm the source document exists, is in indexing scope, and survives permission filtering;
- If coverage is missing → add the data source; stop here.

#### 2. Layer 1: Retrieval Recall

- Question: the document is in the corpus but never recalled (bad chunking, embedding mismatch, query-vs-document wording gap);
- Probe: craft the query against the known correct document and measure recall directly — is it in top-k?
- If not → fix chunking, swap/fine-tune the embedding, add query rewriting, adopt hybrid retrieval; **raising top-k just drags garbage in with it — the last resort**.

#### 3. Layer 2: Rerank

- Question: recalled but squeezed out of the final top-k by the reranker;
- Probe: diff the recall list against the list actually sent to the LLM — was the correct document dropped midway?
- If yes → tune the reranker/threshold; check whether the reranker itself was fooled by "similar-but-irrelevant" chunks (the hard-negative problem).

#### 4. Layer 3: Context Assembly

- Question: the evidence made it into the context but wasn't used — poor position, truncated, mixed with conflicting chunks, broken formatting;
- Probe: feed the LLM just the hand-picked correct document plus the question (isolated test). Correct answer? Then assembly is the problem; move the evidence to the front, cut distractor chunks, and retry.

#### 5. Layer 4: Generation

- Question: the evidence is right there in the context and the model still answers wrong;
- Probe: check whether instructions demand "answer only from the material" and require citations; only now does swapping models/tuning prompts make sense — and distinguish "capability insufficient" from "instructions failed to constrain".

#### 6. Engineering It: Automated Attribution

Every layer has a measurable metric — recall@k, rerank retention, citation hit rate, faithfulness. Run badcases through the layered probes automatically and output an "evidence-lost-at" label per case; when fixing, **change one layer at a time** and run regression evals. That turns "tweaking parameters" from gambling into an evidence-based engineering action.

</details>

**3. What Are the Common Failure Modes When an Enterprise RAG Goes from Demo to Production, and How Do You Validate with Real Badcases, Eval Sets, and Pipeline Metrics?**

<details>
<summary>💡 Show Answer</summary>

The fundamental Demo-vs-production gap: demos use hand-picked clean data, no permissions, and single-turn Q&A; production faces dirty data, permissions, long tails, multi-turn, and cost constraints. Failure modes and the validation system:

#### 1. Common Failure Modes (by Layer)

- **Data layer**: dirty ingestion (poor scan-OCR, duplicate conflicting versions); document-level ACLs not wired into retrieval (unauthorized recall); stale indexes yielding outdated answers;
- **Chunking layer**: tables/code/multi-column layouts cut into semantic fragments ("bad chunks");
- **Retrieval layer**: domain-term vs colloquial-query wording gap, multi-intent queries confusing recall, rare terms/exact identifiers failing vector recall;
- **Generation layer**: answering without evidence (hallucination), citation misalignment (cites A, answers with B), unresolved multi-document numeric conflicts, over- or under-refusal;
- **Engineering layer**: latency/cost blowups, missing multi-turn context management, no evaluation infrastructure so issues silently pile up.

#### 2. The Badcase Loop (Raw Material for Validation)

- Auto-archive online failures: negative user feedback, low citation hit rates, failed manual spot checks;
- Attribute each badcase (which layer lost the evidence — see the banked question) — the attribution label dictates the fix direction;
- Fixed cases enter the regression eval set — never step in the same hole twice.

#### 3. Stratified Eval-Set Design

- Stratify **by failure mode**: dedicated subsets for permissions, recency, tables, multi-hop, refusal — each with its own metrics; aggregate accuracy hides long-tail collapse;
- Each subset has explicit expected behavior (which documents to hit, answer or refuse);
- Version-frozen, periodically refreshed from online traffic.

#### 4. Pipeline Metrics (Locate Improvements Layer by Layer)

- Retrieval: recall@k / MRR (by query type);
- Rerank: correct-document retention rate;
- Generation: citation hit rate, faithfulness, refusal accuracy;
- End-to-end: task success rate, latency, per-query cost.
- Why the linkage matters: when E2E degrades, the pipeline metrics directly name the regressing layer — instead of "tune everything again".

#### 5. Release Cadence

New indexes/models/parameters run shadow-traffic comparisons first, then canary rollout; every rollout binds a regression eval and a rollback plan. The distance from demo to production is turning every layer above from "seems to work" into "measured, closed-loop, with a plan B".

</details>

**4. Will CLI Replace MCP? How Should the Relationship Between the Two Be Understood?**

<details>
<summary>💡 Show Answer</summary>

This is the debate between two tool-access routes: **MCP (the standardized protocol) vs CLI (letting the agent drive command-line tools directly)**. Conclusion first: neither fully replaces the other — they coexist in layers with converging boundaries.

#### 1. Each One's Strengths

- **MCP's value**: cross-app reuse (implement once as a Server, any client consumes), standardized capability discovery (dynamically list tools/resources), centralized auth and governance (OAuth flows, auditable boundaries), and the right fit for "service-ized capabilities" (databases, SaaS APIs, enterprise systems);
- **CLI's value**: extreme composability (pipes, redirection, argument combinations express complex operations), a ready-made human ecosystem (thousands of mature command-line tools at zero adaptation cost), rich agent priors (training corpora are full of shell usage), and direct debuggability (the command is the log; errors are visible).

#### 2. The Boundary (Why Neither Wins Overall)

- **Local development environments** (files, git, builds, ops scripts): CLI is more natural — capabilities already exist and compose flexibly; wrapping each one as an MCP Server is negative ROI;
- **Standardized capability distribution across teams/apps**: MCP is the right answer — you cannot require every user to install the right CLIs, and exposing enterprise APIs as raw shell commands defeats auth and audit (the protocol layer exists for that);
- **Different security boundaries**: CLI's capability boundary equals the shell's (broad and dangerous — contained by sandboxing and permissions); MCP's boundary is the Server's explicitly exposed toolset (small and clear — natural least privilege).

#### 3. The Convergence Trend

- CLI tools get wrapped by an MCP Server for multi-client exposure (local capability, service-ized);
- MCP Servers increasingly absorb CLI thinking (exposed resources/prompts resemble directly composable commands);
- Mature agents mix both: local operations via shell, standardized external capabilities via MCP.

#### 4. Decision Criteria (Complements the banked "Why MCP Instead of Just Function Calling")

Ask three questions: are the capability's **provider and consumer separated** (yes → MCP)? Is the runtime **local or service-ized** (local → CLI fits better)? Is **cross-app reuse and centralized governance** needed (yes → MCP)? CLI and MCP are not competitors — they answer two different needs: local composability and standardized distribution.

</details>

**5. When Unifying Multi-Source Documents into a Standard Output, How Do You Prove the Unification Isn't Masking Problems? What Should Be Sampled and What Accepted Against?**

<details>
<summary>💡 Show Answer</summary>

The risk of a unified parsing layer (many formats → one schema) is precisely that "everything looks successful": rare-format failures get swallowed, lost fields get default-filled, meaning drifts in format mapping — downstream always receives structurally valid data while problems hide silently. Proving no masking needs layered sampling plus hard acceptance metrics.

#### 1. What to Sample

- **Stratify by source format** (not overall random): equal sampling per source format with mandatory rare-format coverage — otherwise 95% PDF samples drown the 5% Excel problems;
- **Round-trip checks**: render the parsed result back to an approximation of the source format and compare with the original — only restorable content counts as "actually parsed";
- **Field-level alignment audit**: map every standard-schema field against the source's native fields and list "source-has, standard-lacks" fields (the mapping-loss manifest);
- **Edge-case set**: merged-cell tables, multi-column layouts, scanned documents, encrypted files, oversized documents — where unification silently degrades most.

#### 2. What to Accept Against (Hard Metrics)

- **Coverage**: parse success rate, field fill rate, and null rate per format — compared against source-format traits (a null-rate spike = a mapping hole in that format);
- **Accuracy**: field-level sampled human-verification accuracy; key-entity retention (names, dates, amounts — unrecoverable downstream once lost);
- **Consistency**: cross-format agreement rate when the same content exists in multiple formats (disagreement = one format's mapping is biased);
- **Downstream proxy metrics**: downstream retrieval/QA performance on unified output, before vs after unification — the final standard; if upstream metrics look great but downstream degrades, the structure is right and the semantics were lost.

#### 3. Mechanisms (Not Just Sampling)

- **Make failures explicit**: parse failures and degradation paths must be recorded and monitored (fail counters, degradation flags); silent empty outputs are forbidden;
- **Versioned golden-set regression**: freeze golden samples per format; run on every parser change;
- **Transparent degradation**: unparseable parts carry an "unparseable source" marker in the standard output instead of being dropped.

#### 4. The Acceptance Bar

The bottom line: **any information loss perceivable downstream must be visible in the unification layer's metrics** — if sampling misses a loss that hurts downstream, the sampling dimensions are under-designed; derive new sampling dimensions from downstream badcases.

</details>

**6. Why Does Dynamic-LLaVA Use 0-1 Binarized Masks for Sparsification During End-to-End Training, but Directly Drop Tokens at Inference?**

<details>
<summary>💡 Show Answer</summary>

Background: in multimodal LLMs, visual tokens dominate the KV cache, making visual-token sparsification the key to inference speedups. Dynamic-LLaVA's two-stage design embodies a general engineering paradigm: **train with soft surrogates (learnable), serve with hard decisions (executable)**.

#### 1. Training: 0-1 Binarized Masks

- The keep/drop decision participates in end-to-end training as a mask — the mask path keeps gradients flowing, so the model can **learn** "which visual tokens are worth keeping" (rather than relying on fixed heuristics);
- Physical deletion is infeasible during training: deleted positions cannot receive gradients, and the discrete drop decision is non-differentiable — the policy could never be optimized;
- Masks let "what to keep" be jointly optimized with the task objective — the sparsification strategy adapts to the downstream task.

#### 2. Inference: Direct Token Dropping

- Inference has no training requirement; the goal is **real compute and memory savings** — hard deletion (physically cropping the sequence) is what actually delivers it;
- The mask executes at inference as "positions with 0 don't attend / don't write KV", equivalent to direct dropping — but the judgment standard comes from the trained policy.

#### 3. The Key: Cross-Stage Consistency

The training-time masked sparsification and the inference-time hard drop must follow the **same retention criteria** — if the learned retention policy and the executed drop rule diverge, inference distribution drifts from training distribution and quality degrades. This is the core correctness constraint of such methods.

#### 4. The Generalized View

"Differentiable surrogate in training, hard execution in deployment" is the universal paradigm of model compression: quantization (pseudo-quantization with STE in training, integer ops in inference), pruning (masks in training, weight removal in deployment), sparse attention alike — all because discrete decisions are non-differentiable, forcing continuous approximations for training and discrete execution for serving.

</details>

**7. What Key Configurations Does a Single Agent Need in CrewAI to Function Well in Multi-Agent Collaboration?**

<details>
<summary>💡 Show Answer</summary>

CrewAI enforces a "role-based" mental model for every agent; the key configurations are three core elements plus capability items:

#### 1. The Three Elements (the Framework's Core Abstraction)

- **role**: the agent's responsibility in the team (e.g., "senior market analyst") — written directly into the system prompt as the identity;
- **goal**: the desired outcome direction (e.g., "produce actionable growth recommendations") — the goal statement driving task execution;
- **backstory**: background/domain knowledge (e.g., "10 years in SaaS, strong at competitive analysis") — supplying context and behavioral style.

All three are concatenated into the agent's system prompt — they are not metadata decoration but the actual source of behavior.

#### 2. Capability and Constraint Settings

- **tools**: the agent's toolset (only what the role needs — least privilege);
- **llm**: model selection per role (strong model for planners, fast model for executors);
- **max_iter / max_execution_time**: loop and timeout guards;
- **allow_delegation**: whether the agent may delegate to others (the key switch in hierarchical processes).

#### 3. Collaboration Mechanics

- A Crew is orchestrated by **process**: sequential (tasks in order) or hierarchical (a manager agent dispatches dynamically, with delegation and inquiry);
- Tasks are the work units: description + expected_output bound to an agent — the more verifiable the expected_output, the more controllable the collaboration.

#### 4. Design Points (Where Collaboration Quality Is Decided)

- Write role/goal/backstory as a three-part form: clear responsibility, verifiable goal, domain-constrained background — vague goals manifest as buck-passing or duplicated work across agents;
- Non-overlapping responsibility boundaries: two agents whose roles cover the same duty produce duplicate outputs; partition explicitly;
- General lesson: whatever the framework, the first principle of multi-agent collaboration is "each agent's responsibility boundary and acceptance criteria are crisp" (echoing the banked Multi-Agent vs single-agent question).

</details>

**8. In a Retrieval-Augmented System, What Content Is Suitable for Building Inverted-Index Keyword Entries, and What Is the Purpose?**

<details>
<summary>💡 Show Answer</summary>

The selection rule in one sentence: build inverted-index entries for content from which **precise keywords can be extracted and those keywords carry retrieval value** — exact matching is the inverted index's strength; semantic generalization is the vector's; they complement each other.

#### 1. Content Worth Indexing (Often Overlooked)

- **Structured metadata**: table column/field names, document titles, authors, product SKUs, error codes, regulation clause numbers — these "strong identifiers" have poor separation in vector space (lexically adjacent column names embed almost identically), while literal exact matching works;
- **Derived text**: image captions / OCR text, audio transcripts — images and audio cannot be text-vector-searched directly; their content must be extracted into words before indexing (caption quality determines image retrievability);
- **Domain terms and abbreviations**: professional codes and internal jargon — vectors generalize poorly on rare out-of-distribution words; the inverted index hits them exactly.

#### 2. The Purpose

- Fill the exact-match blind spot of vector retrieval: for a query like "which table has the refund_amount field", pure vector recall almost always fails (semantic generalization drags in every money-related table); the inverted index hits the literal string;
- Raise overall recall and user trust: exact-identifier hits show the user "the system really found that term", not "something semantically close";
- This is one concrete payoff of hybrid retrieval (BM25/inverted + vector) — hybrid's value is not just dual-path recall over body text, but bringing metadata and derived content into the searchable scope.

#### 3. Engineering Points

- Such content usually lives in the **metadata layer**, not the body text — index construction must explicitly extract them as searchable fields (many RAG systems fail here: only the body got indexed);
- Derived text (captions/OCR) quality determines effectiveness; spot-check after generation;
- Apply field weighting at query time (titles/column names above body text) so exact matches are not drowned by body-text noise.

</details>

**9. Why Is Directly Discarding an Agent's Historical Interaction Trajectories a Waste of Resources, and How Can They Be Reused?**

<details>
<summary>💡 Show Answer</summary>

Every agent run produces a full trajectory (goal, steps, tool calls, intermediate results, outcome). Discarding it wastes three kinds of assets:

#### 1. What Is Wasted

- **Compute**: similar tasks get re-explored — the path that took 5 failed attempts last time starts from scratch again;
- **Experience**: the methodology implicit in successful trajectories (what to check first for this task class) and the pitfall lists in failed ones all vanish with the session;
- **Data**: those trajectories could have become eval samples, distillation data, or RL experience — discarding forfeits free data accumulation.

#### 2. Four Reuse Paths

- **Crystallize into memory/skills** (cheapest): distill generalizable steps into experience cards/skill descriptions, stored for later retrieval — "for this task class, check permissions first";
- **Convert into evaluation data**: successful trajectories define "the standard approach", failed ones define "known failure modes" — failures are the most valuable eval samples (echoing the banked acceptance-feedback question);
- **Distillation training data**: high-quality trajectories, after process verification, feed SFT (filter first — see the banked trajectory-filtering question: bad trajectories teach bad behavior);
- **RL experience**: serve as rollout data for RLHF/GRPO-style training.

#### 3.落地 Mechanics

- **Structured persistence**: a trajectory is not just a transcript — store structured fields (task type, step sequence, tool calls, outcome, failure-reason labels), otherwise it cannot be retrieved or reused;
- **Periodic distillation**: raw trajectories are voluminous and noisy; periodically distill them into concise experiences/skills with a strong model (compression ratio and filtering per the banked memory-compression question);
- **Three feedback loops**: memory store (short-term reuse), eval set (quality assurance), training pipeline (long-term capability) — one trajectory asset serving three purposes.

#### 4. Caveats

- Desensitize trajectories containing sensitive data (user data, internal system details) before storing;
- Trajectory quality varies: filter by "process verification + result alignment" before reuse — storing garbage trajectories is worse than discarding them (they pollute memory and training data).

</details>

**10. In Multimodal Image Preprocessing, What Roles Do min_pixels and max_pixels Play Respectively?**

<details>
<summary>💡 Show Answer</summary>

Background: multimodal models (e.g., the Qwen-VL series) cut images into patches that enter as tokens — token count scales with total pixels, which directly drives compute, memory, and context usage. min_pixels and max_pixels are the lower and upper bounds on that scale.

#### 1. min_pixels: The Floor

- **Prevents information loss**: tiny icons, thumbnails, or screenshot crops could otherwise encode so few tokens that critical details vanish (unreadable text, disappearing small objects);
- Images below the floor are **upscaled** to the minimum — guaranteeing every image has enough visual tokens to carry its information;
- Typical values: the Qwen-VL family defaults around 4×28×28 ≈ 3136 pixels.

#### 2. max_pixels: The Ceiling

- **Cost control**: an unconstrained 8K image can produce tens of thousands of tokens, exploding attention compute and memory; the ceiling caps per-image token count;
- For multi-image/video inputs, this cap is the implementation of a **per-image token budget** — total context = Σ per-image tokens, and no cap means runaway cost;
- Images above the cap are scaled down into range.

#### 3. Working with smart_resize

smart_resize adjusts dimensions within the [min_pixels, max_pixels] constraints while keeping height/width multiples of factor (patch_size × merge_size) — three constraints working together: alignment (don't break the patch grid), floor (preserve information), ceiling (control cost).

#### 4. Tuning Trade-offs

- min too high: simple images waste compute;
- max too low: fine-grained tasks suffer — OCR, small-text reading, and chart numbers are resolution-sensitive; over-compression kills accuracy;
- Set per task: defaults for general chat, higher ceilings for document/OCR tasks, lower ceilings for multi-image throughput scenarios.

#### 5. The General Lesson

These two parameters are essentially "visual token budget management" — isomorphic to context management on the text side: information fidelity versus compute cost is a permanent trade-off, and the parameters are its knobs.

</details>

