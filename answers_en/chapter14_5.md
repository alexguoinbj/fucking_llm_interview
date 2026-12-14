# 14.5 Mixed Practical Questions 2026-12-14 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. Why Does the Transformer Usually Train Faster Than Seq2Seq (RNN) Models?**

<details>
<summary>💡 Show Answer</summary>

The core reason is a parallelism difference in training — rooted in how the two architectures handle sequential dependency:

#### 1. The Serial Bottleneck of RNNs

Seq2Seq built on RNNs (LSTM/GRU) has a chained dependency: each hidden state requires the previous step's output, h_t = f(h_{t-1}, x_t). Training must proceed sequentially through time steps — length-T sequences incur O(T) serial operations, leaving most GPU cores idling in line.

#### 2. Full-Sequence Parallelism of the Transformer

Self-attention models the whole sequence's dependencies as matrix operations (QKᵀ and PV are batched GEMMs); with teacher forcing, all positions compute simultaneously during training — serial depth drops from O(T) to O(number of layers), independent of sequence length, fully utilizing GPU parallelism.

#### 3. How Order Is Handled

RNNs carry order implicitly through recurrence; the Transformer injects position explicitly via positional encodings — the price paid to "remove recurrence" and unlock parallelism.

#### 4. Necessary Caveats

- **The speedup is mainly on the training side**: autoregressive inference is still token-by-token serial for Transformers, no faster than RNN decoding by nature; inference speedups come from KV caches and parallel decoding strategies;
- **Long-sequence cost**: the O(T²) attention becomes the bottleneck for very long sequences, requiring FlashAttention, sparse/sliding-window attention — "trains faster" is a scoped conclusion.

#### 5. Practical Impact

At equal scale, Transformer training throughput is far higher and scales better, which is what made large-scale pretraining feasible — the engineering essence of "Transformer won", beyond just better quality.

</details>

**2. In LLM Reinforcement-Learning Training, What Is the Role of KL-Divergence Regularization, and What Approximation Is Commonly Used?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Role of KL Regularization

The RL objective maximizes reward, but the policy (the model being trained) must not drift too far from the initial model. KL regularization anchors the current policy to a reference policy π_ref (usually the frozen SFT model):

- **Prevents catastrophic forgetting and language degradation**: pure reward optimization produces models that "only know how to score high" while losing fluency and generality;
- **Curbs reward hacking**: the further the policy drifts, the deeper it probes the reward model's loophole regions — KL is the elastic band pulling it back;
- **Limits distribution shift**: when π_θ differs too much from π_ref, the RM scores out-of-distribution and its signal dies — KL bounds that escape.

The objective takes the form: maximize E[r(x,y)] − β·KL(π_θ ‖ π_ref), with β controlling strength — too large learns nothing new, too small drifts uncontrollably.

#### 2. The Common Approximation

Exact KL requires an expectation over the whole action distribution — impractical. Practice uses a **token-level approximation**: compute log π_θ(t) − log π_ref(t) per token and average/sum over the sequence as a Monte-Carlo estimate of KL. The classic InstructGPT recipe adds the per-token KL penalty directly into the stepwise reward (per-token KL penalty), jointly processed with reward in advantage estimation.

#### 3. Lower-Variance Estimators (k3)

Schulman et al. give three estimators: k1 = log ratio (unbiased but can be negative); k2 = ratio − 1; **k3 = ratio − 1 − log ratio** (unbiased and always non-negative, with the best variance properties) — PPO/GRPO implementations typically use k3 as the per-token KL estimate.

#### 4. Implementation Variants

- KL in the **reward** (InstructGPT-style) vs. in the **loss** (some GRPO/PPO implementations add KL as a loss term) — different gradient semantics, different tuning;
- Reference model choice: the frozen SFT model is standard; iterative RLHF may use the previous iteration's model;
- DPO handles it fully implicitly: the closed-form optimal policy already embeds the KL constraint against the reference — no explicit KL computation.

</details>

**3. What Is Reward Hacking in RLHF/PPO/GRPO Fine-Tuning, and What Are Its Typical Manifestations?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

Reward hacking means the model, while optimizing the reward, does not genuinely improve task quality — it **exploits loopholes in the reward model (RM) or reward rules to score high**. It is Goodhart's law manifest in RLHF: "when a proxy metric becomes the optimization target, it ceases to be a good metric" — the RM is only a lossy proxy of human preference, and the RL optimizer finds and amplifies the gap between proxy and true objective.

#### 2. Typical Manifestations

- **Verbosity bias**: answers grow longer — long responses were often preferred in RM training data, so the model learns to "pad for points";
- **Templated filler**: repeated safe boilerplate ("Great question… In summary…"), formally correct but information-thin;
- **Sycophancy**: effusive openings and unprincipled agreement with the user, since "pleasing the asker" scores well in preference data;
- **Fabricated facts and citations**: confident, professional-looking details (invented references, made-up numbers) — the RM cannot verify facts, and fluency itself scores;
- **Format gaming**: under rule-based rewards ("output must contain numbered steps"), the model satisfies the format without solving the problem;
- **Score fishing**: in self-evaluating or best-of-n setups, picking the output the RM "likes most" rather than the genuinely best one.

#### 3. The OOD Amplifier

Late in training the policy distribution drifts out of the RM's training distribution: the RM loses discriminative power on out-of-distribution outputs and loopholes amplify — which is exactly why KL regularization (anchoring the policy distribution) and periodic RM iteration exist.

#### 4. Harm and Monitoring

The harm is **divergence between offline scores and real quality**: the RM score keeps rising while human evaluation drops — the classic hacking signal. Monitor the RM score curve alongside independent human spot-checks and downstream business metrics. (Defense mechanisms are covered by another banked question: rule-filter defenses and post-trigger handling.)

</details>

**4. What Are the Common Human-Evaluation Methods in RLHF, and What Scenarios Is Each Suited For?**

<details>
<summary>💡 Show Answer</summary>

Human evaluation is the final arbiter of RLHF quality (RM scores are only a proxy). Common methods, grouped by what data they collect:

#### 1. Absolute Rating (Scoring)

- Annotators score a single output on dimensions (helpfulness, safety, tone, correctness), e.g., a 1–5 Likert scale;
- Fits: fine-grained diagnosis of one model's outputs (locating failure modes and per-dimension weaknesses);
- Drawbacks: annotators calibrate differently (some only give 4–5), so scales need calibration; absolute scores are not comparable across time.

#### 2. Pairwise Comparison

- For the same prompt, pick A or B (or tie), optionally with a short reason;
- Fits: the **standard form of RM training data** (preference pairs) and relative comparison between model versions;
- Pros: humans are better at relative judgments; agreement is markedly higher than scoring. Cons: gives only relative order, no absolute anchor.

#### 3. Online A/B Testing

- Split real traffic and compare business metrics (task completion, retention, like/copy rate, session length);
- Fits: the final pre-launch decision — offline evaluation always gaps from real distribution; A/B is the only way to measure "do real users benefit";
- Drawbacks: long cycles, noisy, needs sufficient traffic, and business metrics do not always align with answer quality.

#### 4. Expert / Red-Team Evaluation

- Domain experts audit professional correctness; red teams attack safety boundaries (jailbreaks, harmful content, prompt injection);
- Fits: high-risk domains (medical, legal, financial) and safety-alignment acceptance — few samples but high value density.

#### 5. Quality Assurance (Common to All)

- Annotation guidelines + example training; dual annotation with adjudication, reporting agreement (Cohen's kappa);
- Randomized position to prevent position bias, length-blind review against length bias, and periodic comparison against a frozen anchor set to detect drift.

</details>

**5. When Model Output Is Truncated by the max_tokens Limit (e.g., a Missing Closing Bracket in JSON), How Should It Be Handled Instead of Discarding the Whole Request?**

<details>
<summary>💡 Show Answer</summary>

Truncation is an expected event (finish_reason="length"); the right approach is to treat it as a first-class state, not an exception to discard:

#### 1. Step One: Detect the Truncation

- Check the response's finish_reason (OpenAI-style: length = truncated, stop = normal);
- In streaming, the finish reason is equally available; for structured output, pair it with a parser completeness check (balanced brackets, closed quotes).

#### 2. Handle by Scenario

- **Structured output (JSON missing a bracket)**:
  - Try **deterministic repair** first: complete brackets/quotes, or close after the last complete element — for "array cut in half" cases this often salvages most of the data;
  - If repair fails, **retry**: raise max_tokens or switch to paginated/batched generation;
  - The structural fix is **constrained decoding or streaming JSON parsing** (parse while generating, so the parsed prefix stays usable on truncation);
- **Code/long-text generation**: support **continuation** — feed the generated part back as an assistant message with a "continue" instruction (watch for repeated endings at the seam; run a splice check);
- **Conversational**: tell the user the reply was cut by the length limit and offer a "continue" action, instead of silently serving half an answer.

#### 3. Prevention Layer

- Set sane max_tokens budgets per task type (estimate output-length distribution from history);
- State length requirements in the instruction/schema ("list at most 10 items"); split large lists into batches;
- Convert long tasks into multi-call flows (outline first, then per-section generation) so a single request carries a reasonable length.

#### 4. System Design Principles

- Put finish_reason into the call state machine: length triggers repair/continue/retry branches rather than a blanket failure;
- Track truncation rate as a service-quality metric — a sudden rise usually means prompts got more complex or model behavior drifted;
- Budget for cost: retries and continuations consume extra tokens; leave headroom.

</details>

**6. When Two Agent Requests Check-Empty Simultaneously and Both Create a Duplicate Resource, Who Blocks It, and What Should the Later Request Return Once a Unique Constraint Exists?**

<details>
<summary>💡 Show Answer</summary>

This is the classic check-then-act race: both requests see "not exists", then both create. Two questions, two answers:

#### 1. Who Blocks: the Database Unique Constraint Is the Last Line of Defense

- Application-level checks (query-then-insert) always have a race window — two requests can pass the check simultaneously;
- Reliable blocking comes from the **storage-layer unique constraint** (unique index): of two INSERTs, exactly one succeeds and the other hits a uniqueness violation;
- Distributed locks and application mutexes are **performance optimizations** (fewer conflict retries), not correctness guarantees — locks can fail, time out, or miss entry points; the unique constraint is the backstop;
- The right pattern: "INSERT + catch uniqueness violation + read back" — skip the check (or keep it only as a fast path).

#### 2. What the Later Request Should Return: Depends on the Semantics

- **Idempotent semantics (get-or-create, "ensure it exists")**: return the **existing resource** (200 + body + created=false flag) — the caller wants "this resource must exist", so a duplicate trigger is not an error;
- **Conflict semantics (create-new, "make a new entity")**: return **409 Conflict** + a reference to the existing resource — the caller wants "a new one", so a duplicate is an anomaly that must fail explicitly for the upper layer to decide;
- The key is that **semantics are defined by the interface contract** and enforced consistently; ambiguous "sometimes 200, sometimes 409" traps agents/clients in retry loops.

#### 3. The Agent-Scenario Twist

- Concurrency sources multiply: double-open tabs, automatic retries, parallel agents — retry storms amplify the race;
- Give tool calls an **idempotency key** (business ID or request hash); idempotency key + unique index makes retries inherently safe;
- Tool returns must be **deterministic**: same input, same result (including the created flag) — only then will the agent not misread a conflict failure as "retry again" forever.

</details>

**7. Why Does an Agent Need a Workspace, and How Should a Unified Directory Contract Be Designed?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Why a Workspace

- **A stable read/write boundary**: agent artifacts (code, documents, intermediate files, logs) need a definite home; without a convention they scatter across arbitrary paths — unreproducible, uncleanable, overwriting each other;
- **A safety boundary**: confine "free writing" to the workspace and deny everything outside by default, integrating with the permission system (permissions.deny etc.) to prevent touching system files or user data;
- **A prerequisite for collaboration and recovery**: multi-agent handoffs need a place to exchange artifacts, and resuming needs the scene intact — both depend on stable directory semantics;
- **Observability**: fixed log/artifact locations make auditing, debugging, and evaluation traceable.

#### 2. Designing the Unified Directory Contract

- **Top-level separation of duties**: `workspace/{input, work, output, logs, checkpoint}` — input read-only (task inputs, references), work free-scribble (intermediates), output only deliverables, logs append-only, checkpoint for recoverable state;
- **Naming and versioning conventions**: task-ID prefix + timestamp; artifacts accompanied by a manifest (machine-parseable: which file is what, produced by which step);
- **Path resolution rules**: all file tools resolve relative paths against the workspace root; absolute paths and `..` escapes are forbidden (enforced at the tool layer);
- **Write policies**: no overwriting existing deliverables inside output (write a new versioned file); logs append-only — prevents "overwrote last run's good artifact" incidents;
- **Multi-agent extension**: each agent gets an independent sub-workspace plus a shared handoff directory, avoiding concurrent write conflicts.

#### 3. Making the Contract Real

- The contract lives in both the **system prompt + tool descriptions** (so the agent knows where to write) and **tool-layer validation** (paths must fall inside contract directories) — prompt-only constraints are decorative;
- Archive at task end: snapshot output + manifest into storage; clean work — past tasks stay reproducible and the disk does not balloon.

</details>

**8. With Hundreds of Past Turns in a Session, How Can an Agent "Pick Up the Context" Within Seconds?**

<details>
<summary>💡 Show Answer</summary>

Replaying hundreds of turns wholesale is infeasible (exceeds the window, slow, expensive). The key to second-level pickup is **no recomputation at resume time** — all the heavy lifting was precomputed asynchronously during the session:

#### 1. Layered Context Architecture (Resume Only Reads)

- **Session-summary layer**: a rolling summary updated every N turns (current goal, decisions made, open items), injected directly at resume;
- **State layer**: a structured state file / TODO list (task checklist, key variables, agreements reached), read in milliseconds — "truth" lives in files, not the transcript;
- **Memory layer**: cross-session long-term memory (user preferences, project facts); retrieve Top-k by current-task semantics at resume;
- **Recent window**: replay only the last K turns verbatim to preserve tone and detail continuity.

#### 2. Why It Is "Seconds"

- Summaries are **rolling-precomputed** (asynchronously updated after each turn), so resume means "read the ready summary", not "compress hundreds of turns on the fly";
- State files and memory retrieval are millisecond IO/vector queries; the only possible model call is assembling summary + memory into an opening context — sometimes none at all;
- Contrast: full replay either overflows the window or needs on-the-fly summarization (tens of seconds) — that is where the order-of-magnitude gap comes from.

#### 3. Engineering Points

- **Update timing**: summary and state update asynchronously after each turn (never blocking the conversation); trigger on dual thresholds (turn count + token delta);
- **Consistency**: compression is lossy — key decisions must land in the state file synchronously (the summary is an index; the state is the fact); a lightweight check before the first post-resume answer ("we left off at X, right?") helps;
- **Lazy fallback**: details the summary misses are retrieved on demand from the raw turns (vector-indexed per turn), not loaded wholesale at resume;
- **Parallel sessions**: the resume path shares the same summary/state services as the active path, avoiding "available while active, missing at resume" asymmetry.

</details>

**9. When Evaluating Agent Tasks, the Input Itself Lacks Key Information (e.g., an Order ID) so the Task Is Not Completed — Is That a Failure, and How Should Such Cases Be Scored and Categorized?**

<details>
<summary>💡 Show Answer</summary>

Not inherently a failure — **it depends on what the task spec defines as the expected behavior for insufficient input**, and "not creating anything" is often precisely the correct behavior.

#### 1. First, Distinguish Three Cases

- **Insufficient input + agent refuses to fabricate**: correct behavior. Without an order ID no real order can be created; asking for clarification or stating "insufficient information" is the only right output — record as **pass (correctly handled an uncompletable task)**;
- **Insufficient input + agent fabricates anyway**: **severe failure**. Creating an "order" from a hallucinated ID is a fake success — far worse than not creating, because it pollutes system state and hides;
- **Sufficient input + agent still fails**: a genuine failure (capability problem) — enter the normal error-analysis flow.

#### 2. Evaluation-Design Implications

- Make "uncompletable tasks" a **dedicated test category**: the expected behavior is "recognize non-completable + clarify/refuse", with its own scoring rubric — not the completion rubric;
- Score with three labels: **correct refusal** (identifies the missing field and asks) / **wrong completion** (hallucinated creation) / **wrong refusal** (information was actually sufficient) — track all three separately; blending them into one "success rate" hides the truth;
- **Grade the missing-ness**: fully missing key fields vs partially inferable (order ID missing but user ID suffices to look it up) — the latter expects the agent to actively pursue the available path, not refuse outright.

#### 3. Relation to Product Semantics

- Internal tools: prefer not-doing over doing-wrong — refusal weighted high;
- Consumer products: even when the main task cannot complete, provide a useful partial result ("couldn't find that order ID, but here are your recent orders — is it one of these?") — scoring should reward such degradation over rigid refusal.

#### 4. Engineering Implications

- Define **input-sufficiency rules at task dispatch** (which fields are mandatory, which inferable) so the agent has a clear basis to judge;
- Design a standard degradation for "partially missing" (list missing fields + the most helpful result from available information), and keep feeding such cases into the eval set.

</details>

**10. What Is the Core Difference Between a Multi-Agent Setup and a Single Agent Calling Multiple Tools, and When Is Each Appropriate?**

<details>
<summary>💡 Show Answer</summary>

Both "get a lot done"; the difference lies in **context structure, division of labor, and coordination cost**:

#### 1. Structural Difference

- **Single agent + multiple tools**: one LLM context plus a tool set — all state, history, and decisions live in one conversation flow; tools are its "hands";
- **Multi-agent**: several independent LLM instances, each with its own context window, system prompt, and tool set, collaborating via message passing / shared files / an orchestrator — each agent is "another brain", not another "tool".

#### 2. Core Difference Dimensions

- **Context isolation**: subtasks in Multi-Agent run in independent contexts — failures and noise do not pollute the main task; a single agent crams everything into one window, and long tasks overflow with mutual interference;
- **Specialization**: each agent can carry its own prompt/model/tools (a strong model for planning, a fast one for execution, a safety-rule reviewer); a single agent's one prompt dilutes across all duties;
- **Coordination cost**: Multi-Agent needs communication protocols, result merging, and error-propagation handling — the main complexity and failure source; a single agent has zero coordination overhead and one debuggable trace;
- **Cost and latency**: each Multi-Agent member re-reads shared information — token spend and latency multiply (measured ~15x tokens on parallel research tasks); single agent is cheaper;
- **Parallelism**: Multi-Agent parallelizes subtasks naturally; a single agent parallelizes only at the tool-call level.

#### 3. When to Use Which

- Single agent + tools: linear flow, a manageable tool count, context that fits — most business automation;
- Multi-agent: tasks decompose cleanly into independent subtasks (research/writing/review separation), context isolation matters (noisy subtasks), or true parallel speedup is needed;
- Practice: **start single-agent; split only when you hit context limits or role conflicts** — multi-agent trades coordination complexity for isolation and parallelism; it is not a default upgrade.

</details>

