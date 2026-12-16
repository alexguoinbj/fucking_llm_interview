# 14.7 Mixed Practical Questions 2026-12-16 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. In Self-Attention, What Roles Do Q, K, and V Play Respectively?**

<details>
<summary>💡 Show Answer</summary>

Q, K, and V are three representations of the same input, produced by three distinct learnable projection matrices (W_Q, W_K, W_V), with the following division of labor:

#### 1. Query (Q): Initiates the Lookup

Represents what the current token "is looking for": it dots with every position's K — the larger the dot product, the better the match — then, after scaling and softmax, forms the attention weights.

#### 2. Key (K): The Index Being Matched

Each position's "label/description" — the object of the query — determines what kind of query that position responds to. The Q·K scoring is a learned matching function: training W_Q and W_K teaches the model "what to ask" and "how to be found".

#### 3. Value (V): The Content Actually Delivered

Once the weights are computed, the output is a weighted sum of the V vectors — V carries the information that actually flows into subsequent computation.

#### 4. Intuition: A Retrieval System

Q is the query text, K is the document's keyword index, V is the document body — "matching via Q·K, fetching via V". The same word's optimal representation "as a searcher" differs from its optimal representation "as an information provider"; that decoupling of matching representations (Q, K) from output representations (V) is precisely why the three are separate.

#### 5. Additional Details

- The √d_k scaling: dot-product variance grows with dimension; oversized logits saturate the softmax (vanishing gradients), so dividing by √d_k keeps numerics stable;
- Multi-head: independent W_Q/W_K/W_V groups perform "ask-match-deliver" in parallel subspaces (syntax, coreference, position, etc.), concatenated and re-projected;
- Relation to attention weights: Q·K decides "where to look", V decides "what you see" — the two roles must not be conflated in interpretability analysis.

</details>

**2. What Problem Does the Hyperparameter Scaling Law in Qwen2.5 Pretraining Solve, and How Does It Differ from Common Prior Usage?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Traditional Use of Scaling Laws: Deciding "Scale"

The classic Kaplan/Chinchilla line answers a **resource-allocation question**: given a compute budget C, fit loss against parameter count N and data size D, and answer "how large a model, how many tokens" (Chinchilla: scale N and D proportionally). It settles "how big", not "how to train".

#### 2. Qwen2.5's Usage: Deciding "Configuration" (Hyperparameter Scaling Law)

Qwen2.5 applies scaling laws to **training-hyperparameter selection**: for different model sizes/architectures, predict the optimal learning rate, batch size, and so on. The core method is "small-model proxy sweeps + scaling extrapolation" — sweep hyperparameters on several small models, fit how the optimum scales with size (e.g., width), extrapolate to the large model instead of expensively trial-and-erroring on it directly.

#### 3. Methodological Background

This follows the μP/μ-Transfer line: optimal hyperparameters (e.g., LR) scale with model width along predictable power laws, so optima found on a proxy model transfer to the target by rule. Qwen2.5's technical report operationalizes this — each size tier gets predicted-optimal LR/batch rather than a per-tier grid search.

#### 4. The Core Problem Solved

- **Sweeping on large models is infeasible**: one training run is enormously expensive and a wrong LR is costly; scaling laws turn "trial and error" into "prediction", buying large-model configuration certainty with small-model compute;
- **Cross-size consistency**: configurations derived from one scaling rule make training curves and results comparable across the model family, easing unified management.

#### 5. Summary of the Difference from Prior Usage

Prior scaling laws answered "how large a model, how much data" (a scale decision); Qwen2.5's hyperparameter scaling law answers "what LR/batch to train with" (a configuration decision) — from a compute-allocation tool to a training-configuration tool.

#### 6. Limitations

Extrapolation depends on proxy experiments matching real training (data distribution, duration assumptions); predictions drift when training length or data mixes change, so small-scale validation runs remain the backstop.

</details>

**3. Why Does Dense Attention Degrade on Long-Context Inference, and How Can It Be Mitigated?**

<details>
<summary>💡 Show Answer</summary>

Long-context problems for dense attention split into two layers: the compute layer (O(T²) compute/memory — engineering-solvable) and the **effect layer** (the core here: the model "gets dumber" beyond its training length). Mechanisms of the degradation:

#### 1. Positional-Encoding Extrapolation Failure

During pretraining the model only saw RoPE phases up to a limited length (e.g., 4k/8k); beyond that, positions enter "unseen frequency territory", attention distributions distort — long-range token matching goes haywire and perplexity rises. This is the primary cause.

#### 2. Attention Dilution and "Lost in the Middle"

As sequences lengthen, softmax normalization spreads attention mass over more tokens, diluting key information; combined with the mid-position weight dip of "lost in the middle", utilization of evidence in the middle of long documents is systematically low.

#### 3. Scarcity of Long-Range Dependencies in Training Data

Pretraining corpora contain few samples with strong 50k-span dependencies — the model never learned to retrieve and aggregate across very long contexts; the ceiling was short-range all along.

#### 4. Mitigation Routes

- **Positional-encoding level**: RoPE interpolation (PI), NTK-aware scaling, YaRN — compress phases back into the trained range; ALiBi's linear bias extrapolates naturally;
- **Training level**: long-context continued pretraining (length upsampling, stretching the window with long documents stepwise);
- **Architecture level**: sparse attention, sliding window + a few global tokens, retrieval augmentation (replace "stuff the whole text" with "retrieve relevant chunks");
- **Parallel engineering fixes**: FlashAttention/PagedAttention solve compute and memory, NOT extrapolation failure — keep the two separate; do not mistake "faster" for "fixed".

#### 5. Practical Judgment

Evaluate long-context ability with dedicated length-generalization tests (needle-in-a-haystack by length and depth); never extrapolate from short-context scores; when selecting models, check whether the reported "training context length" matches the "max supported length".

</details>

**4. What Is Mixed-Precision Quantization, and What Are Its Main Characteristics and Applicable Scenarios?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition

Mixed-precision quantization means **different layers/operators within one model use different numeric bit-widths**: quantization-sensitive layers keep FP16/BF16 while insensitive layers are compressed to INT8/INT4 — trading layer-by-layer differentiation for the best overall precision/resource balance.

(Note the distinction from training-side "mixed-precision training": that is the FP16-compute + FP32-master-weights training trick; this is an inference/deployment technique.)

#### 2. Why Layer-by-Layer

Sensitivity to quantization differs across layers:

- **Sensitive**: around LayerNorm/softmax (wide numeric ranges, outliers), embeddings, first/last layers, residual junctions — low precision directly distorts these distributions;
- **Insensitive**: most FFN/attention matrix multiplies — well-behaved weight distributions lose little at INT8/INT4.

#### 3. Deciding What Goes Low-Precision

- **Per-layer sensitivity analysis**: quantize one layer at a time, measure task-metric/perplexity deltas, downgrade the layers where the delta is small;
- **Proxy metrics**: rank sensitivity automatically via weight second-order information or output-distribution drift (KL) — the HAWQ line of work;
- **Automated bit-width search**: treat per-layer widths as a search space optimized under memory/latency constraints.

#### 4. Characteristics

- Pros: markedly better accuracy than all-INT8/INT4 at markedly lower resources than all-FP16 — tunable points along the accuracy-resource curve;
- Costs: kernel dispatch and operator management are complex; compute overhead and engineering complexity exceed uniform bit-widths; many width combinations mean non-trivial search and validation effort.

#### 5. Applicable Scenarios

- Edge/on-device deployment: constrained memory and compute with an accuracy red line to hold;
- LLM serving cost reduction: most layers INT8, sensitive layers FP16 — the common sweet spot;
- Precision-critical paths: rerank scoring, output-logit layers, and other numerically delicate modules stay high-precision.

#### 6. Related Ecosystem

SmoothQuant (migrating activation quantization difficulty into weights), GPTQ/AWQ (weight quantization algorithms), HAWQ (automated mixed-precision search) — mixed precision is typically the final form where these combine.

</details>

**5. How Do You Compute the Perplexity (PPL) of a Text with GPT-2? Explain the Core Steps, the Formula, and Long-Text Handling.**

<details>
<summary>💡 Show Answer</summary>

#### 1. Definition and Formula

Perplexity measures how "surprised" a language model is by a text:

PPL = exp( (1/N) · Σ_{i=1..N} −log p(t_i | t_<i) )

i.e., the exponential of mean negative log-likelihood over tokens — equivalently, the geometric mean of the model's effective candidate count per step. Lower PPL means more confident prediction.

#### 2. Core Steps

1. **Tokenize**: encode the text with GPT-2's own tokenizer (PPL must be computed under the target model's vocabulary; cross-vocabulary comparisons are invalid);
2. **Build the autoregressive target**: input = tokens[:-1], labels = tokens[1:] (shifted right so the model predicts the next token at each position; HF models shift internally and compute cross-entropy when you pass labels);
3. **Forward pass**: under `torch.no_grad()`, get per-token NLL (from model loss × token count, or manual cross_entropy over logits);
4. **Aggregate**: PPL = exp(total NLL / valid token count).

#### 3. Long Texts: Sliding Windows

GPT-2's context limit is n_positions=1024, so long texts must be chunked:

- **Non-overlapping chunks**: simple, but each chunk's start has no preceding context — systematically inflating PPL;
- **Sliding window with stride**: the previous chunk's tail serves as the next chunk's context, counting NLL only for "newly entered" tokens — more accurate; smaller stride means more accurate but slower (compute ∝ length/stride). Stride 512 with window 1024 is the common accuracy-cost compromise.

#### 4. Implementation Notes

- Same device as the model; `no_grad()` to save memory;
- Mind special tokens: BOS handling affects the first token's conditional probability;
- Numerical stability: use the model-returned loss (internally stable log-sum-exp) rather than hand-rolling softmax-then-log.

#### 5. Interpretation and Limitations

- PPL only compares models under the **same vocabulary and task distribution**; comparing PPL across different tokenizers is a classic mistake;
- Low PPL ≠ good downstream performance: it measures fit to the text distribution, not instruction-following or factuality;
- Proper uses: training-convergence monitoring, text naturalness measurement, quick generation-quality checks — not a substitute for capability evaluation.

</details>

**6. When the Business Demands High Stability, How Do You Trade Off Deterministic Workflows Against ReAct/Agent Patterns?**

<details>
<summary>💡 Show Answer</summary>

This is the first-order architecture question for LLM applications. The essential difference: **who decides the path** — in a Workflow the path is predefined by humans (the LLM is just a node on it); in an Agent the path is decided by the model at runtime (the ReAct loop).

#### 1. Five Dimensions of the Trade-off

- **Determinism and testability**: workflow paths are fixed — assertable, regression-testable, auditable; agent behavior drifts with input, evaluation is statistical, and failures are hard to reproduce;
- **Latency and cost**: agents pay a "thinking" call per step, with high token spend and high variance; workflow nodes can be small models, rules, or no model at all;
- **Failure modes**: workflow failures are "failures of anticipated branches" (easy to catch, retry, degrade); agent failures are behavioral — loops, drift, out-of-bounds actions — needing guardrails, not exception handlers;
- **Capability ceiling**: workflows only handle foreseen scenarios; long-tail combinations leak through; agents handle unplanned situations — that is why they exist;
- **Ops and iteration**: changing a workflow = changing code (controlled); changing an agent = changing prompts/models (expensive regression verification).

#### 2. Rules of Thumb

- **High stability requirements, clear process, expensive errors** (payments, ticketing, production operations, compliance) → workflow-dominant;
- **Open inputs, unenumerable paths** (open-ended research, troubleshooting, complex writing) → agent;
- Middle ground: mostly fixed tasks with a few hard-to-enumerate branches → workflow skeleton with local agent nodes.

#### 3. The Practical Mainstream: Hybrid Architecture

Mature systems are commonly "workflow as skeleton, agent as node": stages and gates (approvals, validations, rollback points) are fixed by the orchestrator, while individual complex nodes allow multi-step agent autonomy; critical actions (writes, outbound sends) get human confirmation or hard validation under either paradigm.

#### 4. Evolution Path

Start with a workflow (it runs, it's acceptable), watch which nodes' branch enumeration becomes unmaintainable, agentize those nodes step by step, and validate with evaluation guardrails (acceptance assertions + canary) before expanding — agentization is a gradual transfer of control, not a one-shot architecture flip.

</details>

**7. In Agent Development, What Is the Relationship Among Skills, MCP, and Prompts, and What Is Each One's Boundary of Responsibility?**

<details>
<summary>💡 Show Answer</summary>

All three "augment the model", but at completely different layers: **prompts are knowledge within the current session, Skills are methodology crystallized into assets, MCP is the standardized protocol for capability access**.

#### 1. Prompts: Direct Input Within the Session

- Scope: one session — instructions, context, and examples live in the prompt, consuming context every time;
- Limitations: not reusable, not discoverable, gone when the session ends; stuffing full methodologies into prompts bloats the window (which is exactly why Skills emerged).

#### 2. Skills: Reusable Methodology Assets

- "How to do this class of task" crystallized into a structured package: SKILL.md (trigger conditions + workflow) + reference files (detailed docs) + scripts (deterministic logic);
- The key mechanism is **progressive disclosure**: normally only name/description is resident (for trigger decisions); the body loads only when triggered — methodology lives in a "library" without occupying daily context;
- Positioning: think "advanced prompt + companion scripts" — it teaches the model **how to do things** but does not connect to external systems.

#### 3. MCP: The Protocol Layer for Capability Access

- Standardizes access to external tools and data sources (databases, filesystems, APIs), solving "can we connect, can we call, how to discover, how to authorize";
- A tool provider implements one Server consumable by any MCP client — cross-app ecosystem reuse is its core value (vs Function Calling, see the banked question);
- Positioning: MCP handles the **connection and execution channel**, not "when to use what, and how well".

#### 4. How the Three Cooperate

- MCP provides the "hands" (callable tools), Skills provide the "operating manual" (how to use those hands to complete the task), prompts carry "this session's specific instructions and context";
- Example: a database MCP Server offers a query tool; a "data analysis" Skill specifies look-at-schema-first, validate results; the user's prompt states this session's concrete question;
- Boundary rule: missing capability → add an MCP tool; capability exists but executed wrong → write a Skill to crystallize the method; one-off task → just write a prompt, no need to crystallize.

#### 5. Common Misconception

Treating them as competitors ("with MCP, do we still need Skills?") — they are not substitutes: without MCP's connections, a Skill's methodology has nothing to execute; without Skills' methodology, MCP tools are bare capabilities; without prompts, neither receives this session's concrete goal.

</details>

**8. A RAG System Recalls 20 Chunks of Which 15 Are Semantically Similar but Answer-Irrelevant, and the LLM Hallucinates Over the Garbage — How Should Reranking Be Done?**

<details>
<summary>💡 Show Answer</summary>

This is the classic mismatch between recall and relevance: the recall stage loosens matching to protect recall, and "semantically similar" ≠ "answer-relevant" — embedding similarity captures "same topic", not "can answer the question". Reranking adds the missing **relevance refinement** layer.

#### 1. Rerank Options and Selection

- **Cross-encoder reranking (the workhorse)**: concatenate query with each candidate and score pairwise through a cross-encoder — highest accuracy (token-level interaction) at high cost, hence the funnel "recall wide (100–200 chunks) → rerank narrow (keep top 3–5)";
- **LLM as reranker**: listwise (rank the whole candidate list) or pointwise scoring, optionally with a rubric ("does it contain the evidence needed to answer"); costlier and slower — fits high-value paths or as an arbiter layer;
- **Lighter complements**: ColBERT-style late interaction (accuracy/cost middle ground), rule filters (source authority, recency, doc type), and query analysis upfront (rewrite ambiguous queries before recall).

#### 2. Targeted Fixes for "Similar but Irrelevant"

- **Hard-negative training**: off-the-shelf rerankers get fooled by "same topic, no answer" text too — fine-tune the reranker with hard negatives mined from business data (same-topic passages lacking the answer); this is the key to the exact problem described;
- **Rank by evidence sufficiency, not similarity**: change the rubric to "contains the concrete evidence needed" (entities, numbers, steps) rather than "related to the topic";
- **Less-is-more assembly**: when high-scoring candidates are scarce after reranking, give 3 highly relevant chunks rather than 15 garbage ones — garbage context is not merely useless, it steers the model into confident fabrication (directly linked to hallucination).

#### 3. Evaluation Loop

- Offline: measure precision@k / nDCG before vs after reranking on a labeled set; track both "garbage pushed down" and "relevant lost" (recall damage);
- Online: citation hit rate (do the cited chunks actually support the answer), negative-feedback rate, refusal rate (are unanswerable queries refused).

#### 4. Proper Expectations

Reranking is the last gate for relevance quality, but it cannot fix a hole in recall itself: if the relevant document never entered the candidate pool, even the best reranker is picking the tallest dwarf. The right expectation: push "similar-but-irrelevant" down, lift "actually contains the answer" up, and hand the LLM a small, clean context.

</details>

**9. In Distillation and Trajectory Training, How Should Teacher Trajectories That Go Wrong Early and Stay Wrong Be Handled, and Why Can't They Be Used for Training As-Is?**

<details>
<summary>💡 Show Answer</summary>

The signature of such trajectories: **wrong intermediate steps with a coincidentally correct final result** (stumbled into it later), or wrong throughout. Direct training on them causes the following harms; handling follows.

#### 1. Why Not Train on Them As-Is

- **Spurious correlation**: wrong actions get bound to "eventually correct", so the student learns the path "flail first, stumble into success" rather than the correct method — and at test time it faithfully reproduces the wrong steps;
- **Error propagation gets baked in**: wrong intermediate states as context induce more downstream errors; training on such trajectories writes the cascade pattern into the model;
- **Wasted inference budget**: the student adopts a "detour" style — more steps, higher cost, and longer trajectories accumulate more errors;
- **Signal-to-noise drop**: bad trajectories dilute the effective gradient, slowing learning on correct paths.

#### 2. Handling (cheapest first)

- **Result-process consistency check**: drop wrong-result trajectories outright; for correct results, audit the intermediate steps — did tool calls succeed, did assertions pass, is each step executable;
- **Step-wise verification (process supervision)**: validate legality/correctness per step (executable, valid arguments, expected state transitions); keep only fully green trajectories — the data-side application of the PRM idea;
- **Trajectory repair/pruning**: for correct-result trajectories with local wrong steps, cut or replace the bad segments before adding (preserves more information than discarding the whole trace);
- **Self-consistency filtering**: sample the teacher multiple times; keep only majority-consistent trajectories — one-off lucky successes are voted out;
- **Minimality review**: assess "correct but roundabout" trajectories for path minimality; prefer concise paths unless the detour is itself the teaching content (e.g., demonstrating a debugging process).

#### 3. The Deeper Point

This is the ORM (outcome reward) vs PRM (process reward) debate projected onto data engineering: **a final-result-only filter cannot distinguish "truly knows" from "got lucky"**. In distillation datasets, per-step pass rate predicts student performance far better than final-answer accuracy.

#### 4. Practical Recommendation

Fix four gates in the distillation pipeline: executability → step-wise assertions → result alignment → de-roundabout/dedupe; monitor each gate's rejection rate — a sudden shift usually means teacher behavior drift (version or prompt change), a first-class data-quality signal.

</details>

**10. When Building an LLM/Agent System, How Do You Choose Among Relational, Graph, Vector, and Cache Databases, and What Is Each One's Role?**

<details>
<summary>💡 Show Answer</summary>

The first principle of selection: **choose by data shape and query pattern, not by novelty**. The four database classes have distinct roles in LLM systems, and almost always operate in combination.

#### 1. Each One's Role

- **Relational (Postgres/MySQL)**: the "source of truth" for core business state — orders, accounts, task records, agent execution history and audit logs. Strong transactions, consistency, and complex conditional queries; "what actually happened" lives here;
- **Graph (Neo4j etc.)**: traversing relationship-dense knowledge — knowledge graphs, permission networks, multi-hop dependency analysis. The core value is **multi-hop queries** (which permissions do my friends' friends have) as native operations, versus expensive multi-level JOINs in relational stores;
- **Vector (Milvus/Qdrant/pgvector)**: does exactly one thing — semantic similarity retrieval. RAG embedding indexes, memory recall. It is not "a more advanced database"; it is a specialty tool for approximate nearest-neighbor (ANN) queries;
- **Cache (Redis)**: session state, hot data, distributed locks, rate-limit counters. Low-latency point reads/writes, with loss tolerance (rebuildable data).

#### 2. Decision Criteria

- **Data shape**: structured rows → relational; relationship networks → graph; high-dimensional vectors → vector; hot KV → cache;
- **Query pattern**: exact conditions/aggregation → SQL; multi-hop traversal → graph; semantic nearest neighbors → vector; point reads/counters → cache;
- **Consistency requirements**: money and state machines → relational transactions; cache loss acceptable → Redis; indexes rebuildable → vector.

#### 3. The Typical LLM-Context Stack

Common combination: **Postgres for business and tasks (truth) + a vector store for embeddings (pgvector can double for small scale, saving a component) + Redis for sessions/caching + a graph store only when genuine multi-hop knowledge queries exist**.

#### 4. Common Mistakes

- Using the vector store as a "modern database": stuffing business state into it — no transactions, no complex queries; outside semantic retrieval it does nothing well;
- Adopting a graph store too early: high ops cost; if two levels of JOIN express the query, don't add a graph for the words "knowledge graph";
- Ignoring consistency boundaries: agent execution state in Redis with no persistence strategy means an instance restart wipes the task scene — state belongs in the relational store; caches hold only the rebuildable.

#### 5. Evolution Advice

Start with the trio "Postgres + pgvector + Redis" (covers the vast majority), and introduce a dedicated graph/vector store only when real multi-hop queries or vector-scale/latency pressure appear — every new component must prove itself with a query pattern the existing stack genuinely cannot serve.

</details>

