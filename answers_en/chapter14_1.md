# 14.1 Mixed Practical Questions — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. What Is the Role of Attention Weights in Self-Attention?**

<details>
<summary>💡 Show Answer</summary>

Attention weights are obtained by scaling the dot products between Queries and Keys and normalizing them with softmax (softmax(QKᵀ/√d_k)), then used to compute a weighted sum of Values. They determine, for each token, how much each position in the sequence contributes to its new representation.

#### 1. Dynamic Weighted Aggregation

Attention weights act as the weighting coefficients over each position's Value: the larger the weight, the larger that position's contribution. Unlike the fixed-parameter aggregation of CNNs/RNNs, attention performs content-based dynamic routing — the weights are fully determined by the input itself.

#### 2. Direct Long-Range Dependencies

Any two positions can be related in a single step (O(1) path length), which mitigates the long-distance information decay of RNNs and allows the model to capture long-range relations such as coreference and modification.

#### 3. Division of Labor Across Heads

Multi-head attention lets different heads learn different attention patterns in different subspaces (syntactic dependencies, positional proximity, semantic topics), and their outputs are concatenated and fused for a more expressive representation.

#### 4. Limited Interpretability

Attention heatmaps are often used to inspect "where the model is looking", but weights only reflect correlation, not strict causal contribution — be cautious when using them for attribution.

</details>

**2. What Is the Difference Between the Value Model (Critic) and the Reward Model in PPO?**

<details>
<summary>💡 Show Answer</summary>

They have distinct responsibilities and must not be confused:

#### 1. Reward Model

Trained from human preference data (ranked pairs of two responses to the same prompt), it takes a prompt + response and outputs a scalar score measuring "how good this response is". It is a proxy signal for the alignment objective (human preference) and is usually frozen after training, serving purely as a scorer.

#### 2. Value Model (Critic)

It does not provide rewards. It learns to predict the expected cumulative return V(s) from the current state (the dialogue prefix). It is updated in sync with the policy and serves as a dynamic baseline in advantage estimation (e.g., with GAE), calibrating the raw reward signal.

#### 3. How They Work Together

The advantage can be roughly understood as reward − V(s): the value model de-means the reward so that only the beyond-expectation part drives optimization, which significantly reduces gradient variance and improves training stability. Without a critic, one can only use the average return of whole trajectories as a baseline, which has high variance and low sample efficiency.

Notably, GRPO replaces the learned value model with the average reward over a group of sampled responses to the same prompt, eliminating the critic's parameters and training overhead — a modern evolution of this division of labor.

</details>

**3. If the Reward Signal Is Subjective, Is GRPO Still Applicable?**

<details>
<summary>💡 Show Answer</summary>

Largely yes, provided certain conditions hold and the noise is controlled. The core mechanism of GRPO is: sample a group of responses for the same prompt and derive each response's advantage by normalizing rewards with the group mean and standard deviation. The only requirement on the reward is that it is comparable and scorable — it does not need to come from verifiable rules.

#### 1. Where It Still Works

For subjective tasks (writing, dialogue quality, style preference), rewards typically come from a reward model. As long as the RM produces distinguishable scores across the responses of one prompt, the group-relative comparison works. Group normalization also naturally cancels the RM's systematic scoring bias (e.g., favoring longer or more polite answers), giving some robustness to subjective noise.

#### 2. Risks to Control

- RM scoring noise flows directly into the advantage: discrimination errors can reinforce spurious behaviors that please the RM (reward hacking). Mitigations: larger group size, pairwise comparisons instead of absolute scores, and periodically iterating RM updates with the policy.
- If the reward distribution is too flat (all responses in a group score similarly), the normalized advantage approaches noise; design more discriminative scoring dimensions (rubrics, multi-dimension scoring).

#### 3. When to Switch Methods

If even the relative quality of responses cannot be judged consistently (no stable preference structure), neither GRPO nor an RM route is reliable. Consider DPO-style direct preference optimization (pairwise preference data without an explicit reward model), or decompose the subjective goal into verifiable proxy metrics before training.

</details>

**4. In Multi-Turn SFT Data, What Does Setting a Whole Turn's Labels to -100 Mean? Does It Decide Whose Speech the Model Learns?**

<details>
<summary>💡 Show Answer</summary>

-100 is the default `ignore_index` of PyTorch's `CrossEntropyLoss`: those positions are skipped in the loss — they contribute neither loss nor gradient.

A multi-turn SFT sample contains the system prompt plus several (user, assistant) turns. Training typically sets the labels of the system prompt, user turns, and other non-assistant content to -100, computing loss only on the assistant response tokens:

#### 1. Learn Only from Assistant Responses

The gradient comes entirely from assistant tokens: the model learns "how to answer", not "how to ask". In that sense it does decide whose speech the model learns — only the assistant's.

#### 2. Avoid Imitating the User

Without masking user turns, predicting the user's questions becomes part of the objective, and the model may learn to parrot the user or ask questions back — a common "talking over you" failure mode.

#### 3. Reduce Noise and Focus the Gradient

The system prompt and past turns are unrelated to the response behavior being learned; including them in the loss only dilutes the effective gradient.

Note that masking affects only the loss, not the forward pass — user-turn content still serves as context for attention. -100 is just the default convention and can be replaced by another ignore_index; mainstream frameworks (TRL, LLaMA-Factory, etc.) apply this masking automatically.

</details>

**5. What Is the Core Structural Difference Between ParallelAdapter and HoulsbyAdapter?**

<details>
<summary>💡 Show Answer</summary>

They are two connection topologies for Adapter Tuning; the core difference is how the Adapter connects to the Transformer layer: serial insertion vs. parallel bypass.

#### 1. HoulsbyAdapter: Serial Insertion

The Adapter is inserted into the Transformer's data flow — typically after the attention and FFN outputs (after LayerNorm); the output of the previous module passes through the Adapter before reaching the next one, forming a "Layer N → Adapter → Layer N+1" serial chain. The original paper inserts two Adapters per Transformer layer.

#### 2. ParallelAdapter: Parallel Bypass

The Adapter does not interrupt the main path. It runs in parallel with the Transformer layer (or its FFN): the same input flows through both the original layer and the Adapter branch, and the two outputs are summed (or fused) before passing to the next layer.

#### 3. Practical Implications

- **Inference latency**: serial adds one sequential computation on the critical path; the parallel branch can in principle execute concurrently with the main path, adding less latency.
- **Training stability and capacity**: the parallel design keeps the residual path intact and trains more stably; serial Adapters can outperform at equal parameter counts, so empirical validation matters.
- **Design lineage**: the "bypass + output fusion" idea later carried into LoRA (a low-rank branch parallel to the attention weight matrices) — different implementations of the same philosophy.

</details>

**6. What Techniques Did Enterprise Knowledge Retrieval Rely on Before RAG Became Prevalent, and What Key Capabilities Does RAG Add Over Traditional Retrieval?**

<details>
<summary>💡 Show Answer</summary>

Before RAG, knowledge retrieval/Q&A mainly relied on the following approaches:

#### 1. Keyword Retrieval

Inverted-index systems based on TF-IDF and BM25 (Lucene, Elasticsearch, Solr), ranking by literal matching and term statistics — the mainstream for search engines and enterprise search.

#### 2. Structured and Catalog Retrieval

Manually curated knowledge bases, FAQ pairs, and document trees plus full-text indexes; early customer-service systems commonly used "category navigation + keyword hit" two-tier structures.

#### 3. Early Semantic Retrieval

Word2Vec/GloVe embeddings or Siamese networks such as DSSM for query-document matching, with limited semantic generalization beyond word-level synonymy.

#### 4. Rule-Based and Template QA

Task-oriented dialogue systems with intent detection, slot filling, and manually authored answer templates; coverage limited by preconfigured rules.

#### 5. Key Capabilities RAG Adds

- **Deep semantic matching**: vector retrieval matches queries and documents that "differ literally but agree semantically", easing recall problems with paraphrases and colloquial phrasing.
- **Generative answers**: traditional retrieval can only return document lists; RAG uses an LLM to synthesize across documents and produce cited natural-language answers directly.
- **Lower knowledge-maintenance cost**: no more manual synonym tables or FAQ pairs — knowledge enters the index as raw documents, dramatically reducing long-tail coverage cost.
- **Complex queries**: with agentic retrieval, multi-hop, comparison, and aggregation questions become tractable.

In practice, mature systems combine "BM25 + vector" hybrid retrieval, pairing traditional exact-term matching with semantic retrieval.

</details>

**7. Why Is Index Effectiveness So Critical to a RAG System?**

<details>
<summary>💡 Show Answer</summary>

The ceiling of RAG answer quality is set by retrieval, and the upstream of retrieval is the index (chunking, embedding, index structure). When the index fails, no reranker or generator can "recover" knowledge that was never retrieved.

#### 1. Chunking Determines Recall Granularity

Chunks that are too small lose context; too large dilute relevance and crowd the context window. Cutting across tables, code, or paragraphs breaks semantic integrity and produces fragmented "bad chunks".

#### 2. Embeddings Set the Semantic Matching Ceiling

If the embedding model does not match the domain (or is not domain-tuned), semantically related query-document pairs sit far apart in vector space, directly lowering recall@k — a defect that cannot be repaired at retrieval time.

#### 3. Index Structure Balances Efficiency and Recall

ANN structures (HNSW, IVF-PQ) and their parameters trade recall against latency; without incremental updates, the index goes stale and mixed versions pollute results.

#### 4. Defects Amplify Downstream

Every index-stage flaw propagates: missed retrieval → nothing for the reranker to work with → the LLM answers from parametric knowledge alone → rising hallucination risk. Upstream defects cannot be fixed downstream — that is why index effectiveness is a first-class metric.

Engineering validation: measure recall@k / MRR on a labeled query set, track the bad-chunk ratio (semantically incomplete slices), retrieval latency, and index update lag, and monitor index quality as part of routine RAG system observability.

</details>

**8. What Are the Core Differences Between Deep Research Systems and Traditional RAG?**

<details>
<summary>💡 Show Answer</summary>

Traditional RAG is a single-pass "retrieve-then-read" pipeline: query rewriting → one-shot retrieval → stuffing chunks into context → generating an answer. Deep Research turns the LLM into an autonomous research executor; the core differences span five dimensions:

#### 1. Task Planning

Deep Research first decomposes the open-ended question into sub-questions and forms a multi-step research plan before executing; traditional RAG does no planning — one retrieval decides the outcome.

#### 2. Iterative Retrieval

New queries are generated dynamically from intermediate results — knowledge gaps trigger additional retrieval, forming a multi-round loop of "retrieve → read → reflect → retrieve again"; traditional RAG retrieves once (at most with one rewrite).

#### 3. Reasoning and Synthesis

Intermediate results trigger judgments: is the evidence sufficient, are sources credible, should the angle change? The final output is a long cross-source analytical report, not a direct answer over a single context.

#### 4. Tools and Execution

It can invoke search APIs, web browsing, and code execution for data gathering and verification; traditional RAG typically queries a fixed corpus only.

#### 5. Time and Cost Budget

A single task may run for minutes to tens of minutes and consume heavy tokens — trading cost for depth; traditional RAG targets second-level responses. They are complementary rather than substitutable: online Q&A uses RAG, open-ended deep investigation uses Deep Research.

</details>

**9. What Neural Network Techniques Has NL2SQL Introduced to Overcome the Limitations of Rule-Based Methods?**

<details>
<summary>💡 Show Answer</summary>

Rule-based methods (grammar templates + synonym mapping + slot filling) cannot cover the diversity of natural language or complex schema combinations. The introduction of neural networks into NL2SQL went roughly through three stages:

#### 1. Seq2Seq Generation

NL2SQL was cast as a text-to-text translation task, with LSTM/Transformer encoder-decoders directly generating SQL sequences (e.g., Seq2SQL), later carried on by unified generation frameworks such as BART and T5.

#### 2. Pretrained Language Models + Structured Decoding

BERT/RoBERTa encode the question and schema; specialized decoders use pointing mechanisms and intermediate representations (Sketch; e.g., SQLNet, IRNet), significantly improving schema linking and nested-query capability (subqueries, nested aggregation) and driving rapid progress on benchmarks like Spider.

#### 3. Graph Neural Networks (GNN)

The database schema (tables, columns, foreign keys) is modeled as a graph; GNNs learn relational representations of schema elements, improving multi-table JOINs and column disambiguation.

#### 4. The LLM Era

LLMs generate SQL directly via in-context learning with few-shot examples, schema linking, and fine-tuning, combined with execution-guided decoding (verifying execution results and iteratively rewriting), which is now the mainstream route — methods like DIN-SQL and DAIL-SQL reach SOTA on Spider.

</details>

**10. What Problems Does a 2000-Line SKILL.md Cause for an Agent, and How Should Content Be Split and the Split Validated?**

<details>
<summary>💡 Show Answer</summary>

The Skills mechanism relies on progressive disclosure: once triggered, the SKILL.md content is loaded into the model's context. A single 2000-line SKILL.md causes three classes of problems:

#### 1. Uncontrolled Context Cost

Thousands of lines (tens of thousands of tokens) occupy the context permanently, crowding out the task's working memory; in long sessions it accelerates context compaction, and critical instructions may themselves be compacted away.

#### 2. Instruction Dilution and Execution Degradation

Lower instruction density forces the model to "fish" key rules out of large text blocks, reducing compliance and tool-selection accuracy; irrelevant content also causes mis-triggering — applying the Skill's rules in unrelated scenarios.

#### 3. Maintenance Difficulty

Body, reference docs, and scripts mixed together make it hard to distinguish "must execute every time" constraints from "reference only" material; a small change requires reviewing the whole file.

#### 4. Split Design (by Loading Layer)

- **SKILL.md body**: keep only the frontmatter (name and description decide triggering), the core workflow, and hard constraints — within a few hundred lines.
- **Reference files**: detailed API docs, field dictionaries, and example libraries go to references/*.md, linked and read on demand.
- **Scripts**: deterministic logic (format conversion, validation, call wrappers) becomes scripts/, replacing token consumption with execution and gaining testable behavior.

#### 5. Validating the Split

- **Trigger rate**: build golden task sets of should-trigger/should-not-trigger cases and measure description hit rate; it must not degrade after the split.
- **Context cost**: compare per-task token consumption and resident context size before and after.
- **Task success rate**: run end-to-end comparisons on the same eval set, with ablations (body only / body + references / single full file) to confirm no key information was lost in the split.

</details>

