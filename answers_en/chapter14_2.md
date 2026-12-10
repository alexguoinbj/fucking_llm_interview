# 14.2 Mixed Practical Questions 2026-12-10 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. What Is the Basic Computation Flow of FlashAttention?**

<details>
<summary>💡 Show Answer</summary>

FlashAttention is an IO-aware exact attention implementation: no approximation, no dropped information — it restructures the computation order to avoid materializing the L×L attention matrix.

#### 1. Tiling

The sequence is divided into blocks of size B (query blocks and key/value blocks); the full L×L attention matrix is never computed at once.

#### 2. Block-by-Block Computation with Online Softmax

For each query block, key/value blocks are loaded one by one to compute local attention; an online softmax accumulates the normalization factor and weighted output across blocks, passing only running statistics (current max, running sum) between blocks so the final result matches the global softmax.

#### 3. SRAM Residency and Memory Savings

The current blocks are computed while resident in GPU on-chip SRAM, avoiding writing the L×L matrix to HBM: memory drops from O(L²) to O(L), and the bottleneck shifts from compute to memory access.

#### 4. Effect

- Exact equivalence: results match standard attention (up to floating-point summation order).
- Long-sequence friendliness: lower memory and reduced memory traffic yield real speedups, making long-context training/inference practical — a foundational technique for long-window models. FlashAttention-2/3 further optimize parallelism and hardware utilization.

</details>

**2. What Is Greedy Decoding and How Does It Work During Sequence Generation?**

<details>
<summary>💡 Show Answer</summary>

Greedy decoding is the simplest deterministic decoding strategy: at each step it picks the highest-probability token as the next output, appends it to the generated sequence, and continues until the EOS token or a maximum length is reached.

#### 1. How It Works

1. Feed the prompt; the model outputs a probability distribution over the next token.
2. Take the argmax as this step's output.
3. Append the chosen token and feed the extended sequence back in, looping until termination.

#### 2. Characteristics

- Determinism: identical inputs always produce identical outputs — reproducible, easy to debug and regression-test.
- Local optimum ≠ global optimum: considering only the current step can lead to repetition loops (the "looping parrot" failure) or miss higher-probability overall sequences.
- Poor diversity: no randomness, so stylistic diversity cannot be tuned.

#### 3. Comparison with Other Strategies

- Temperature / top-k / top-p sampling: controlled randomness trading diversity against quality — the mainstream for conversational and creative tasks.
- Beam search: keeps multiple candidate paths to find higher-probability sequences; suits translation and other tasks with a clear correct answer, but tends toward bland, repetitive text in open-ended generation.
- Practical choices: greedy or low-temperature sampling for determinism-sensitive tasks (code generation, math); top-p sampling for open dialogue and writing.

</details>

**3. Why Do Cross-Lingual Attention Mechanisms Usually Bring Higher Computational Complexity?**

<details>
<summary>💡 Show Answer</summary>

Monolingual attention only models relations among tokens within one language; cross-lingual attention must additionally model interactions "between languages", which raises complexity:

#### 1. Sequence Length Growth

Cross-lingual scenarios (multilingual translation, multilingual QA, cross-lingual retrieval) often concatenate multilingual inputs into one jointly encoded sequence. Attention is O(n²) in the total length n; concatenating two languages roughly doubles n, quadrupling attention computation.

#### 2. Extra Overhead from Interaction Modeling

- Shared encoder: the attention matrix over the concatenated sequence naturally covers cross-lingual interactions, at the cost of O((n₁+n₂)²) growth;
- Language-pair-specific components: early multilingual NMT kept separate attention/alignment modules per language pair, so compute and parameters grow with the number of pairs — O(n²) pairs for n languages in principle.

#### 3. Longer Effective Dependency Range

Cross-lingual alignment (translation word alignment, cross-lingual coreference) spans longer "semantic distances"; attention cannot exploit locality as it does within a single language, so both compute and memory costs are higher.

#### 4. Common Optimizations

These costs motivated: multilingual shared encoders with language-identifier tokens (avoiding per-pair modeling), IO-aware attention such as FlashAttention, and length control/chunking strategies for cross-lingual inputs.

</details>

**4. What Is MAP (Mean Average Precision) and How Is It Derived from AP?**

<details>
<summary>💡 Show Answer</summary>

AP (Average Precision) measures ranking quality for a single query; MAP is the mean of AP over a set of queries.

#### 1. Per-Query AP

For one query, walk the returned ranking; each time a relevant document is encountered, record the Precision@K up to that position; AP is the average of these precision values over all relevant-document positions.

- Intuition: it rewards both "finding it" (recall) and "ranking it high" (ranking quality) — the earlier the relevant documents appear, the higher the AP.
- Example: over 10 results with relevant documents at ranks 1 and 3, AP = (1/1 + 2/3) / 2 ≈ 0.83.

#### 2. From AP to MAP

MAP = compute AP for each query in the set, then take the arithmetic mean over queries — literally the "mean of average precisions".

#### 3. Characteristics and Usage

- Unlike Recall@K, which only checks whether relevant items were retrieved at all, MAP is position-sensitive and suits ranking-quality evaluation;
- Unlike MRR (which only looks at the first relevant result's position), MAP aggregates all relevant positions;
- In RAG evaluation it is typically used together with Recall@K (recall floor) and nDCG (graded relevance).

</details>

**5. In LLM-Based Agent Planning, What Are the 'External Guidance' and 'Internal Drive' Uses of Reinforcement Learning, and How Do Their System Roles Differ?**

<details>
<summary>💡 Show Answer</summary>

The core difference is whether RL directly optimizes the LLM itself:

#### 1. External Guidance: RL Trains the Decision-Support Component

- RL trains an evaluation function / value model / heuristic that guides classical search algorithms (e.g., Monte Carlo Tree Search).
- System roles: the LLM generates candidate actions; the RL-trained evaluator judges which action or branch looks most promising, steering the search.
- Characteristics: the LLM's parameters stay frozen; planning capability lives in the "model + search framework" system. Flexible and interpretable (search paths can be traced back), but the system is complex and inference-time compute is heavy.

#### 2. Internal Drive: RL Directly Optimizes the LLM Policy

- Treat the LLM as the policy network and optimize it end-to-end (RLHF / agentic RL): the agent explores through environment interaction, and reward signals update the model parameters directly.
- System roles: planning capability is internalized into the weights; at inference the model no longer relies on an external evaluator and directly produces better plans.
- Characteristics: simple deployment (a single model), low inference overhead; but reward design, reward noise, and training stability become critical.

#### 3. Trend: Fusion of Both

A common pattern is to use external guidance (MCTS + a value model) to generate high-quality trajectories first, then train with internal-drive methods (GRPO/PPO) — distilling "search" into the "policy" to combine the quality and deployment advantages of both.

</details>

**6. Hallucinations Persist After Switching the Same RAG System to GPT-4 — So the Problem Is Not Model Capability. Where Is It?**

<details>
<summary>💡 Show Answer</summary>

This shows the main source of hallucination is not "the model isn't smart enough" but the inputs and constraints the system provides. Root causes, in troubleshooting order:

#### 1. Retrieval Never Delivered the Evidence (Most Common)

- The model got stronger, but retrieval stayed the same: relevant content was never recalled (poor chunking, embedding mismatched with the domain, weak query rewriting), so the model answers from parametric knowledge — hallucination is the inevitable result of having no material to work with.
- Verification: manually place the document containing the standard answer into the context and ask again; if the hallucination disappears, the problem is in retrieval.

#### 2. The Evidence Is in the Context but Not Used Well

- Long context, poorly positioned key passages, or conflicting multi-document content make the model pick wrong sources — strong models suffer from "lost in the middle" too;
- Missing generation constraints: the system prompt never demands "answer only from the given material; say you're unsure when it's absent", so the model naturally "fills in".

#### 3. The Task or Corpus Itself

- The knowledge simply isn't covered by the corpus: any model will err; what's needed is refusal/handoff, not a model swap;
- Misaligned evaluation: counting "things not in the knowledge base" as hallucination samples — the eval set is the problem.

#### 4. Conclusion and Fixes

Switching models only raises the ceiling of "using the given context". The main battleground for hallucination control is retrieval quality (chunking, embeddings, reranking), evidence constraints (citations, answer-only-from-material), refusal, and post-generation verification (check that citations actually support the conclusion). Fix the inputs first, then the model.

</details>

**7. In Agent CLIs Like Claude Code, What Is the Difference Between /compact and /clear, and When Is Each Appropriate?**

<details>
<summary>💡 Show Answer</summary>

Both are context-management commands in Agent CLIs, but with opposite purposes:

#### 1. /clear — Discard Everything

- Wipes the conversation history; the context returns to its initial state.
- Use when: switching to a completely unrelated task whose history has no value for the new one.
- Cost: all accumulated context (files read, decisions made, agreements reached) is lost; the new task starts from a fresh load.

#### 2. /compact — Compress and Continue

- Compresses the history into a summary and continues the session: frees most tokens while keeping essentials like task goals, key decisions, and important file paths.
- Use when: continuing the same long task but the context is nearly full (approaching the window limit, responses slowing down).
- Cost: compression is lossy — details (specific code lines, intermediate conclusions) may be dropped; post-compact degradation is common because the model relies only on the summary.

#### 3. Choosing Between Them

- Unrelated task → /clear: clean, no information-loss risk (the old context was useless anyway).
- Same task, tight context → /compact: trade summary loss for task continuity.
- The more engineered approach is proactive management: persist important state to files or a TODO list so compaction or clearing is never fatal, and record long-lived conventions in a project config file (e.g., CLAUDE.md) instead of relying on conversational memory.

</details>

**8. How Can Address Extraction with Structured Output Be Implemented, and What Are the Options and Trade-offs?**

<details>
<summary>💡 Show Answer</summary>

Extracting addresses from text into structured output (JSON) typically involves three layers:

#### 1. LLM + Structured-Output Constraints (Current Mainstream)

- Zero/few-shot extraction with constrained decoding to guarantee valid output: OpenAI structured outputs / function calling generate against a JSON Schema; local inference uses grammar constraints (outlines, llama.cpp grammar, etc.).
- Schema design: standard fields (province/city/district/street/number) plus confidence and source-text positions for verification.
- Pros: strong generalization — handles colloquialisms, typos, non-standard formats. Cons: latency and cost, fields can still be mismatched, so a validation layer is required.

#### 2. Fine-Tuned Small Models / Dedicated Extraction Models

- Annotate address-parsing data and fine-tune a small model (or use UIE-style extraction models): low latency and cost, suitable for high throughput.
- Address parsing is "fixed-format, closed-vocabulary"; a small model plus an administrative-division dictionary post-process reaches high accuracy.

#### 3. Rules and Dictionaries (Still Necessary)

- Division dictionaries + regex for first-pass parsing and validation; normalize/correct against official division tables or map-service APIs.
- As a validation layer for the LLM route: model-emitted province/city/district must hit the dictionary, else degrade, retry, or escalate to humans.

#### 4. Engineering Points

- Reliability comes from three layers — constrained decoding, output validation, retry on failure — not from prompt wording alone.
- Metrics: field-level accuracy (province/city/district/number separately), resolvable-address rate (maps to a standard division), and an edge-case suite (rare regions, division renaming, community + building-number formats).

</details>

**9. In Parent-Child Chunking, When a Table Spans Two Pages, How Do You Confirm a Second-Level Heading Belongs to the First-Level Heading on the Previous Page?**

<details>
<summary>💡 Show Answer</summary>

In parent-child chunking, child chunks serve retrieval and parent chunks feed generation. Cross-page tables are the classic failure case: the physical page boundary breaks the document's logical structure.

#### 1. Why It Goes Wrong

- A table gets split across pages: each half is semantically incomplete, and hitting one half returns a parent chunk containing only the broken half;
- A second-level heading happens to cross pages (orphan heading at page end, or continued heading at page top): attributing it to "the nearest first-level heading above on the current page" attaches it to the wrong parent.

#### 2. Correct Approach: Logical Structure First, Physical Splitting Second

- Extract heading hierarchy from PDF parsing (font size/style features, outline bookmarks), build the logical document tree first, then chunk — heading attribution follows the logical tree, not the page layout;
- Use layout heuristics to detect page-spanning continuation: a heading at the bottom of a page followed by body text/table at the top of the next page → treat as a continued heading and attach it to the section it logically belongs to;
- Treat tables as atomic units where possible: detect table boundaries (lines crossing pages, repeated headers); either merge the whole table into one parent chunk, or split by "repeated header + row boundaries" into semantically complete row-group child chunks, with the parent attached to the section containing the table.

#### 3. Engineering Validation

- Build an annotated document set with cross-page tables and check three things: tables not cut into broken fragments, second-level headings attached to the correct parent, and full-table parents returned when a table half is hit;
- Track the bad-chunk ratio (semantically incomplete chunk fraction) as a regression metric for the parsing pipeline.

</details>

**10. How Does RAG Integrate with an Existing Machine Learning Pipeline?**

<details>
<summary>💡 Show Answer</summary>

RAG is not an isolated component; integrating it with an existing ML pipeline (data pipelines, training/evaluation systems, service orchestration) has these main touchpoints:

#### 1. Data-Layer Integration

- Document ingestion: plug parsing, chunking, and embedding into existing ETL scheduling (e.g., Airflow) alongside the warehouse; store raw documents, chunks, vectors, and metadata (version, timestamp, permissions) together;
- Feature reuse: the vector index doubles as part of the feature store so retrieval/ranking models reuse the same embeddings instead of computing separate ones.

#### 2. Training- and Evaluation-Layer Integration

- Retrieval-quality regression in CI: on index updates or embedding-model upgrades, automatically run recall@k / MRR on a labeled query set so upgrades cannot silently break production quality;
- Feedback loops: user feedback (likes, corrections, manual labels) flows back into eval sets and fine-tuning data, connected to the existing MLOps evaluation system.

#### 3. Serving- and Orchestration-Layer Integration

- Register the RAG chain (retrieve → rerank → generate) as a pipeline node reusing existing monitoring, rate limiting, and canary release mechanisms;
- Caching and consistency: query vectors and retrieval results join the existing cache system; after document updates, verify index-versus-serving consistency.

#### 4. Key Caveats

- Permissions and governance: RAG makes unstructured data searchable — document-level ACL filtering must take effect at the retrieval layer, not only in the application layer;
- Latency budget: retrieval adds latency; account for it separately in pipeline SLAs;
- Version coupling: manage embedding model, index structure, and chunking-strategy versions together to avoid "model upgraded, index not rebuilt" mismatches.

</details>

