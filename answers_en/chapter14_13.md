# 14.13 Mixed Practical Questions 2026-12-22 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. Memory Lifespans Vary Wildly — a User Preference Holds for Two Years While a Deadline Expires Next Week. How Should Such Memories Be Classified and Managed?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Core Point: Memory Is Not Homogeneous — Classify by Lifespan

"The user prefers Java" and "deliver by Friday" are information with completely different lifecycles; one storage/cleanup policy for both will fail. Classify by expected lifetime:

#### 2. The Classification Framework (by Expected Duration)

- **Durable preferences/identity** (years, unchanged for two years): tech-stack preferences, communication style, organizational role → stored in a **structured profile**, almost never cleaned; conflicts resolved by explicit user confirmation, never silent overwrite;
- **Long-term facts** (months): project background, team structure, business relations → fact cards with **version management** (history kept, update time annotated), periodic validity re-checks;
- **Short-term state** (days/weeks): deadlines, in-flight tasks, temporary arrangements → **TTL memory**: written with an expiry time, auto-down-weighted and archived when due;
- **Session-transient** (session level): current-turn context, intermediate conclusions → never enters long-term memory, lives only in the current window.

#### 3. Tag the Lifetime at Write Time

At write time, an LLM pass judges and annotates the **temporal property**: "how long is this information expected to hold? Does it mean anything after expiry?" — deadline memories carry expires_at; preference memories carry a "durable" flag. The tags determine storage location, retrieval weighting, and cleanup policy.

#### 4. Class-Specific Retrieval and Cleanup

- **Retrieval weighting**: a deadline approaching expiry should be **up-weighted** (urgency), while durable preferences stay at stable weight;
- **Expiry handling**: expired task memories are **archived, not deleted** — "what was once promised" has retrospective value (audits, follow-through checks);
- **Conflict is a cross-dimensional judgment**: when a short-term fact conflicts with a long-term preference it's not a simple overwrite — the preference is a standing goal ("prefer Python"), the deadline a current constraint ("deliver by Friday"); they are orthogonal and both apply.

#### 5. Evaluation

Evaluate per lifetime class: preference persistence rate (does it actually apply cross-session), deadline reminder punctuality (proactively surfaced before expiry), expired-memory cleanup rate (does expired content still pollute answers?).

</details>

**2. Enterprise Decision Scenarios Need Both Business Data and Business Rules — How Do You Combine the Flexibility of LLMs with the Rigidity of Business Rules?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Core Architectural Idea: Divide Labor, Don't Substitute

- **LLMs own the flexible part**: understanding vague requirements, organizing language, exploring options, drafting decisions;
- **Rule engines own the rigid part**: compliance red lines, amount limits, approval flows, calculation rules — deterministic execution, auditable, zero "creativity".

Principle: **the variable goes to the model; the invariant goes to code**.

#### 2. Four Integration Patterns (by Pipeline Position)

- **Input-side soft guidance**: compile the high-frequency core business rules into the prompt + few-shot examples — reduces downstream violations, but this is a "soft constraint" (the model may omit rules) and cannot be relied on alone;
- **Decoding-side hard constraints**: structured output (JSON Schema/constrained decoding) with enum domains aligned to business dictionaries — guarantees "form is legal";
- **Output-side gate (the critical layer)**: the LLM produces a decision draft → the **rule engine validates it rule by rule** (compliance checks, amount limits, permission scope) → failures bounce back for regeneration, correction, or human escalation;
- **Execution-layer rigidity**: critical actions (payments, approvals, shipments) are executed by the rule engine/business system; the LLM only produces **parameters** — the model never touches irreversible operations directly.

#### 3. A Concrete Workflow (Credit Approval)

Document understanding (LLM extracts key info) → rule pre-check (hard gates: age/credit/amount ceiling decided by the engine) → comprehensive assessment (LLM generates analysis with rule results in context) → rule re-check (amounts and terms in the recommendation validated one by one) → human sign-off. The LLM's output is always wrapped in rules.

#### 4. Anti-Patterns and Evaluation

- **Anti-pattern**: using the prompt to "teach" the model every business rule — with many rules, omissions are inevitable, and every rule change explodes prompt maintenance. Rules belong in the engine; the prompt carries only the high-frequency core;
- **Evaluation**: the rule-violation rate (share of LLM outputs bounced by the engine) is a first-class metric; every LLM-involved decision leaves an auditable trail (input, draft, rule-check results, final decision);
- **Boundary judgment**: for each new requirement ask "is this a judgment problem or a rules problem" — judgment goes to the model, rules go to the engine, and mixed ones get split.

</details>

**3. Are Hooks Always More Reliable Than Skills? And What Is the Relationship Between CLAUDE.md and Skills?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Orthogonal Dimension of the Three: Timing and Determinism

- **CLAUDE.md**: context **injected into every session** — global conventions, project facts, behavioral preferences. Unconditionally applied, but occupies context;
- **Skills**: **on-demand-loaded** methodology packages — expanded when the model decides the trigger applies (progressive disclosure). Content is guidance for "how to do this class of task well";
- **Hooks**: shell commands **deterministically executed** at lifecycle points (pre-commit, before/after tool calls) — enforced by the engine; the model cannot skip or forget them.

#### 2. "Are Hooks Always More Reliable Than Skills?" — It Depends on What You Mean

- In the sense of **enforcement**: yes. Hooks are guaranteed to run by the engine (the model cannot skip them even if it wants to); skills depend on the model's judgment and compliance and can be forgotten or glossed over;
- But they do different jobs: **hooks are deterministic actions** (validation, formatting, blocking dangerous operations), **skills are methodology guidance** (how to write good docs, how to debug). Constraints that are high-reliability-requirement and enumerable (checks that must run every time) belong in hooks; methodology that requires flexible model application and cannot be enumerated as commands belongs in skills;
- Misuse: writing "how to write code" as a hook (impossible — writing isn't an enumerable check); writing "run lint before every commit" as a skill (unreliable — the model may forget to trigger it).

#### 3. CLAUDE.md vs Skills: Frequency × Cost Decides the Home

- **CLAUDE.md holds global conventions**: short content every session needs (code style, common commands, project-structure pointers);
- **Skills hold task-specific methods**: infrequent but long task guidance, loaded on demand without occupying daily context;
- The criterion is **usage frequency × content length**: frequent and short → CLAUDE.md; infrequent and long → Skill; frequent and long → Skill + a one-line pointer in CLAUDE.md.

#### 4. Composed Practice (Three Layers, Each Its Own Job)

- CLAUDE.md says "**when to use what**" (global conventions and an index);
- Hooks enforce "**what must run**" (deterministic validation and blocking);
- Skills teach "**how exactly to do it**" (on-demand methodology).
- The three complement each other: CLAUDE.md is unconditional but occupies context, skills are on-demand but not enforced, hooks are enforced but only fit deterministic actions.

</details>

**4. What Are the Responsibility Boundaries of a Lead Agent and Sub-Agents, and What Is the Standard Collaboration Flow?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Responsibility Boundary: The Lead Doesn't Execute; Executors Don't Make Global Decisions

- **Lead Agent**: task decomposition (breaking the goal into a subtask list with dependencies and acceptance criteria), delegation and scheduling, result aggregation and verification, global state and budget management (total token budget, progress, failure handling);
- **Sub-agents**: execution of one clearly-scoped subtask (in an independent context, seeing only their task spec + required materials), returning **structured results** (conclusion + evidence + unresolved issues/risks).

Boundary principle: **the Lead doesn't execute details** (otherwise subtask data pollutes the orchestrator's context, defeating decomposition); **sub-agents don't make global decisions** (their information and mandate cover only the subtask).

#### 2. The Standard Collaboration Flow

1. **Decompose**: the Lead produces a subtask list, each entry carrying: goal, required materials, output format, completion criteria (acceptance conditions);
2. **Dispatch**: schedule by dependencies — independent ones in parallel, dependent ones in topological order;
3. **Execute**: each sub-agent works in its own context; the process never pollutes the orchestrator;
4. **Return**: structured results come back (conclusion, evidence references, confidence, open issues);
5. **Aggregate and verify**: the Lead checks results against the task spec's acceptance criteria (never trusting the report alone — see the banked acceptance question); failing work is re-dispatched or adjusted;
6. **Synthesize**: sub-results combine into the final deliverable.

#### 3. The Self-Contained Task Spec (the Key to Collaboration Quality)

Every task spec must be **self-contained**: sub-agents cannot see the Lead's full context, so the spec must carry goal, background material, output format, and acceptance criteria in one shot — vague specs are failure cause number one.

#### 4. Failure Semantics and Common Anti-Patterns

- Declare each subtask's failure semantics upfront (critical / skippable / retryable — see the banked sub-agent fault-tolerance question);
- Anti-patterns: the Lead executing details itself (context pollution), fuzzy subtask boundaries (mutual waiting or duplicated work), delegation without acceptance criteria (report-trusting), unstructured results (expensive secondary interpretation by the Lead).

</details>

**5. Why Didn't Your Project Use a SOTA Closed-Source Model? What Are the Core Reasons Behind the Model Selection?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The First Principle of Selection: Not "the Strongest" but "Optimal Under Constraints"

SOTA closed models represent the general-capability ceiling, but production selection optimizes under **compliance, cost, controllability, and task-fit constraints**. "SOTA" is only one dimension among many.

#### 2. Legitimate Reasons Not to Use SOTA Closed Models

- **Data privacy and compliance**: enterprise data cannot leave the domain (finance, healthcare, legal, government); regulation demands private deployment — pure API solutions are excluded outright;
- **Cost structure**: SOTA APIs bill per token; at high traffic, costs far exceed self-hosted open models (scale inverts the cost curve);
- **Controllability and customization**: domain fine-tuning, custom behavior, version pinning — closed APIs offer limited fine-tuning, change versions arbitrarily, and can raise prices or shut down (vendor lock-in risk);
- **Latency and availability SLAs**: local deployment gives controlled latency and no external dependency failure surface;
- **Task fit**: SOTA is a general-benchmark ceiling; a fine-tuned mid-size model on a vertical task is often "more accurate, cheaper, faster" — task specialization beats general ceilings.

#### 3. When a SOTA Closed Model IS the Right Choice

- No sensitive data and low traffic (self-built infrastructure doesn't pay off);
- The task genuinely needs top-tier general capability (complex reasoning, high-quality creation);
- No customization or version-pinning needs.
- Low traffic + high difficulty = the API sweet spot.

#### 4. The Decision Framework (Filter in Order)

1. **Constraint filter**: compliance/privacy/deployment requirements eliminate options first;
2. **Economic modeling**: projected token costs vs self-hosted GPU costs (including ops);
3. **Capability measurement**: benchmark candidates on YOUR task's eval set (public leaderboards don't predict your task — see the banked evaluation questions);
4. **Risk assessment**: vendor lock-in, outage and price-change contingencies.

#### 5. The Common Landing Pattern: A Hybrid Strategy

Sensitive data and high-frequency requests go to private/open models; hard cases route up to the SOTA API (tiered routing — echoing the banked model-switch cost question: routing itself costs money, so do the math).

</details>

**6. What Core Problem Does Speculative Sampling Solve, and What Is Its Basic Approach?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Core Problem: the Serial Bottleneck of Autoregressive Decoding

LLM generation is token-by-token autoregressive — every token requires a full forward pass of the large model. The decode phase is classic memory-bound: each forward produces just one token, wasting GPU parallelism; speed is capped at "serial steps × per-step latency".

#### 2. The Basic Approach: a Small Model Drafts, the Large Model Verifies

- **Draft**: a small, fast draft model generates k candidate tokens cheaply;
- **Parallel verification**: the large model runs **one forward pass** over "prefix + k candidates", producing logits for all k positions at once — one forward verifies k tokens instead of k forwards verifying one;
- **Accept/reject**: candidates are checked one by one — accepted ones are kept; at the first rejected token the sequence is cut and that position is resampled by the large model; if all are accepted, one bonus token from the verification pass is added.

#### 3. The Key Property: Lossless

Through a **rejection-sampling** accept/reject rule (acceptance probability adjusted by the draft/target probability ratio), the final output distribution is **mathematically identical** to sampling directly from the target model — acceleration without changing the distribution. This is the essential difference from "let the small model generate directly" (whose quality is capped by the small model).

#### 4. The Efficiency Ledger

- Per loop: 1 draft generation (k cheap draft forwards) + 1 large-model verification (expensive but producing k+1 tokens in parallel);
- Speedup depends on the **acceptance rate**: the closer the draft distribution to the target, the higher the acceptance; with acceptance rate α, theoretical speedup ≈ (1−α^(k+1)) / ((1−α)·c + 1) (c = draft/target per-step cost ratio);
- Low acceptance is counterproductive: wasted drafts and wasted verifications make it slower than plain decoding — draft-model choice and alignment are the crux.

#### 5. The Variant Ecosystem

Self-speculative (the model's own shallow layers draft — no separate model), Medusa (multiple heads guessing several tokens at once), EAGLE (drafting from the target model's features), tree-shaped speculation (verifying a candidate tree). The core idea is constant: **trade cheap guesses for parallel utilization of the large model's forward pass**.

</details>

**7. Why Can't Absolute Loss or PPL Be Directly Compared Across Different Models?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Root Cause: Different Tokenizers Mean Different Units

Loss/PPL is the **per-token average** negative log-likelihood. Different models use tokenizers with different compression rates (varying average bytes per token), so the same text is split into different numbers of tokens by different models — the averaging basis differs entirely:

- **Character-leaning tokenizers**: many short tokens, each easier to predict (more guessable characters in context), so average loss is naturally lower;
- **High-compression tokenizers**: few long tokens, each carrying more information to predict, so average loss is higher;
- A "lower loss" may only reflect "finer tokenization" — saying nothing about model capability.

#### 2. A Concrete Example

The same 100-character text: tokenizer A cuts it into 100 tokens (1 char/token), tokenizer B into 40 (2.5 chars/token on average). B's per-token prediction carries more information, so B's loss number is higher — **yet B's higher compression rate usually means better training and inference efficiency**. Comparing raw loss numbers yields exactly the wrong conclusion.

#### 3. Reliable Comparison Methods

- **Same-model trends**: under one tokenizer, loss changes across training stages are comparable (convergence monitoring);
- **Byte-normalized metrics**: bits-per-byte (BPB) — normalized by UTF-8 byte count, eliminating tokenization differences, cross-model comparable;
- **Downstream task evaluation**: task accuracy on a fixed eval set — rank by capability, not fit (echoing the banked PPL-computation question: that one covered how to compute it; this one covers whether the number can be compared).

#### 4. Reporting Discipline

Always annotate: the tokenizer and its compression rate (average bytes per token), the eval set, and the splitting method. When you see claims like "loss 20% lower across models", the first question should be "same tokenizer?".

</details>

**8. What Is the Role of the Agent Card in the A2A Protocol, and What Information Does It Usually Contain?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Positioning: A2A and the Agent Card

A2A (Agent2Agent, an open protocol published by Google in 2025) solves **agent-to-agent interoperability**: how agents built with different frameworks, by different organizations, discover and call each other. The Agent Card is the "business card" of this system — a public JSON metadata file, typically hosted at `/.well-known/agent.json` (by analogy with the robots.txt convention of the web).

#### 2. What the Agent Card Does

- **Service discovery**: clients fetch the card at the well-known path to learn "which agents exist and where";
- **Capability matching**: the card declares what the agent can do (its skill list), so tasks can be routed to a suitable agent;
- **Access negotiation**: callers learn the endpoint URL, authentication requirements, and input/output modalities from the card — integration per declaration, no private onboarding docs needed.

#### 3. What It Usually Contains

- **Identity**: name, description, provider info, version;
- **Capabilities**: the skills list — each skill's id, description, input/output modalities (text/file etc.), supported task types;
- **Access**: service endpoint URL, authentication requirements (API key/OAuth declarations), streaming support;
- **Boundary declarations**: unsupported capabilities, default interaction modes.

#### 4. Division of Labor vs MCP (Complementary, Not Competing)

- **MCP connects "agent ↔ tools/resources"** (vertical: an agent accessing databases, APIs, capabilities);
- **A2A connects "agent ↔ agent"** (horizontal: task delegation and collaboration between agents);
- A complete system usually needs both: agents use MCP to access tools and A2A to collaborate with each other — the Agent Card gives "horizontal collaboration" a standardized discovery entry.

#### 5. Caveat

The A2A protocol is still evolving; field names and mechanisms should follow the latest specification. This answer covers its core design idea: standardized capability declaration and discovery.

</details>

**9. Why Does Subword Tokenization Reduce a Model's Parameter Count?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Vocabulary Size Directly Determines Parameter Count

The input embedding matrix is V×d (vocab size × hidden dim) and the output head is d×V — **the larger the vocabulary V, the more parameters these two matrices carry**. Reducing V is the direct lever for cutting parameters.

#### 2. The Vocabulary Explosion of Word-Level Tokenization

Word-level tokenization requires every word form to be an independent entry: run, runs, running each occupy one slot — English inflections plus proper nouns and new words blow the vocabulary up to hundreds of thousands or millions. Consequences:

- A huge embedding matrix;
- Rare words' embeddings are under-trained (words appearing once or twice never learn good representations);
- The OOV problem: unseen words cannot be represented.

#### 3. How Subword Tokenization Solves It

BPE/WordPiece/SentencePiece decompose words into **shared high-frequency subword units**: unhappiness → un + happi + ness. Effects:

- Vocabulary drops from millions to **30k–150k** — embedding and output-layer parameters shrink accordingly;
- Word forms share subwords (run/runs/running share run + inflection suffixes), so frequent subwords are well trained;
- Any new word decomposes into known subwords — **the OOV problem disappears**;
- Subword units are shared across languages (tighter multilingual vocabularies).

#### 4. The Trade-off: Not Free

Finer subwords → **longer token sequences** for the same text → more attention compute and less content per context window; coarser subwords return to vocabulary explosion. The number of BPE merges (vocab size) balances "sequence-length cost" against "vocabulary/parameter cost" — which is exactly why models differ in compression rate (directly related to the banked loss/PPL comparability question).

#### 5. Modern Practice

Mainstream LLM vocabularies range from 30k (LLaMA-1's 32k) to 250k (multilingual models); a larger vocabulary improves compression (fewer tokens per text) at the cost of parameters and embedding training adequacy — vocabulary size is itself a model-design hyperparameter.

</details>

**10. What Is the Value of Multi-Hop Reasoning in Graph-Structured Reranking?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Structural Blind Spot of Single-Hop Retrieval

Traditional retrieval (vector/keyword) selects documents by "direct similarity to the query" — it finds documents that **resemble the question** but misses **indirectly relevant** key ones: document B doesn't look like the question, yet contains the intermediate link connecting A to the answer. Multi-hop QA (answers requiring chaining two or more documents) fails under such retrieval by construction.

#### 2. What Graph-Structured Reranking Does

- **Build the graph**: organize candidate documents/entities into a graph — nodes are documents or entities, edges are citations, entity co-occurrence, semantic links;
- **Multi-hop expansion**: from directly hit nodes, expand 1–2 hops along edges, pulling "linked-through-the-chain" documents into the candidate pool;
- **Rerank**: expanded candidates are re-ranked by "strength of the reasoning path to the query" — documents on a path gain score for connecting the evidence chain, not merely for their own similarity to the query.

#### 3. The Value of Multi-Hop Reasoning

- **Recalls indirect evidence**: finds documents that "don't look like answers but connect to them" — filling the structural blind spot of single-hop retrieval;
- **Supports complex questions**: multi-hop QA ("the institution of the advisor of A's author" — questions requiring chained information) depends on cross-document linkage paths;
- **Improves reranking quality**: the ranking basis upgrades from "similarity" to "reasoning-path strength", closer to the true evidence structure of answering the question.

#### 4. Costs and Controls

- Graph-construction cost (entity linking, relation extraction, index maintenance);
- Expansion noise control: hop limits (usually 2–3), path relevance decay (weights attenuate per hop), preventing expansion blowup;
- Latency: multi-hop expansion and subgraph retrieval are slower than single-path retrieval.

#### 5. Fit Judgment

Biggest gains for multi-hop QA and tasks needing cross-document evidence chaining; limited gains for single-hop factual QA (complementary to the banked hybrid-retrieval question: hybrid solves "wording mismatch", graph multi-hop solves "missing reasoning links" — different dimensions of retrieval mismatch).

</details>

