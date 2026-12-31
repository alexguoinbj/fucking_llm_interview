# 14.21 Mixed Practical Questions 2026-12-31 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. When Evaluating Agent Tasks, How Should Acceptance Criteria Handle Tool-Call Order? If All Four Tools Were Eventually Called but in the Wrong Order, Should It Score Full Marks?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Scenario and the Dispute

The agent refunded first and only later ran attachment verification — the order is inverted, but all four tools were eventually called. Is full marks fair? The root of the dispute: **the acceptance criteria only checked "all tools were called" and never modeled "order constraints"**.

#### 2. The Judgment Standard: Does Order Affect Business Correctness?

- **Order-sensitive (must deduct marks or fail)**: refund-before-verification means — if verification had failed on the attachments, the refund already happened and can't be recalled. **Verification is a precondition of the refund**; the inverted order carries financial-loss risk even though "everything is there". Such order constraints come from business rules and must be explicitly modeled in acceptance criteria;
- **Genuinely commutative (order-insensitive acceptance is fine)**: two independent read-only queries A and B — order affects nothing; accept on final state.

The criterion is not "are the results complete" but **the dependency relations between steps in the business rules**.

#### 3. Designing Acceptance Criteria Correctly

- **Explicit dependencies**: acceptance criteria declared at task dispatch include precedence constraints between steps ("verification must precede refund"), forming a dependency graph;
- **Graph-based verification**: the evaluator checks not just "which tools were called" but that call order satisfies dependency edges (verification timestamp < refund timestamp);
- **Adversarial samples in the eval set**: deliberately construct trajectories that are "order-wrong but result-complete" — these best distinguish how rigorous an acceptance system is;
- **Partial scoring**: state all-correct but order violated → deduct partial marks per business risk, rather than binary full/zero.

#### 4. Echoes of Banked Questions

Result-oriented acceptance (never trusting self-reports) — see the banked acceptance question; structured dependency handling — see the banked parallel-tool-invocation question (DAG dependencies). This question adds: **acceptance criteria themselves must model process constraints** — order, permissions, and idempotency are all part of them.

</details>

**2. How Does a System Prompt Take Effect, and How Does Its Status Differ from User Messages in the Message Queue?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Mechanism: Where the System Prompt Lives and How It Works

The system prompt is the special system-role message in the queue — physically it is simply "instruction text at the very front of the sequence", tokenized into context like any other message. Its "privileged effect" comes from three sources:

- **Positional privilege**: at the front of the sequence, fully visible to attention; with KV cache, its content stays resident at the head of every generation's context;
- **Training conditioning**: alignment training (SFT/RLHF) repeatedly reinforces "obey the instructions in system" — compliance with system messages is a learned behavior;
- **Structural markers**: most models' chat templates (ChatML-style) carry a dedicated system segment, so the model explicitly distinguishes it from user input during training.

#### 2. Status Difference vs User Messages

- **System**: defines behavior rules — persona, constraints, output format, tool-use norms; its role is "shaping the whole session's behavior";
- **User**: this turn's concrete task input;
- On conflict: most models prioritize system — but **this is not an absolute guarantee**: in long conversations the system's influence dilutes (echoing the banked lost-in-the-middle and context-control questions), and very long sessions can even "forget" system constraints.

#### 3. Risk: the System Prompt Is Not an Absolute Shield

- **Prompt injection rides in user messages**: malicious instructions disguised as user input can override system constraints (the indirect-injection path);
- **Safety-critical constraints cannot live only in system**: outer hard validation (deny rules at the code layer, sandboxes) remains necessary — system is a "soft constraint"; code is a "hard boundary" (echoing the banked sandbox-and-approval question).

#### 4. Engineering Practice

- Keep system content lean and stable (prompt-cache prefix hits — see the banked cost-control question);
- Re-state critical constraints in system + back them with outer code validation;
- For very long sessions: re-inject key system points into the compacted context to prevent dilution.

</details>

**3. How Do You Handle Class Imbalance in Training Data? What Data Augmentation Have You Done and How?**

<details>
<summary>💡 Show Answer</summary>

#### 1. First Decide: Is the Imbalance Actually Harmful?

- Classification majority-domination: when overall accuracy is dominated by majority classes, minority recognition may be entirely broken (echoing the banked stratified-evaluation question — stratify the metrics before deciding);
- If the task doesn't need minority accuracy (recommenders mainly serving the head) → imbalance is acceptable;
- If minority accuracy matters (risk control, medical, long-tail intents) → it must be addressed.

#### 2. Three Layers of Treatment

- **Data layer (resampling)**:
  - Minority oversampling: duplication, or **augmentation-generated samples** (see section 3);
  - Majority undersampling: use cautiously (loses information), compensate with augmentation;
- **Loss layer (weighting)**:
  - Class-weighted cross-entropy (weights ∝ 1/class frequency);
  - Focal Loss: down-weights easy samples, focuses on hard ones;
- **Augmentation layer (creating new samples)**: see section 3.

#### 3. Concrete Augmentation Methods and Their Risks

- **LLM paraphrase augmentation**: LLM rewrites minority samples with synonym/structure variations (label-preserving semantic transforms) — most efficient, but **rewrites can drift semantics and create label noise**; spot-check to validate;
- **Back-translation**: translate to another language and back — diverse phrasing but possibly stiff expression;
- **Targeted synthesis**: generate minority samples following their real distribution features (echoing the banked SFT-synthesis question — synthetic quality needs human spot-check acceptance);
- **Risk control**: control the augmented-to-real mix ratio; re-evaluate after augmentation (minority gains at the cost of majority degradation means over-resampling hurt overall generalization).

#### 4. Evaluation Companion

- Report per-class metrics (macro-F1, per-class precision/recall), not overall accuracy;
- Acceptance: minority improvement without overall degradation;
- Long-term: online per-intent/category error-rate monitoring — worsening imbalance is a data-pipeline warning signal.

</details>

**4. When a Model's Single Response Contains Both Text and Tool Calls, How Does the Framework Decide Whether to Continue Reasoning, Execute the Tools, or End?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Scenario: Mixed-Output Turns

Modern models can output **text and tool calls in a single response** — first a note to the user ("Let me check the order status"), then a tool invocation. The framework must decide: how to handle the text, when to execute the tools, and whether the loop continues.

#### 2. The Framework's Decision Tree

- **Response contains tool_calls**:
  - Text portion → pushed to the user (it's the explanation, streamed via SSE);
  - Tool calls → routed to the tool-execution layer (validation, execution);
  - Tool results → fed back as tool-role messages **into the message queue**, and the loop continues (the model reasons over the results — "keep thinking + act");
- **No tool_calls, text only**: the text IS the final answer; the loop ends (finish_reason = stop);
- **finish_reason arbitration**: stop (natural end) / tool_calls (execute tools) / length (truncated — route to the banked truncation-handling flow).

#### 3. The Design Principle: Text Is for the User; Tool Calls Are for the Framework

- Text and tool calls **coexist without conflict**: text streams to the user normally (progress narration), tool calls are parsed and executed by the framework — different roles;
- **Pre-execution validation is non-negotiable**: tool arguments must be complete and schema-valid before execution (streaming — see the banked streaming-arguments question: display can stream, execution must be complete);
- **Loop-continuation condition**: as long as the turn produced tool_calls and the task isn't done, feed tool results back and continue; loop caps and ineffective-loop detection still apply (see the banked loop-detection question).

#### 4. Edge Cases

- **Parallel tool calls**: multiple tool_calls in one turn (no dependencies) — execute in parallel, feed back together (see the banked DAG-dependency handling in parallel tool invocation);
- **Tool execution failure**: the error is fed back as a tool message (the model adjusts based on the error rather than silently aborting — echoing the banked error-backfeeding question);
- **Text claims a tool was called but no tool_call exists**: inconsistent response — handle per acceptance rules (regenerate or flag the anomaly).

</details>

**5. How Do You Handle Model Repetition (Looping Phrases/Sentences)? Is Adding a Repetition-Penalty Parameter Enough?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Phenomenon and Root Causes

Repetition: generation falls into loops — repeating phrases, sentences, or "commentary filler". Three root causes:

- **Decoding local optimum**: under greedy/low-temperature sampling, repeated tokens get self-reinforced by attention to "what was just said", falling into loops (echoing the banked greedy-decoding question's repetition weakness);
- **Repetition patterns in training data**: templated corpus text was learned;
- **Context induction**: the prompt or history already contains repetitive structures that the model continues.

#### 2. Three Layers of Handling

- **Decoding-parameter layer**:
  - repetition_penalty: down-weights logits of tokens that already appeared (cumulative by occurrence);
  - frequency_penalty / presence_penalty: penalize by frequency/occurrence (API-level parameters);
  - top-k/top-p sampling: breaks the deterministic argmax loop;
  - **Side effects**: over-penalizing harms necessary repetition (code keywords, terms, list structures) — balance and tune per task;
- **Structural layer**:
  - n-gram blocking: forbid repeated n-grams (no_repeat_ngram_size for summarization);
  - Context cleanup: remove context content that induces repetition;
- **Root-cause layer**: switch model/sampling strategy (raise temperature, switch to top-p); prompt optimization (avoid repetition-inducing phrasing).

#### 3. Detection and Intervention

- Detect n-gram repetition rates during generation — auto-intervene above threshold (raise temperature and resample / truncate and retry);
- Monitor segments in long-text generation — repetition is often local; cut early to stop the loss.

#### 4. Is the Parameter Enough?

Parameter penalties are **symptomatic treatment** (effective but not curative) — without fixing root causes (context quality, model tendencies, decoding strategy), tuning only mitigates. Practice combines "parameters + root-cause investigation"; parameter tuning must be validated per task (code generation tolerates repetition differently from prose).

</details>

**6. In a Production Multi-Turn Conversational Agent, When Should External Tools Be Called vs Generating a Text Reply Directly, and How Is This Timing Decision Implemented?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Judgment Principle: External Data or Execution Capability Needed?

- **Call tools**: external real-time data needed (inventory, orders, accounts), execution capability needed (computation, code execution, file operations), private knowledge needed (enterprise data not in parametric knowledge);
- **Generate directly**: general knowledge QA, language organization (rewriting, translation, summarization), context already contains the answer (queried earlier in this conversation).

#### 2. Engineering Implementation: Three Layers of Timing Judgment

- **Prompt boundary rules (layer one)**: the system prompt explicitly states "which scenarios must call tools and which answer directly" (e.g., "order-status questions must call the query tool") — clear rules reduce mis-calls and missed calls;
- **Function Calling / ReAct capability (layer two)**: the model's native tool-calling — the model autonomously decides whether to issue tool_calls; the ReAct loop lets act-observe drive multiple steps;
- **Outer routing/validation (layer three)**:
  - Intent routing upfront: a classifier first judges task type, deciding available tools and mandatory rules;
  - Forced rules: certain intents force tool_choice (order questions → required);
  - Validation backstop: responses claiming completion without tool calls handled per the banked acceptance rules.

#### 3. Common Problems and Countermeasures

- **Mis-calls** (calling when unnecessary): tool descriptions too broad — narrow descriptions, add "when NOT to use" notes;
- **Missed calls** (needed but not called): unclear descriptions or unenforced prompts — see the banked tool-triage question's investigation order;
- **Over-reliance on tools**: simple queries also hit the DB — cost and latency grow; the prompt should say "use context info directly when present".

#### 4. Echoes of Banked Questions

Post-miss investigation — see the banked tool-triage question; vetting tool results (never trusting tool order) — see the banked tool-results question; boundary rules and the banked hooks (deterministic enforcement) complement each other — **rules as backstop + model judgment** is the production-grade multi-layer design.

</details>

**7. What Are the Purposes of Cross-Domain Generalization Testing and Capability-Regression Checks in SFT Evaluation, and How Are They Implemented?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Purposes of the Two Tests

SFT improves the target domain while carrying two side-effect risks — **domain overfitting** and **general-capability regression**. The two tests verify each:

- **Cross-domain generalization testing**: verifies the model learned transferable capability rather than "domain surface patterns" — evaluate on domains not in the SFT data (finance-SFT'd model tested on medical/legal);
- **Capability-regression detection**: verifies general ability wasn't sacrificed — compare the same model on general benchmarks before and after SFT.

#### 2. Implementation

- **Cross-domain generalization**:
  - Test set: tasks unrelated to the SFT domain (finance-SFT'd → medical text, code tasks);
  - Metrics: degradation magnitude on unfamiliar domains, style contamination (target-domain formats/terminology leaking into unrelated tasks);
- **Capability-regression detection**:
  - Run the **same** general benchmarks before and after SFT (commonsense reasoning, multi-turn dialogue, math, code) with strictly aligned decoding settings;
  - Regression judgment: general capability dropping beyond a threshold (e.g., >5%) fails the model.

#### 3. Remediation When Failing (echoing the banked SFT-pipeline question's evaluation stage)

- **Data-ratio adjustment**: mix in general data (domain:general from 1:1 to 1:3 as needed) — the first lever;
- **Training side**: lower LR/epochs, switch to LoRA (reducing parameter drift);
- **Re-acceptance**: after adjustment, rerun both tests; only passing models proceed.

#### 4. Why Both Tests Are Indispensable

Target-domain metrics alone hide both problems: a domain-score surge may come from surface-pattern fitting (collapsing on other domains); general regression is discovered by users in production ("your model got dumber") — **the two tests are the dual acceptance of SFT quality**, and neither is optional.

</details>

**8. What Is the Core Idea of Residual Quantization (RQ)?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Core Idea: Multi-Level Quantization Approaching the Original

Residual Quantization (RQ) uses **multi-level quantizers to approximate the original vector layer by layer**:

1. The first-level quantizer nearest-neighbor-approximates the original vector (first codeword);
2. Compute the **residual** between the original and that approximation (the unexpressed part);
3. The second level quantizes the **residual** (expressing the error);
4. Iterate over L levels — the final representation is the sum of all levels' codewords, shrinking reconstruction error layer by layer.

#### 2. Difference from PQ (Product Quantization)

- **PQ**: **splits** the vector into m segments, each independently quantized — segments express "different dimensions" in parallel;
- **RQ**: quantizes the vector **in residual levels** — levels express "different precision layers of the same vector" (coarse to fine);
- The two can combine (the PQ in the banked IVF_PQ question is a different quantization organization than RQ); RQ's hierarchy naturally forms a tree/hierarchical index (coarse-to-fine multi-resolution retrieval).

#### 3. Application Scenarios

- **RQ-VAE**: discretizing continuous vectors into multi-level tokens (audio/image neural discretization — residuals encode details level by level);
- **High-compression retrieval**: level count trades compression against precision (fewer levels → higher compression, larger error; more levels → higher fidelity, larger storage);
- **Hierarchical retrieval structures**: RQ's hierarchy naturally supports "coarse-first, fine-later" multi-resolution search.

#### 4. Trade-offs

- The balance between level count L and codebook size (256 codewords per level × L levels of expressiveness);
- Error decays per level but never reaches zero — reconstruction error is jointly decided by codebook quality and level count;
- Training: codebooks are trained level-wise or jointly; inter-level error propagation needs control.

</details>

**9. Why Does a Complex Database Schema Significantly Increase NL2SQL Difficulty?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Four Sources of Difficulty

- **Complex inter-table relations**: many tables with intricate associations (many-to-many, multi-level foreign keys) — correct SQL must pick the right JOIN paths, and the more complex the relation graph, the easier to err;
- **Deep schema-understanding requirements**: not just table/column names but column semantics (the same column name means different things in different tables), data attributes, business constraints — shallow understanding generates wrong joins or filters;
- **Cross-domain schema differences**: design conventions differ entirely across domains (e-commerce order models vs medical record models); general models don't directly adapt to every schema;
- **Scale compounding**: complex schema + large data raises retrieval, selection, and reasoning costs together, with higher error rates on long-tail schemas.

#### 2. Concrete Failure Manifestations

- **Wrong tables**: similarly named tables/columns confused (orders vs refunds);
- **JOIN errors**: wrong join keys or paths, anomalous row counts;
- **Column disambiguation failures**: multiple tables have a "status" column with different meanings;
- **Missing conditions**: business filter rules (soft-delete flags, effective-date ranges) ignored.

#### 3. Mitigations

- **Schema linking**: align question entities with schema elements (identify which tables/columns the question involves), providing only the relevant sub-schema — shrinking the search space (echoing the banked NL2SQL-techniques question's GNN/schema-linking points);
- **Schema documentation enrichment**: column comments, business-term mapping tables, example queries — adding semantic info;
- **Execution validation**: EXPLAIN/trial-run generated SQL, checking table counts and row magnitudes for sanity;
- **Staged generation**: pick tables first, then columns, then generate SQL — narrowing the problem in stages.

#### 4. Fitting the Banked Content

Complex schemas are essentially "search space too large + insufficient semantic information" — the mitigation thinking matches the banked NL2SQL-techniques question: **use structured information (schema linking, GNNs, sub-graph selection) to shrink and clarify the search space**.

</details>

**10. Which Transformer Component Do MoE Expert Modules Replace, and What Is the Core Difference in Computation Paradigm?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Replaced Component: the Dense FFN Layer

MoE (Mixture of Experts) replaces the Transformer's **feed-forward network layer with multiple expert FFNs** — attention stays unchanged. Each token is routed by a router to its top-k experts (others stay inactive).

#### 2. The Core Paradigm Difference: Dense vs Sparse

- **Dense FFN**: every token goes through the same feed-forward computation — all parameters activate for all inputs (dense);
- **MoE expert layer**: multiple expert FFNs in parallel; each token **activates only k of them** — large total parameters but small per-token compute (sparse).

#### 3. Trade-offs of the Paradigm Shift

- **Capacity-compute decoupling**: MoE's total parameters can far exceed a dense model of equal compute (more parameters = more knowledge capacity), while each token pays for only k experts — "large capacity, low compute";
- **Training challenge**: load imbalance (routers favor a few experts) — requires load-balancing mechanisms (see the banked aux-loss-free balancing question);
- **Inference challenge**: all expert parameters must reside in memory (capacity cost remains), though compute activates only a subset — memory-constrained deployments must weigh expert count;
- **Communication**: experts distributed across devices need routing communication (all-to-all), stressing interconnect bandwidth.

#### 4. Fitting Banked Content

- Load balancing (aux-loss-free bias adjustment) — see the banked MoE balancing question; this question is the architectural background of that balancing mechanism;
- MoE's sparse-compute paradigm joins speculative sampling and sparse attention in the "compute-on-demand" family: **leveraging larger parameter capacity with smaller actual computation**.

</details>

