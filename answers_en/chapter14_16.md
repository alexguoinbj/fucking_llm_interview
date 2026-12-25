# 14.16 Mixed Practical Questions 2026-12-25 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. Are Metrics Like "0% Fabrication Rate and 100% Accuracy" Credible? How Should the Evaluation Set Be Designed?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Why "Perfect Metrics" Are Almost Never Credible

Real LLM systems一定 fail on hard cases, edge cases, and ambiguous queries — **0% fabrication + 100% accuracy violates that common sense**. Perfect metrics usually point to problems with the evaluation itself, not a perfect system:

- **Eval-set leakage**: evaluation questions overlap the indexed corpus/training data (the model "memorized the answers");
- **Over-easy samples**: only simple factual queries — no hard cases (multi-hop, ambiguous, time-sensitive, unanswerable samples);
- **Broken metric definitions**: "0% fabrication rate" may simply mean **there is no fabrication-detection mechanism** — without attribution and fact-checking, fabrication cannot even be measured;
- **No baselines**: no comparison against human performance or stronger models to judge whether the number is plausible.

#### 2. Eval-Set Design Requirements

- **Stratified coverage**: stratify by question type, difficulty gradient, document type; must include "unanswerable" refusal cases and edge cases;
- **Leakage prevention**: eval sets isolated from the indexed corpus and development iterations (version-frozen);
- **Labeling quality**: dual annotation + adjudication, with agreement rates reported;
- **Keep the failures**: badcases are the most valuable part of an eval set (echoing the banked evaluation questions).

#### 3. Auditing Suspicious Metrics

- **Human spot-checks**: randomly sample answers against ground truth to verify the metric matches reality;
- **Probe injection**: deliberately ask questions absent from the knowledge base — is the fabrication rate really 0%? (Measuring fabrication requires a detection mechanism to exist first);
- **Baseline comparison**: compare against human answers and SOTA models — numbers exceeding human performance deserve special suspicion;
- **Difficulty stratification**: if the hard-case subset also shows 100%, the evaluation is almost certainly broken.

#### 4. What Healthy Metrics Look Like

Nonzero hard-case failure rates, stratified differences, confidence intervals, failure-sample analyses, well-defined measurement definitions. **The value of evaluation lives in the failures, not the perfect score** — an eval set that exposes a 5% failure rate and guides improvement is far more valuable than one showing 100%.

</details>

**2. How Do You Control the Token Cost of AI Coding Tools?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Cost Structure: Where the Money Goes

The dominant cost of AI coding tools is **input context**: repo structure, file contents, and conversation history resent with every request; then output tokens and the amplification of multi-turn back-and-forth. Controlling cost = controlling per-request context size + reducing request count + lowering unit price.

#### 2. Control Measures

- **Load context on demand**: don't stuff the whole repo into context — load only task-relevant files (tools read on demand); keep AGENTS/CLAUDE.md lean (global conventions, not details);
- **Session management**: compact long sessions periodically; start new sessions for new tasks so unrelated history doesn't accumulate (see the banked /compact vs /clear question);
- **Cache utilization**: system prompt and stable prefixes hit the prompt cache (cache reads ≈ 1/10 of regular input price) — prefix stability is the key;
- **Model tiering**: cheap models for simple tasks (completion, small edits, formatting), strong models for complex refactors and architecture — switch at task boundaries (switching costs cache rebuilding; see the banked model-switch cost question);
- **Front-load deterministic work**: run lint/tests/formatting locally — don't burn tokens asking the model things you can verify yourself;
- **Task granularity**: split big tasks small — per-request context stays bounded and retry costs stay low.

#### 3. Measurement and Governance

- **Accounting**: token consumption per task / per person / per model; establish a per-task cost baseline;
- **Anomaly detection**: cost spikes usually mean context leakage (files growing every turn) or retry loops — a first-class monitoring signal;
- **Joint metric**: token savings must not sacrifice quality — evaluate "token cost + rework rate" together (a cheaper model's savings can be eaten by rework).

#### 4. Rules of Thumb

Context is the first driver of cost — **every request carries only the minimal context that task needs**; cache hit rate and model tiering are the two biggest levers; cost governance starts with measurement (no stats, no optimization).

</details>

**3. How Do You Design a Secure Tool-Invocation Mechanism?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Design Principles: Default-Deny, Least Privilege, Human-in-the-Loop, Fully Auditable

Tool invocation is the agent's "hands" — and the main risk entrance (data exfiltration, misoperation, the execution channel of prompt injection). Secure design has five layers:

#### 2. The Five-Layer Design

- **Registration & description layer**: tool descriptions are themselves a prompt-injection surface (malicious data can induce tool misuse) — descriptions need review; sensitive tools unregistered by default;
- **Argument validation layer**: strict schema validation, argument range/allowlist checks (target paths must be inside allowed directories, amount caps) — preventing argument injection and out-of-scope operations;
- **Permission layer (least privilege)**: each agent/session exposes only the tools **the current task requires**; dynamic grants — authorized at task start, revoked at end; dangerous tools get separate switches;
- **Execution layer**:
  - Dangerous-operation tiering: read-only/reversible ops auto-approved; irreversible/high-risk ops (delete, pay, outbound sends, production changes) force human confirmation + second verification;
  - Execution isolation: high-risk tools run in a sandbox (file/network/process isolation — see the banked sandbox question);
- **Audit layer**: full call logs (who, when, what arguments, what returned, success) + anomaly alerts (call-frequency spikes, permission-violation attempts).

#### 3. Defense in Depth: Injection and Content Safety

- **Handling tool-returned content**: tool results (web pages, files, API data) may carry malicious instructions — mark results as "data" not "instructions", filter/escape before entering context;
- **Rate and budget limits**: per-tool call-frequency limits, task-level budgets — preventing induced infinite calls;
- **Output-side constraints**: tool results must not flow directly to the user as the final reply (preventing data exfiltration through the LLM — the classic indirect-injection path).

#### 4. Echoes of Related Banked Questions

Sandbox-vs-approval (approval is a judgment, sandbox a boundary) — see the banked sandbox question; MCP access auth and governance — see MCP vs Function Calling; error-backfeeding injection risk — see the error-backfeeding question. Secure tool invocation is where all these mechanisms assemble on the "execution channel".

</details>

**4. What Responsibilities Must a Complete Agent Harness Cover? How Do You Divide the Main Loop, State & Recovery, Context, Tool Execution, Safety, and Acceptance?**

<details>
<summary>💡 Show Answer</summary>

#### 1. What a Harness Is: the Agent's Runtime Infrastructure

A harness is the runtime wrapping the model — the model handles reasoning and decisions; the harness makes those decisions **reliably executable, recoverable, observable, and safe**. The same model on different-quality harnesses performs worlds apart — harness quality determines how much of the model's capability is realized.

#### 2. The Six Responsibility Subsystems

- **Main loop (agent loop)**: drives the plan→act→observe cycle, termination conditions, step/budget control, retry policy (echoing the banked ineffective-loop and fault-tolerance questions);
- **State & recovery**: checkpoint persistence, resume from interruption, crash recovery — state externalized so tasks resume from any point (echoing the banked state-externalization and session-resume questions);
- **Context management**: window budget allocation, history compression, retrieval-style context injection (on-demand, not stuffed);
- **Tool execution**: registration/discovery, argument validation, timeouts, idempotency, concurrency limits, structured results (see the banked secure tool-invocation question);
- **Safety & permissions**: approval flows (human/auto), sandboxed execution, deny rules, injection defense (see the banked sandbox and approval questions);
- **Acceptance & observability**: result-acceptance assertions (never trusting self-reports), full trajectory logs, metric instrumentation (steps, tokens, tool success rates).

#### 3. The Division Rationale: Separate by Change Frequency and Concern

- Main-loop strategies vary by task type (different loop templates per task);
- Toolsets vary per task (which tools to register);
- Safety and acceptance are relatively stable (cross-task defense lines);
- Context and state are infrastructure (shared across all tasks);
- Each subsystem can be tested independently (loop logic unit-testable, acceptance assertions enumerable) — that testability is the check on whether the division is right.

#### 4. Relation to the Model: Decoupled

The harness is decoupled from the model (one harness, swappable models, multi-model routing) — so "model upgrades" and "infrastructure improvements" are two non-blocking evolution tracks. Harness maturity (recovery capability, acceptance strictness, safety-layer completeness) often decides whether an agent product can reach production more than the model choice does.

</details>

**5. Assume Each Step Has a 94% Success Rate and Steps Are Independent — 20 Consecutive Steps Succeed with ~29% Probability. Do Real Agent Tasks Satisfy These Assumptions, and How Should End-to-End Success Be Measured?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Math Fact: the Multiplicative Curse of Serial Tasks

0.94^20 ≈ 29% — even at 94% per-step reliability, a 20-step serial task succeeds end-to-end only about a third of the time. The arithmetic reveals: **long-task end-to-end success is crushed jointly by step count and per-step reliability**, and more steps crush it harder.

#### 2. Real Tasks Violate Both Assumptions

- **Independence fails**: failures are correlated — one weak link (poor retrieval quality) fails several consecutive steps together; a wrong state from step k makes step k+1 more likely to fail (error cascades);
- **Per-step rates are uneven**: difficulty varies — some steps 99% (formatting), some 70% (complex reasoning); end-to-end success is dominated by the **weakest steps**, not the average 94%;
- **The 94% itself is an estimate**: small-sample estimates have wide confidence intervals (±5% common); the true distribution may not even be 94%.

#### 3. How to Actually Measure

- **Measure end-to-end directly**: success-rate distribution over N full task runs (echoing the banked nondeterministic-evaluation question — distributions over multiple runs, never a single run);
- **Per-step instrumentation**: each step's success rate tracked and visualized separately — find the weak steps (the highest-leverage improvement target);
- **Failure attribution**: which step failed, what type, and the recovery rate after failures — separating "systematic failures" from "occasional ones";
- **Correlation structure checks**: do consecutive failures cluster (the signal of correlated failures)? That decides whether to harden individual steps or add recovery mechanisms.

#### 4. Engineering Implications

- The optimal levers for end-to-end success: **fewer steps** (coarser decomposition / more automated steps) or **hardening the weak steps** — not uniformly improving everything;
- Architectural insight: at high step counts, failures are unavoidable — **checkpoints and recovery matter more than per-step reliability** (resume from the breakpoint instead of restarting);
- Reporting discipline: end-to-end success rate + per-step metrics + confidence intervals; never a single run, never an average without intervals.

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

**7. What Role Does the temperature Parameter Play in Contrastive Loss?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Mechanism

The contrastive loss (InfoNCE) divides the similarity matrix by temperature τ before softmax:

loss = CE(S/τ, labels)

τ scales the logits — **adjusting the sharpness of the similarity distribution**, which in turn controls "how much weight the hardest negatives get in the gradient".

#### 2. The Two Ends of τ

- **Small τ (e.g., 0.05)**: logit differences amplified → sharp softmax → **gradients concentrate on the hardest negatives** (the closest negatives get the largest push-away force) — an implicit "hard-negative mining"; strong discrimination, but sensitive to noise and hard negatives, less stable training;
- **Large τ (e.g., 1)**: flat distribution → gradients spread across all negatives — stable training but loose decision boundaries (insufficient separation of similar vs dissimilar).

#### 3. Why It Matters: the Gradient View

τ directly scales gradient magnitude (roughly ∝ 1/τ): small τ amplifies gradients — both why it "learns fast" and why it "can blow up" (large gradients + hard negatives = training oscillation). Contrastive training stability is highly sensitive to τ.

#### 4. Practice

- Empirical range: CLIP-style image-text contrastive τ typically in **0.01–0.1**;
- **Learnable temperature**: parameterizing log(τ) as learnable usually works better (the model adapts its discrimination sharpness);
- τ couples with batch size and the negative pool: larger negative pools often need τ adjustment;
- Tuning advice: τ is one of the most sensitive hyperparameters in contrastive learning — sweep in a small range with everything else fixed, watching early-training oscillation.

</details>

**8. Compared with Simple Averaging, What Is Technically Different About RegMean's Model-Merging Objective?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Scenario: Model Merging

Merging several **same-architecture** fine-tuned models (different tasks or customers' LoRA or full fine-tunes) into one — for unified multi-task deployment, avoiding one model per task.

#### 2. Simple Averaging's Problem

Direct arithmetic averaging of parameters implicitly assumes "the models' parameter shifts are aligned and equivalent". In reality, different fine-tunes push parameters in **different directions**, and the averaged model's outputs may deviate severely from every source model — all tasks degrade together.

#### 3. RegMean's Objective: Output-Space Alignment

RegMean's goal is not "parameters that look averaged" but "**the merged model's outputs staying close to each source model's outputs**":

- For each linear layer, solve a least-squares problem: find W_merged minimizing Σ_i ||W_merged·X_i − W_i·X_i||² (X_i = the i-th source model's input activations at that layer);
- A **closed-form solution** exists: W_merged = (Σ X_iᵀX_i)⁻¹ (Σ X_iᵀX_iW_i) — only per-layer input correlation matrices need to be stored;
- Each linear layer is solved independently — no extra training data or retraining.

#### 4. The Essential Difference

- **Parameter-space averaging** (simple averaging): compromise at the parameter-value level — assumes parameters are addable;
- **Output-space alignment** (RegMean): directly optimizes behavioral consistency — "the merged model responds to each task's inputs like the corresponding expert";
- RegMean turns merging from a "parameter heuristic" into "a regression problem per layer" — with an objective function and a closed-form solution.

#### 5. Applicability and Limits

- Fits same-base merges dominated by linear layers (LoRA merges, multi-task expert merges) with no extra data;
- Limits: handles linear layers only (nonlinear layers need alternatives like simple averaging); requires storing per-layer input correlation matrices (storage cost); assumes equal source importance (extendable with weights).

</details>

**9. What Is a GLU (Gated Linear Unit), What Is Its Core Computation Mechanism, and Which Variant Do Modern LLMs Use?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition and Computation

GLU (Gated Linear Unit) is a feed-forward transform with a **gate**: two parallel linear branches — one carries content, the other passes through a Sigmoid as a gate — multiplied element-wise:

GLU(X) = (XW₁ + b₁) ⊙ σ(XW₂ + b₂)

- Branch (XW₁+b₁): content (the information itself, range-uncompressed);
- Branch σ(XW₂+b₂): the gate (a 0–1 pass coefficient per dimension);
- ⊙ element-wise product: the gate dynamically decides "how much of each dimension passes".

#### 2. Difference from Ordinary Activations

Ordinary activations (ReLU/GELU) are **single-branch** element-wise nonlinearities — uniform treatment of all dimensions; GLU is a **dual-branch multiplicative** structure — the gating branch creates multiplicative interactions between information channels, more selective and more expressive than a single-branch activation at equal parameters.

#### 3. The Variant Lineage and the LLM Mainstream

- **GLU** (sigmoid gate) → **GEGLU** (GELU gate) → **SwiGLU** (SiLU/Swish gate);
- **Modern LLM FFNs mainstream to SwiGLU**: FFN(x) = W₂·(Swish(W₁x) ⊙ W₃x) — adopted by LLaMA, Qwen, etc.;
- SwiGLU's traits: Swish is smooth everywhere with no dead zone (unlike ReLU's zero interval), and the gate branch adds selectivity — equal performance at smaller model sizes.

#### 4. The Parameter Impact

A SwiGLU FFN has **three** weight matrices (W₁, W₂, W₃) — 50% more than the traditional two-matrix FFN (W₁, W₂ + a single activation) — but experiments show fewer total parameters for equal performance (a smaller SwiGLU model ≈ a larger ReLU model), so mainstream LLMs accept the overhead.

</details>

**10. In the A2A Protocol, What Do Task, Message, and Artifact Represent Respectively, and How Do They Differ?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Three Core Objects' Positions

The A2A (Agent2Agent) protocol abstracts agent collaboration into three objects:

- **Task**: a concrete unit of work — with a unique ID and a **lifecycle state** (submitted → working → completed/failed etc.), continuously updated across turns of interaction. It is the collaboration's "contract" and progress container;
- **Message**: the communication carrier of the interaction — dialogue/instruction objects exchanged between client and agent, with roles (user/agent), containing multiple Part types (text, file, data);
- **Artifact**: the **output** produced by the agent — generated documents, files, structured data, the task's deliverables.

#### 2. The Differences (One Line Each)

- Task is about **the task entity and its lifecycle** (where is this thing now);
- Message is about **the interaction process** (what was said, what instructions were given);
- Artifact is about **the execution product** (what was ultimately delivered).

#### 3. How They Work Together

Within one Task's lifecycle: the client sends instructions and supplementary info via Messages → the agent advances execution (state updates) → on completion the results are attached to the Task as **Artifacts** and returned. In short: **the Task is the container, Messages drive it, Artifacts are its output**. One Task can contain multiple Messages and produce multiple Artifacts.

#### 4. Coordination with the Agent Card (echoing the banked question)

The Agent Card handles "discovery" (what this agent can do, where, how to authenticate); Task/Message/Artifact handle "execution" (how to delegate, how progress is tracked, how results are delivered) — the discovery protocol and the execution protocol together form complete cross-agent collaboration.

#### 5. The Design Significance

Splitting "task lifecycle", "process communication", and "execution products" into three orthogonal objects makes cross-framework agent collaboration **programmable**: clients delegate (create Task), track (poll state), and retrieve (read Artifact) uniformly — without depending on any framework's private APIs.

</details>

