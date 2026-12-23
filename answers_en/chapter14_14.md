# 14.14 Mixed Practical Questions 2026-12-23 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. In LLM Applications, How Do You Tier Between Small and Large Models, and How Does Escalation Work When a Small Model Can't Handle a Task?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Tiering: By Task Complexity and Failure Cost

- **Small tier** (7B-class local models / lightweight APIs): intent classification, format extraction, templated answers, simple rewriting — clear task structure, errors catchable downstream;
- **Mid tier**: multi-constraint generation, moderately complex reasoning, tool-call orchestration;
- **Large tier** (SOTA APIs): complex reasoning, long-document synthesis, drafting high-value/irreversible decisions.

Tier by **failure cost × task complexity**, not by "newest is best".

#### 2. Escalation Triggers (Four Common Mechanisms)

- **Confidence routing**: the small model's output carries a confidence score (self-rated, calibrated, or rule-scored); below threshold → escalate and redo;
- **Task-type tagging**: a router assigns tiers by task features directly (simple queries to small models; tasks tagged "deep analysis" to large);
- **Quality-gate escalation**: the small model's answer passes a quality check first (rules or a judge model); failure → escalate and regenerate — the same pattern as the banked retrieval quality gate;
- **Explicit user trigger**: a "deep thinking" toggle handing the choice to the user.

#### 3. Escalation Has a Cost — Do the Math

Escalation is not free: **switching models invalidates the cache and forces full recomputation** (see the banked model-switch cost question), and the large model's unit price is higher. So:

- Escalate at **task boundaries** (after a subtask completes), not mid-session;
- The context handed up should be **lean** (the small model's conclusion + essential material, not the whole process);
- The escalation rate is a first-class metric — a persistently high rate means the boundary is miscalibrated (too many tasks misjudged as easy).

#### 4. Engineering Shape

An independent **router component** owns tiering: selecting tiers by task features + historical statistics, continuously calibrating the boundary from escalation/success rates. The target reads "80% of traffic on small models, 95% of task quality unchanged" — tuning that ratio is the entire value of a tiering system.

</details>

**2. Design a RAG QA System from Scratch: 5,000 Documents in the Knowledge Base and Multi-Turn Conversation Support. How Do You Design It?**

<details>
<summary>💡 Show Answer</summary>

#### 1. First, Judge the Scale and Requirements

5,000 documents is **small-to-medium scale** — a single vector index suffices; no sharding or multi-store architecture needed. The design focus lands on **data quality, multi-turn management, and evaluation**, not oversized retrieval infrastructure.

#### 2. Data Layer (Offline Pipeline)

- **ETL cleaning**: multi-format parsing (OCR fallback), dedup (exact + MinHash), body extraction, explicit failure recording (see the banked ETL question);
- **Structure-aware chunking**: cut by heading hierarchy, 512-token chunks with 10–15% overlap, tables/code by structure (see the banked chunking question);
- **Dual indexes**: vector (semantic) + BM25 (exact-term) — the foundation for hybrid retrieval;
- **Metadata travels with the data**: source, time, department/permission ACL, version — permission filtering must work at the retrieval layer.

#### 3. Retrieval Layer (Online)

- **Hybrid retrieval**: vector + BM25 each recall top-50 → RRF fusion → rerank down to top-5 (see the banked hybrid/RRF questions);
- **Multi-turn query rewriting**: in conversation, users say "what about it?" — first run **coreference resolution and question rewriting** (a small model rewrites the colloquial follow-up into a standalone complete query using dialogue history), then retrieve. This is the biggest difference between multi-turn and single-turn RAG;
- **Retrieval quality gate**: low rerank scores → trigger rewrite-and-re-retrieve or refusal (see the banked retrieval-failure behavior question).

#### 4. Generation Layer and Multi-Turn Management

- **Generation constraints**: answer only from retrieved material, annotate citations, refuse explicitly without evidence;
- **Dialogue history management**: rolling summaries (compress old turns) + last K turns verbatim — long multi-turn conversations don't blow the window;
- **Cross-turn memory**: user preferences and project facts into lightweight long-term memory — at this scale, no heavy memory system is needed.

#### 5. Evaluation and Iteration Order

- Stratified eval set: by document type / question type / multi-turn scenario;
- **Iteration order**: baseline first (fixed chunking + pure vector + single turn) → attribute badcases (which layer lost the evidence) → add hybrid retrieval, then rerank, then query rewriting — regression eval after each addition;
- Ops: incremental index updates on document changes, monitoring citation hit rate and refusal rate.

</details>

**3. What Are the Common Methods of Fine-Tuning and Quantization, and How Do You Choose for Local Deployment?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Fine-Tuning Method Spectrum

- **Full-parameter SFT**: highest effect ceiling, highest memory and data requirements;
- **PEFT (parameter-efficient)**:
  - LoRA/QLoRA: low-rank bypass (QLoRA = 4-bit quantized base + LoRA — 7B–70B trainable on consumer GPUs);
  - Prefix/Prompt tuning, Adapters: lighter but slightly lower ceiling;
- **Route distinction**: continued pretraining (domain knowledge into weights) vs instruction SFT (teaching behavior and format) — different goals, entirely different data construction.

#### 2. The Quantization Method Spectrum

- **Post-training quantization (PTQ)**:
  - GPTQ: weight quantization (common for GPU inference);
  - AWQ: activation-aware weighting protecting important channels;
  - SmoothQuant: migrates activation quantization difficulty into weights (W8A8);
  - GGUF/llama.cpp: edge/CPU inference ecosystem;
- **Quantization-aware training (QAT)**: simulate quantization during training — higher accuracy, higher cost;
- **Granularity**: INT8 / INT4 / NF4 (QLoRA base), mixed precision (sensitive layers stay high-precision — see the banked mixed-precision question).

#### 3. Local Deployment Selection (by Scenario)

- **Inference only**:
  - GPU high-concurrency serving → vLLM / SGLang with AWQ/GPTQ INT4-INT8;
  - CPU/edge → llama.cpp with GGUF Q4;
- **Training needed**:
  - Consumer/single GPU → QLoRA training, then quantize for deployment;
  - Multi-GPU → LoRA or full-parameter (within budget);
- **Rough memory budget**: model weights (quantized) + KV cache (context length × concurrency) + activation headroom — KV cache is the invisible bulk in long-context scenarios.

#### 4. The Decision Tree

1. Training needed? No → pick an inference engine + quantization tier directly;
2. Memory budget? → caps model size and quantization tier (accuracy acceptance is the red line; quantized models must pass eval);
3. Latency/throughput? → high concurrency chooses vLLM-class engines (PagedAttention + continuous batching);
4. Regression eval after quantization is mandatory — if the accuracy loss is unacceptable, step back up to a higher-precision tier.

</details>

**4. How Do You Detect an Agent's Ineffective Loops? max_steps=8 with Stop-on-Exceed Is Set — Is That Enough? Eight Consecutive Tool Observations All Say ok While the Text Changes — Did the Trajectory Actually Fail?**

<details>
<summary>💡 Show Answer</summary>

#### 1. max_steps Is a Backstop, Not Loop Detection

The step cap handles worst-case damage control (stop the money burn) — it **cannot detect ineffective loops**, which can consume the entire budget within the step limit:

- The model repeatedly calls the same tool with slightly varied wording (parameters differ just enough to dodge exact-match checks);
- The tool returns "ok" every time (the calls succeed; nothing gets done);
- Superficially: every string differs and every step succeeds. Substantively: **no state change at all** — "the string changes, the state doesn't" is the signature of this pseudo-activity.

Judged by "never hit max_steps", this trajectory records as a success — **in reality the whole trajectory failed** (the task goal advanced zero).

#### 2. The Right Criterion: State-Change Detection, Not Step Counting

- **Environment-state fingerprints**: after each tool call, fingerprint "world state" (hashes of relevant DB records, file contents, external system state) — N consecutive identical fingerprints → ineffective loop;
- **Semantic dedup of requests**: normalize tool-call arguments (sorting, synonym unification) and compare similarity — argument variants with identical semantics count as repeats;
- **Goal-progress measurement**: against the task's key artifacts (new conclusions, evidence, files) — many steps without new artifacts → stagnation;
- Distinguish "legitimate retries" from "ineffective loops": backoff retries waiting for external recovery are legitimate; repeated actions carrying no new information are the loop.

#### 3. Handling a Detected Loop

- **Inject a reflection prompt**: tell the model "you've repeated similar operations N times with no state change" — give it one chance to self-correct;
- **Still looping → terminate and escalate**: end with completed parts plus a description of the loop pattern, rather than letting max_steps expire naturally;
- Feed loop patterns into the eval set (which tasks, which tools tend to loop) — input for improvement.

#### 4. Relation to Existing Mechanisms

max_steps is the **backstop cap** (mandatory, prevents money burn); loop detection is the **quality guard** (prevents pseudo-activity) — complementary, not substitutes; together with the banked acceptance question (result verification over report-trusting) they close the loop on trajectory-level failure determination.

</details>

**5. The Agent Was Supposed to Look Up an Order but Answered Directly Without Calling the Query Tool — In What Order Do You Investigate, and What Do You Fix First?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Phenomenon and the Harm

At the moment a tool call was required, the model skipped the tool and answered from parametric knowledge — for order queries that means the answer is fabricated (no real data exists without the lookup). Investigate in order of cost (low to high) and likelihood (high to low):

#### 2. The Investigation Order

- **Step 1: Does the model know the tool exists?**
  - Was the tool registered in this request's tool list (missing session config is a common cause)?
  - Is the tool description clear? The model decides purely from descriptions — a vague "query_order" makes the model think it "already knows";
- **Step 2: Does the prompt mandate tool use?**
  - Does the system prompt state the rule: "order-related questions MUST call the order query tool first; answering from memory is forbidden"?
  - Are there few-shot demonstrations of the correct path (order question → call the tool first)?
- **Step 3: Is the decision boundary explicit?**
  - The model may judge "I know the order number / I remember" and skip — the explicit rule must be: order data always comes from tool returns; model memory is untrusted;
- **Step 4: Config and framework layer**
  - function-calling config (is tool_choice set to "none", or is "auto" failing?), message-sequence validity (malformed historical tool results teach the model to avoid tools);
  - Overly complex tool schemas (too many vague parameters) make the model prefer bypassing;
- **Step 5: Model capability**
  - If all the above are fine and it still skips frequently → switch to a stronger model, or fine-tune/reinforce the "must use tools" behavior.

#### 3. Recurrence Prevention (More Important Than One Correct Fix)

- **Forced validation**: order-type requests must contain the matching tool_call in the response; missing → auto-retry with tool_choice="required" (or inject a corrective hint);
- **Eval cases**: build a "must-call-tool" test set; after any prompt/model change, regress — such questions must show tool calls;
- This question is the focused expansion of the "should-have-called-but-didn't" bucket in the banked failure-analysis question.

</details>

**6. When Combining Textual Inversion with LoRA, Where Is LoRA Introduced and What Is Its Role?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Division of Labor Between Two Lightweight Customization Methods

- **Textual Inversion**: trains only the **embedding vector** of a new token to represent a new concept (e.g., your pet) — minimal parameters (one token's dimensions), but limited expressiveness: a single embedding can't carry a complex concept's full visual features;
- **LoRA**: injects low-rank bypasses into model weights — here into the **cross-attention layers** (where the UNet's "image attends to text" happens), fine-tuned via low-rank decomposition.

#### 2. How They Combine and Each One's Role

- **The TI token = the concept's anchor**: when the token appears in a prompt, the model knows "this refers to that new concept" — providing concept anchoring and a way to reference it;
- **LoRA = the capacity**: training only the token embedding can't carry a complex concept's appearance details (textures, poses, style variations); LoRA in cross-attention supplies the model's ability to actually **render** the concept;
- Combined: the prompt references the concept via the TI token, and LoRA provides rendering — quality and concept fidelity significantly exceed TI alone.

#### 3. The Parameter-Efficiency Ledger

Compared with full fine-tuning (hundreds of millions of UNet parameters), TI + LoRA trains only a tiny fraction — near-full-fine-tune concept adaptation while staying parameter-efficient; the LoRA weights and TI embedding are independent small files, distributable and stackable.

#### 4. The Text-to-Image Customization Spectrum (Positioning)

- Textual Inversion: lightest (one embedding), weakest expression;
- LoRA: the balance of cost and effect (most popular);
- DreamBooth: full or broad fine-tuning, highest fidelity but highest cost and overfitting risk;
- Practice often combines them (TI + LoRA, LoRA + ControlNet).

</details>

**7. Why Does NSA (Native Sparse Attention) Emphasize Hardware Alignment and Arithmetic-Intensity Balance in Its System Implementation?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Background: Theoretical Savings ≠ Actual Speedups

Many sparse attention methods report large FLOPs reductions in papers but don't run faster in deployment — the problem lives at the system layer:

- **Non-contiguous memory access**: token-granularity selective computation gathers scattered memory locations — extremely inefficient memory access;
- **Small, irregular kernels**: fragmented sparsity patterns prevent kernels from utilizing Tensor Core tile units efficiently;
- **Poor fusion potential**: irregular patterns can't fuse with standard operators, and overhead eats the theoretical gains.

Conclusion: **the compute saved by the algorithm is eaten entirely by system-layer inefficiency**.

#### 2. NSA's Hardware-Aligned Design

- **Blockwise sparsity**: selection and computation at block granularity — contiguous memory access, regular tile shapes matching Tensor Core compute patterns;
- **Three-branch attention**: compressed (coarse global summaries), selected (fine-grained block selection), sliding window (local recent) — fused via learned gates;
- **Memory access alignment**: GQA-compatible loading strategies, fewer HBM round trips;
- **Trainable (native)**: the sparsity pattern participates in pretraining — not a post-hoc inference approximation, but sparse behavior the model "natively learns".

#### 3. What Arithmetic-Intensity Balance Means

Arithmetic intensity = compute / memory traffic. Sparsification cuts compute; if memory-access patterns worsen at the same time, intensity drops and the GPU's compute units "starve" — ending up slower. NSA's block design keeps compute density in the Tensor Core's efficient regime, avoiding "less compute but even lower utilization".

#### 4. The Core Claim and the Lesson

**The standard for judging sparse attention is actual wall-clock speedup, not theoretical complexity.** This is a model case of algorithm-hardware co-design: the sparsity pattern is designed with hardware execution properties in mind from the start (block alignment, fusibility, trainability), rather than designing an algorithm first and optimizing the implementation later.

</details>

**8. In Vector Retrieval, What Role Does the nprobe Parameter Play in IVF Search, and How Should It Be Tuned?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Two-Stage IVF Search Flow

An IVF (inverted file) index pre-clusters the vector space into nlist clusters. At search time:

1. **Coarse filter**: compute distances between the query and all nlist centroids, selecting the **nprobe nearest clusters**;
2. **Fine search**: exact distance computation runs only over vectors inside those nprobe clusters.

nprobe decides "how many clusters get searched" — it is IVF's **core knob trading recall against latency**.

#### 2. The Trade-off

- **nprobe ↑**: more clusters visited → lower chance of missing true nearest neighbors → **recall/precision rises**; but more vectors scanned → **latency and cost rise**;
- **nprobe ↓**: faster, but true neighbors may sit in unvisited clusters → recall suffers;
- Two extremes: nprobe = nlist ≡ brute-force search (100% recall, slowest); nprobe = 1 → fastest, worst recall.

#### 3. Practical Setting and Tuning

- Common starting point: **nprobe ≈ 5%–10% of nlist**, then tune upward on an eval set against a recall@k target;
- Tuning method: fix the eval set and plot "nprobe — recall@k — latency" curves; pick the smallest nprobe satisfying the recall red line (maximize recall within the latency budget);
- nprobe and nlist are coupled: change nlist and the optimal nprobe moves — tune the pair together.

#### 4. Relation to Related Mechanisms

- **Relation to train** (see the banked IVF_PQ train question): train decides "partitioning quality" (are centroids representative), nprobe decides "how many partitions to search" — the former is the upstream foundation of recall, the latter the query-time recall lever; orthogonal knobs;
- IVF recall is always ≤ exact search — nprobe's essence is **trading a controlled recall loss for orders-of-magnitude speedup**, which is precisely the ANN design philosophy.

</details>

**9. What Is the Difference in Performance Bottlenecks Between Traditional Self-Attention and FlashAttention?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Traditional Self-Attention's Bottleneck: Memory Bandwidth (Memory-Bound)

Standard attention must **materialize the full N×N attention matrix**: Q·Kᵀ written to HBM, softmax read back and written again, then multiplied with V — the large matrix shuttles repeatedly between HBM and compute units. The bottleneck is not compute but **memory bandwidth**: the GPU's compute units mostly sit waiting for data.

#### 2. What FlashAttention Changes: Less Memory Traffic

- **Tiling**: Q/K/V are processed in blocks computed in on-chip SRAM, never landing in HBM;
- **Online softmax**: normalization statistics accumulate block by block — no need to materialize the full matrix before softmax;
- Effect: the attention matrix is never fully written to HBM — **memory traffic drops massively and the bottleneck shifts from "waiting for data" toward "compute"**, actually feeding the GPU's compute units.

#### 3. Mathematical Equivalence (Important)

FlashAttention is **exact attention**, not an approximation — online softmax guarantees results identical to global softmax (only floating-point summation order differs). This distinguishes it from "sparse attention" (which reduces the tokens participating in computation, changing what is computed) — two different classes of optimization.

#### 4. The Ledger

- Memory: O(N²) → O(N) (no attention matrix stored);
- Speed: significant speedup at long sequences (less traffic + higher parallelism; FlashAttention-2/3 keep optimizing);
- Limit: at very long sequences the O(N²) compute remains — combine with sparse/windowed attention (NSA, window attention).

#### 5. The General Lesson

"Reducing compute" and "reducing memory traffic" are two independent optimization targets — many attention improvements that claim "faster" actually optimize the latter. When judging an optimization, first ask which bottleneck it moves.

</details>

**10. What Is BERT's Core Structural Innovation, and How Does It Differ from Unidirectional Context Modeling?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Core Innovation: a Bidirectional Transformer Encoder

BERT's key is that **every layer uses context from both sides simultaneously** — each token's representation comes from full bidirectional attention, fusing information from preceding and following text. Unidirectional models (GPT-style autoregressive) see only the left side, so representations inherently "only know the past".

#### 2. Pretraining Objectives (the Source of Bidirectionality)

- **MLM (masked language modeling)**: randomly mask ~15% of tokens and predict them — predicting a masked word necessarily uses both sides; this is where the bidirectional ability is trained;
- NSP (next sentence prediction): later work (RoBERTa) found its contribution limited, replaced by sentence-pair construction objectives.

#### 3. Differences from Unidirectional Modeling

| Dimension | BERT (bidirectional encoder) | Unidirectional (GPT-style causal decoder) |
| --- | --- | --- |
| Context | Fully bidirectional, fuses both sides | Left side only |
| Suited tasks | Understanding: classification, NER, extractive QA, semantic matching | Generation: continuation, dialogue, code generation |
| Inference | One forward pass yields representations | Autoregressive, token by token |
| Generation | Naturally missing (representations depend on "future" tokens) | Core capability |

#### 4. Structural Costs and Evolutionary Position

- **Cannot autoregressively generate**: bidirectional representations depend on "future" tokens, so token-by-token generation is impossible — generation requires decoder or encoder-decoder structures;
- Pretraining-task mismatch: BERT-style models need rework for generation;
- **Evolutionary position**: BERT represents the encoder-only route (understanding); GPT represents decoder-only (generation) — modern LLMs mainstream chose decoder-only + large-scale instruction/alignment training (understanding regained through scale), while BERT's bidirectional idea lives on in embedding models (sentence embeddings) and discriminative tasks (echoing the banked Prefix LM question: Prefix LM is the compromise between bidirectional and causal).

</details>

