# 14.3 Mixed Practical Questions 2026-12-11 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. In Grouped Query Attention (GQA), Why Does the Concatenated Output of All Groups Still Go Through a Linear Projection?**

<details>
<summary>💡 Show Answer</summary>

In GQA, Query has h heads while Key/Value are divided into g groups (g < h) with heads within a group sharing the same K/V. After each group computes attention independently, the outputs are concatenated and passed through one more linear projection (W_O) because:

#### 1. Mixing Information Across Heads

Concatenation merely places head outputs side by side — no interaction between heads. The output projection maps the concatenated h×d_k vector back to d_model: each output dimension is a learned linear combination of all heads, fusing cross-head information. This matches the role of W_O in standard multi-head attention (MHA).

#### 2. Returning to the Residual Stream's Representation Space

The sublayer output participates in a residual add (x + Attn(x)) and must match the input in dimension and representation space. Without W_O, the concatenated vector's shape (h·d_k) and semantics do not fit the residual stream.

#### 3. Keeping the MHA Interface

GQA's motivation is saving KV cache and memory (K/V heads drop from h to g), not changing the layer's external interface. Keeping the output projection lets a GQA layer drop in for an MHA layer directly (e.g., LLaMA-2 70B converted MHA to GQA by mean-pooling K/V heads) with no upstream/downstream changes.

#### 4. The Family Tree

MHA: g = h (no sharing); MQA: g = 1 (all query heads share one K/V — maximal savings, largest quality loss); GQA is the middle ground — the group count sets the trade-off between memory savings and quality.

</details>

**2. When Computing the PPO Probability Ratio, Why Use the Difference of Log Probabilities Exponentiated Rather Than Dividing Probabilities Directly?**

<details>
<summary>💡 Show Answer</summary>

The ratio is π_θ(a|s) / π_θ_old(a|s); implementations typically compute exp(log π_θ − log π_θ_old), mainly for numerical stability:

#### 1. Avoiding Underflow

Per-token probabilities from the softmax can be extremely small in long sequences (down to 1e-30 or lower). Stored and divided directly in fp16/bf16, they easily underflow to 0, making the ratio 0/0 or 0; in log space these values are ordinary floats around −70, comfortably in range.

#### 2. Division Becomes Subtraction with Controlled Error

In log space division turns into subtraction: log ratio = log π_θ − log π_θ_old. Both operands are direct outputs of the network's forward pass (log_softmax), no extra division is needed, and a single exp recovers the ratio. Error passes through one exponentiation instead of accumulating division round-off per token.

#### 3. Implementation Details

- log_softmax is a native framework op implemented stably (subtract-the-max);
- a small constant (e.g., 1e-10) is added before taking logs to prevent log(0) on clamped probabilities;
- some implementations also clamp the ratio (e.g., outside [1−ε, 1+ε]), which is just as convenient to express in log space.

#### 4. Interplay with the Clip

PPO's clipped objective operates on exactly this ratio: clip(ratio, 1−ε, 1+ε). An unstable ratio breaks the clip boundary — an update that should be cut off may "look normal" because the ratio underflowed, so a numerically stable ratio is a precondition for the clip mechanism to work at all.

</details>

**3. Compared with ReAct, What Is the Key Difference of the Plan-and-Execute Design Pattern?**

<details>
<summary>💡 Show Answer</summary>

The key difference is whether the agent has explicit global planning capability:

#### 1. Execution Structure

- ReAct: stepwise reaction — each round is "think → act → observe", with the next action decided purely by the current observation; no upfront plan;
- Plan-and-Execute: a Planner first produces a full task plan (list of sub-steps), then an Executor carries them out step by step — each step may still be handled in ReAct style with tool calls.

#### 2. Cost and Latency Distribution

- ReAct "re-thinks" every step: long tasks accumulate repeated reasoning and high total token spend; the upside is a fast start (action from step one);
- Plan-and-Execute concentrates reasoning in the planning phase (one big inference) and executes more mechanically; cold start is slower (nothing happens until planning completes) but the execution phase is cheaper contextually.

#### 3. Different Correction Mechanisms

- ReAct corrects via in-step feedback: an odd observation adjusts the next step immediately, but it lacks awareness of "the overall route is wrong";
- Plan-and-Execute usually adds a Replan mechanism: on step failure or world-state change, return to the Planner for the remaining steps — global course corrections, but replanning itself costs tokens.

#### 4. Fit

- Clear steps and dependencies (report generation, data-processing pipelines) → Plan-and-Execute;
- Feedback-driven, unpredictable next moves (exploratory debugging, interactive dialogue) → ReAct;
- In practice the two are combined: the Planner provides the skeleton, steps are executed ReAct-style, and key checkpoints trigger replanning.

#### 5. Relation to Short-Term Memory

ReAct's act-observe log naturally forms short-term memory; in Plan-and-Execute it comes mainly from the plan checklist and status annotations of completed steps.

</details>

**4. Why Does Increasing the Number of Input Frames Improve the Performance of Video Reasoning Models Like Video-R1?**

<details>
<summary>💡 Show Answer</summary>

When Video-R1's input frames increase from 16 to 32, performance improves broadly across benchmarks. The root cause: evidence in video understanding is distributed along the time axis, and the frame count determines how much evidence the model can see:

#### 1. Higher Temporal Information Density

- Fast actions and brief events (a gesture, a momentarily visible object) may exist in only a few frames; 16-frame uniform sampling can skip the critical instant entirely, while 32 frames give a denser sampling grid and a higher chance of capturing keyframes.
- Temporal reasoning (action order, causality, speed changes) needs sufficient time resolution; sparse frames force the model to "guess" the intermediate process, while more frames give direct observations of ordering.

#### 2. Longer Yet Undistorted Context

- Frames enter the context as visual tokens, so more frames effectively extend the "visual context length"; unlike text, extra frames add evidence without changing the semantic statement, giving the model more facts to reason over.

#### 3. Significance for RL Training

- Models like Video-R1 train with verifiable rewards (e.g., answer correctness); with richer input evidence, fewer failures are "reasoned correctly but saw too little", so the reward signal better reflects true reasoning ability and gradients become more targeted.

#### 4. Costs and Trade-offs

- Frame count linearly increases visual tokens, and attention compute and memory grow with it — long videos quickly hit context and cost limits;
- Diminishing returns set in beyond the event's actual temporal resolution, where extra frames are redundant; engineering-wise, pick sampling density (uniform sampling, keyframe detection, segment summarization) between task needs (action recognition vs long-video summarization) and token budgets.

</details>

**5. What Unique Challenges Does Evaluating a Conversational Agent Pose Compared with Other Agent Types, and What Are Common Strategies?**

<details>
<summary>💡 Show Answer</summary>

The unique challenge of conversational agents: interaction quality is itself part of the product goal, and there is no single "correct terminal state" — you cannot judge by final state alone.

#### 1. Unique Challenges

- No objective endpoint: task agents (coding, ordering) have verifiable final states (tests pass, order created); a dialogue agent's success is a subjective continuum — relevance, tone, and clarification behavior all matter yet resist boolean checks;
- Process is the product: follow-up questions, error correction, and guidance across turns are themselves evaluated — "correct final answer but exhausting process" is a failure;
- State dependence: evaluation of the same utterance depends on dialogue history; single-turn evaluation without context misjudges.

#### 2. Common Strategies

- Verifiable anchors + process scoring: objectively verify what tools can confirm (queries executed, data correct); score the rest on dimensions (relevance, tone, clarity, appropriate clarification);
- LLM-as-Judge: a strong model scores dialogues against a rubric — calibrate known biases (length preference, self-preference) and validate judge-human agreement on a labeled subset;
- User Simulator: another LLM role-plays the user for multi-turn stress tests (vague asks, mid-dialogue requirement changes, emotional phrasing), measuring sustained interaction and recovery;
- Layered eval sets: single-turn capability set + multi-turn scenario set + adversarial set, measuring baseline quality, state tracking, and robustness separately.

#### 3. Key Principle

Treat process quality as a first-class metric, and constrain subjective scoring with verifiable anchors (tool-call results, fact checks) so evaluation does not become pure impression-scoring.

</details>

**6. How Is an Agent's Long-Term Memory Implemented and Generated?**

<details>
<summary>💡 Show Answer</summary>

Long-term memory is a system that persists across sessions and recalls on demand, as opposed to short-term memory inside the current context window. Implementation spans four stages: generation, storage, retrieval, and updating.

#### 1. Memory Generation (What to Write and How)

- Extractive: an LLM extracts candidate memories from the dialogue stream (user preferences, facts, commitments), e.g., "the user has two kids, prefers concise replies";
- Summarizing: at session end, compress the whole conversation into a structured summary and store it;
- Reflective: synthesize higher-level conclusions over many memories (user profile, behavioral patterns), akin to Generative Agents' reflection;
- Explicit: the user or agent says "remember that I like X" — highest priority.

#### 2. Storage

- A vector store holds natural-language memory entries (each with embedding, timestamp, source session, confidence);
- A structured profile store holds stable attributes (user profile tables, key-value pairs) for exact read/write and conflict detection;
- The two are often combined: profiles for "facts", vectors for "episodes".

#### 3. Retrieval

- At the start of a turn, retrieve Top-k memories by semantic similarity to the current query and inject them into the system prompt or tool results;
- Hybrid ranking: semantic similarity + time decay + usage frequency + importance, so stale memories do not dominate.

#### 4. Updating and Forgetting (the Error-Prone Part)

- Conflict handling: when new information contradicts old memory, decide "append" (a new fact) vs "overwrite" (a state update, e.g., number of kids 2 → 3) — usually LLM-judged, with version history kept;
- Forgetting and TTL: low-value, long-unhit memories are down-weighted or evicted to prevent unbounded growth;
- Compliant deletion: when users request forgetting, there must be a physical deletion path.

#### 5. Engineering Points

The main risks are "writing wrong memories and recalling wrong ones": filter by importance/confidence before writing; after recall, optionally verify "is this memory still valid"; evaluate with cross-session consistency tests (does a preference stated last time take effect now?).

</details>

**7. How Should an Orchestrator Agent Control Its Long Context, and How Are Excessive Context and Hallucination Each Addressed?**

<details>
<summary>💡 Show Answer</summary>

When an orchestrator runs long tasks, its context balloons with system prompts, tool results, sub-agent reports, and history. Context control and hallucination control need separate treatments:

#### 1. Long-Context Control

- **Budget allocation**: treat the context window as a budget — fixed reservation for system prompt and core constraints; quotas for tool results by importance; capped history turns;
- **Structured state instead of raw history**: maintain a task-state file / TODO list (goal, completed steps, key conclusions, pending items); history turns can then be dropped or compressed safely because "truth" lives in the state, not the transcript;
- **Layered compression**: compress early turns into summaries; keep only key fragments + pointers for huge tool outputs (logs, long documents) that can be re-read on demand;
- **Externalized memory**: write bulky information to files or a memory store, keeping only an index in context — "pointers in context, not data";
- **Hard limits and trigger-based compaction**: auto-compact near thresholds, accepting lossy compression (persist key state first).

#### 2. Hallucination Control

- **Evidence constraints**: require "answer only from given material/tool results", attach citations to key conclusions, and say "I don't know" when unsupported;
- **Inject real observations**: hallucination concentrates where the model "imagines world state" — have the agent query first (check the order, read the file), replacing guesses with observations;
- **Post-generation verification**: assert checks on critical actions (amounts, quantities, target objects); citation-conclusion consistency can be verified by a second model or rules;
- **Refusal and escalation**: when evidence is insufficient, output "insufficient information" and escalate — better than a fluent fabrication.

#### 3. How They Connect

Overlong context is itself a hallucination amplifier: key constraints get crowded out and the model "loses its way" in very long contexts (lost in the middle). So fix context first (state externalization, compression, retrieval), then layer evidence constraints and verification on top — hallucination control only gains traction once the context is clean.

</details>

**8. Why Connect an Agent to MCP Instead of Relying Only on Function Calling? When Is Direct Tool Calling Enough?**

<details>
<summary>💡 Show Answer</summary>

Function Calling is the point capability of "model calls a tool"; MCP (Model Context Protocol) is an open protocol for uniformly exposing tools, resources, and prompts. Whether to adopt MCP depends on integration surface and ecosystem needs:

#### 1. Why MCP

- **Reuse and ecosystem**: with FC, every app writes its own integration per tool (auth, descriptions, error handling) and tool markets are app-specific; with MCP, a tool provider implements one Server consumable by any MCP client (Claude Code, IDEs, in-house agents) — the same GitHub/database/internal-system Servers reuse across apps;
- **Capability discovery**: an MCP client can dynamically list a Server's tools/resources/prompts; the toolset can grow or shrink without touching agent code, whereas FC tool lists are usually statically registered in the app;
- **Separation of duties and ops**: auth, rate limiting, and version upgrades converge on the Server side; apps only manage protocol connections — broken tools get fixed in the Server, no agent release;
- **Standardized authorization and security boundaries**: MCP's OAuth flow and resource boundaries are more auditable than bespoke FC schemas.

#### 2. When Plain Function Calling Suffices

- Small, stable toolset (a few built-ins) with no cross-app reuse needs;
- Tools and the agent live in one repo/team — changing a tool ships with the agent;
- Latency-sensitive: MCP adds an inter-process/service hop; local function calls are more direct;
- No runtime capability discovery needed.

#### 3. Decision Criteria

The criterion is not "which protocol is fancier" but whether tool supply and consumption are separated: many apps × many tools, third-party providers, dynamic discovery, unified governance → MCP; single app, few stable built-ins → direct FC. They are not mutually exclusive either: tools exposed via MCP Servers still reach the model in a function-call-like form.

</details>

**9. An Agent Claims the Task Is Done — How Do You Verify It Actually Completed? Is That Acceptance or Just Hearing a Report?**

<details>
<summary>💡 Show Answer</summary>

An agent's self-report is not acceptance. Acceptance means verifying, with evidence independent of the agent, that the world state has reached the goal. The distinction is the evidence source — what it said vs what actually happened in the system.

#### 1. Why Self-Reports Are Untrustworthy

- The agent's "done" judgment comes from its own context and reasoning; models misreport due to missing context, misread tool results, or instruction-pleasing;
- Classic incident: the reply says "refund processed" while the API was never called correctly, the amount is wrong, or it refunded twice — the text is fine, the world is not.

#### 2. Workable Acceptance Mechanisms

- **Result verification (world-state queries)**: for every claimed action, verify side effects through an independent channel — refunds via payment records, emails via send logs, file writes by reading the file. Keep the verification channel separate from the execution channel so the agent never "checks itself";
- **Predefined acceptance criteria (assertion-based)**: define machine-checkable completion conditions before the task starts (target file exists and contains X, DB record status is Y, API returns Z); run the assertion script at the end — done means assertions pass;
- **Structured receipts**: require tool calls to return structured results (success/failure, affected rows, transaction ID); the agent's completion claim must cite receipt evidence, not paraphrase in prose;
- **Audit-log reconciliation**: reconcile the agent's claimed action sequence against system audit logs to catch hallucinated actions ("claimed but never logged").

#### 3. Design Principles

- Model "task completion" as "acceptance criteria passed", not "the model says so";
- High-risk actions (payments, deletions, outbound messages) must gate on verification or human confirmation;
- Feed acceptance results back into the eval set: failed acceptance cases are the most authentic samples for agent reliability evaluation.

</details>

**10. Recall Improved from 0.72 to 0.89 — What Are the Absolute and Relative Gains, and What Eval Set, Sample Size, and Reproducibility Does This Claim Require?**

<details>
<summary>💡 Show Answer</summary>

This question tests evaluation rigor: get the numbers right, then answer whether the numbers can be trusted.

#### 1. The Numbers

- Absolute gain: 0.89 − 0.72 = 0.17, i.e., 17 percentage points;
- Relative gain: 0.17 / 0.72 ≈ 23.6%.
- Wording matters: saying "17% improvement" is wrong (confusing percentage points with percent); state both explicitly in reports.

#### 2. Eval Set Requirements

- **Fixed and versioned**: run old and new systems on the same frozen eval set (versioned, snapshotted); never "new system on new data";
- **Representative coverage**: match the real query distribution (long tail, paraphrases, multi-intent), stratified by difficulty/category so gains cannot come from one easy slice;
- **Label quality**: dual annotation with adjudication; inter-annotator agreement (e.g., Cohen's kappa) reported as an eval-set quality metric;
- **No leakage**: the eval set must not participate in index tuning or embedding fine-tuning, or the gain is overfitting to the eval set.

#### 3. Sample Size and Significance

- Power analysis for a two-proportion test: to resolve 0.72 vs 0.89 at α=0.05, power 0.8, each group needs on the order of hundreds of samples (exact figure depends on design); with too few samples, a 0.17 gap may fall inside the confidence interval;
- Report confidence intervals, not just point estimates — ideally paired bootstrap CIs;
- With stratified categories, apply multiple-comparison correction (Holm/Bonferroni) so a "significant gain in one slice" is not a coincidence.

#### 4. Reproducibility

- Fix random seeds, retrieval parameters (top-k, rerank thresholds), and model versions (commit hashes for embedding/reranker/LLM);
- Traceable data snapshots (which corpus version built the index);
- One-button rerun scripts with archived artifacts so others can reproduce the same numbers in the same environment;
- Ablation: confirm the gain comes from the claimed change (e.g., adding hybrid retrieval), not from unrelated mixed-in modifications.

</details>

