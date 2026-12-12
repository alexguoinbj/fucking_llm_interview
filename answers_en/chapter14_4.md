# 14.4 Mixed Practical Questions 2026-12-12 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. Why Does the Same Prompt Produce Very Different Outputs Across Models, and How Does the Sampling Strategy Affect Results?**

<details>
<summary>💡 Show Answer</summary>

The same prompt yields very different outputs across models (and even across runs of one model), for two layers of reasons:

#### 1. Model-Level Differences (the Root Cause)

- Training data and alignment objectives differ: pretraining corpus, SFT data, and RLHF/DPO preferences shape a model's "personality" — verbosity, tone, and formatting tendencies;
- Tokenizer differences: different vocabularies change internal representations of the same text, changing generation;
- System prompts and post-processing: much of a model's "default behavior" comes from vendor-injected hidden system prompts and rules — part of the observed difference isn't the base model at all;
- Context windows and instruction-following ability differ: the same prompt lands differently on an 8k vs 200k-token model.

#### 2. Effects of the Sampling Strategy

- **Temperature**: sharpens or flattens the distribution. T→0 approaches greedy decoding (reproducible; suits extraction/code/math); high T flattens it (diversity; suits creative writing), and too high produces gibberish;
- **Top-k / Top-p (nucleus)**: truncates the candidate set. Top-p adapts the cutoff by cumulative probability and is more flexible than fixed top-k; both significantly change diversity and stability;
- **The determinism pitfall**: temperature=0 does not guarantee strict run-to-run consistency — MoE routing, batched parallelism, and floating-point reduction order all inject nondeterminism, and providers implement T=0 differently. Strict reproducibility needs provider-side seed/deterministic modes.

#### 3. Engineering Implications

- Fix the decoding configuration (temperature, top-p, max tokens, seed) when evaluating, and report variance over multiple runs — a single-run conclusion is unreliable;
- Keep decoding parameters identical for cross-model comparisons, otherwise you compare "model + sampling config" bundles;
- Match sampling to the task: low temperature for extraction/structured output; moderate temperature + top-p for creative generation; low temperature on agent decision paths to reduce behavior drift.

</details>

**2. In STEM Data Augmentation, Why Convert Multiple-Choice Questions into Fill-in-the-Blank or Short-Answer Form?**

<details>
<summary>💡 Show Answer</summary>

Converting MCQs into cloze/generative form is a common move when building reasoning datasets — the motivation is removing the shortcuts that options provide:

#### 1. Eliminating Guessing and Elimination Strategies

- Random guessing on a 4-option MCQ scores 25%, and option-elimination plus answer-distribution biases (e.g., "the longest option is often correct") can push scores higher without reading the question;
- Fill-in-the-blank/short-answer forces generating the full answer — correctness can only come from real reasoning.

#### 2. Richer Training Signal

- The MCQ supervision signal lands on "which letter", teaching test-taking tricks rather than reasoning;
- Generative form requires a complete solution with intermediate steps, fitting CoT training naturally and covering the whole reasoning-and-answer space.

#### 3. More Faithful Evaluation

- Generated answers allow step-level inspection of the reasoning chain (where it first went wrong); MCQs only show a final letter;
- Partial credit becomes possible, separating "right approach, arithmetic slip" from "no idea".

#### 4. Costs and Caveats

- Judging gets harder: answers need exact matching, rule-based verification, or an LLM judge (math can use symbolic equivalence, e.g., parsing LaTeX then comparing) — the judge itself can introduce bias;
- Dataset construction costs more: converting existing MCQ sets (MMLU-style) requires stripping distractors, rewriting stems, and keeping gold answers machine-parseable;
- Common practice: keep the MCQ set for fast regression checks and build a generative variant for CoT training and deeper evaluation — the two complement each other.

</details>

**3. What Is the Core Approach of Hybrid Retrieval, and What Main Problem Does It Solve?**

<details>
<summary>💡 Show Answer</summary>

Hybrid retrieval runs sparse and dense retrieval in parallel and fuses the two result lists — standard practice in production RAG:

#### 1. Core Approach

- **Dual-path recall**: BM25 (inverted index, term statistics) and vector retrieval (embeddings + ANN) each return Top-k candidates;
- **Fusion**: RRF (Reciprocal Rank Fusion) is the default — sum inverse ranks (1/(k+rank)), which avoids normalizing heterogeneous scores; weighted score fusion also works but requires calibrating the two score distributions first;
- **Optional rerank**: fused candidates go to a cross-encoder reranker for a final precision pass.

#### 2. The Main Problem It Solves: Blind Spots of Either Single Path

- Weaknesses of pure vector retrieval: exact identifiers (product SKUs, error codes, code symbols), rare terms/abbreviations — poorly separated in embedding space, where literal matching wins;
- Weaknesses of pure BM25: paraphrases, colloquial queries, cross-lingual matches — semantically same but lexically different queries get missed;
- Combined, the recall@k floor rises substantially and robustness across query styles improves.

#### 3. Engineering Details

- How many candidates each path contributes (e.g., Top-50 each before fusion) sets pool size and latency; the paths run in parallel, so latency is roughly max(single path) + fusion cost;
- RRF's k parameter tunes the relative weight of top ranks versus the rest of the list;
- Beware score-scale differences in weighted fusion (unbounded BM25 scores vs cosine in [-1,1]).

#### 4. Validation

Compare single-path vs hybrid recall@k / MRR on a stratified labeled set, broken down by query type (exact-term vs paraphrase queries) — hybrid's gains typically show up exactly where each single path was weak.

</details>

**4. At Which Stage Do the Three Structured-Output Methods — Prompt-Guided Generation, Validation & Repair, and Constrained Decoding — Act, and What Are Their Characteristics?**

<details>
<summary>💡 Show Answer</summary>

The essential difference is when control happens: guidance before generation, hard constraints during generation, and verification/repair after generation.

#### 1. Prompt-Guided Generation — Before Generation

- Provide a JSON Schema / format spec plus few-shot examples in the prompt and rely on the model "understanding" it;
- A soft constraint: the model's computation is unchanged, so format violations (missing brackets, stray text) still occur;
- Cheapest and most flexible — the first layer of any solution.

#### 2. Constrained Decoding — During Generation

- Compile a JSON Schema / regex / CFG into token-level masks (FSM/pushdown automaton); at each step only syntactically legal tokens remain candidates;
- A hard constraint: output is grammatically valid with certainty (guaranteed "valid JSON"); implementations include outlines, xgrammar, llama.cpp grammar, and OpenAI structured outputs;
- Two caveats: it guarantees syntactic validity, not semantic correctness (field values can still be wrong); compiling complex schemas has overhead, and overly tight constraints can degrade content quality when the model is forced into tokens it "dislikes".

#### 3. Validation & Repair — After Generation

- Validate output with JSON Schema/pydantic; on failure take a repair path: feed the error back for a rewrite, apply rule-based fixes (defaults), or degrade and retry;
- The safety net: neither earlier layer ensures semantic correctness or business validation (legal enum values, existing references) — this layer must;
- Costs are retry latency and spend; repair success depends on the quality of the error feedback.

#### 4. Composing Them

Production stacks all three: prompt guidance lowers the repair rate → constrained decoding guarantees structural validity → validation catches semantics and business rules. Any single layer alone fails: prompt-only throws occasional bad formats, decoding-only yields semantically wrong values, repair-only wastes retries.

</details>

**5. What Are the Mainstream RAG Evaluation Frameworks? Please Review Them with Your Own Perspective.**

<details>
<summary>💡 Show Answer</summary>

RAG evaluation frameworks all organize around the two links — retrieval quality and generation quality. The representative frameworks, followed by my own assessment:

#### 1. Representative Frameworks

- **RAGAS**: the most used. Mostly reference-free; core metrics — Faithfulness (answer grounded in retrieved context), Answer Relevancy, Context Precision/Recall. LLM-as-Judge decomposes each metric into computable assertions;
- **TruLens**: proposes the RAG Triad — Context Relevance, Groundedness, Answer Relevance — emphasizing observation of intermediate traces, useful for debug-style evaluation;
- **DeepEval**: pytest-style evaluation library, natural for CI regression;
- **ARES**: automated evaluation with confidence intervals; trains judges on synthetic data to reduce labeling;
- **Platforms** (LangSmith, Arize, etc.): evaluation + tracing + dataset management in one, more engineering-oriented.

#### 2. My Assessment

- **The shared engine is LLM-as-Judge**: scalable and label-free, but judge biases exist (length preference, self-preference, format sensitivity). Serious usage must calibrate judge-human agreement on a labeled subset, otherwise the metric is just "another model's impression";
- **Metrics must map to the business**: support chatbots should weight Faithfulness highest (hallucination cost is severe); knowledge assistants add citation correctness; retrieval quality should be measured with computable recall@k/MRR, not replaced by an LLM judging "is this context relevant";
- **Frameworks provide a checklist, not a verdict**: good offline numbers do not mean good online numbers — the gap between eval distribution and real query distribution dominates the error, so continuously feeding real query logs into the eval set matters more than framework choice;
- **Selection advice**: three criteria — rubric customizability, CI integration for regression, per-run cost. Small teams can start with RAGAS + a frozen eval set + CI regression; adopt platforms at scale.

</details>

**6. How Large Should a RAG Evaluation Set Be, How Do You Build One, and Is a 200-Item Test Set Enough?**

<details>
<summary>💡 Show Answer</summary>

There is no magic number — the required size follows from "how small a difference must be detected" and the variance of the query distribution; methodology matters more than the item count.

#### 1. Sizing (the Statistical View)

- Power analysis on the minimum detectable difference: for a two-proportion test at 80% power, α=0.05, distinguishing a 15-point recall gap needs roughly ~100 items per group; resolving 3–5 points needs thousands;
- 200 items is usually enough for regression testing (catching breakages): it reliably blocks large degradations;
- 200 items is not enough for fine-grained A/B conclusions (e.g., "the new chunking adds 2pp") — the difference drowns in sampling noise;
- Rule of thumb: representativeness before scale — 200 stratified, well-covered samples beat 2000 skewed ones.

#### 2. Construction

- **Stratified sourcing**: sample primarily from real query logs (head, tail, paraphrases, multi-intent, failing queries); at cold start, synthesize candidates with an LLM and calibrate them by hand;
- **Per-item record**: query + expected hit (document/page, for retrieval) + gold answer or key points (for generation) + difficulty and category tags for stratified reporting;
- **No leakage**: the eval set must never participate in index tuning, embedding fine-tuning, or prompt iteration — otherwise you measure memorization;
- **Maintenance**: versioned freezes; regularly convert production badcases into eval items; dual annotation with adjudication and reported agreement.

#### 3. Practical Recommendation

- Two tiers: a ~200-item core regression set (run on every change, fast degradation gate) + a scalable benchmark set (run in full with confidence intervals for major upgrades and important experiments);
- Always report confidence intervals and per-stratum results — an "overall +1pp recall" can hide a "10pp regression on long-tail queries".

</details>

**7. An Agent System Scores 78% Accuracy — How Do You Analyze and Handle the Remaining 22% of Failures, and Why Can't You Trust the Model's Self-Reported Accuracy?**

<details>
<summary>💡 Show Answer</summary>

78% is not terminal information — the real value is that the 22% of failures contain every improvement direction. Two sub-questions, separately:

#### 1. Failure Analysis (What to Do with the 22%)

- **Sample errors and bucket them by root cause**: retrieval miss / retrieved but reasoned wrong / wrong tool call (arguments, timing) / format or parse failure / should-have-refused / over-refusal;
- **Prioritize by frequency × fixability**: high-frequency fixable issues (e.g., parse-format errors) first; high-frequency issues rooted in model capability get product-level workarounds; low-frequency high-risk ones get guardrails;
- **Slice, don't average**: 78% is a mean — long-tail slices (rare domains, complex multi-hop) may sit at 40%; improvement tactics and reporting must be per-slice;
- **Never grade after one run**: a single run carries sampling variance — run repeatedly to get a distribution; keep a fixed failure-case set as a regression suite and verify each change actually shrinks the 22%.

#### 2. Why Self-Reported Accuracy Is Untrustworthy

- **Models don't know what they don't know**: self-assessed accuracy and true accuracy are different quantities — errors concentrate exactly where the model is confident (fluent fabrication); self-checks correlate with real errors but systematically underestimate them;
- **Self-evaluation reuses the same knowledge**: asking the model to check its own answer re-applies the same knowledge that produced the error — the blind spots coincide;
- **Sycophancy bias**: models tend to please; when asked to self-review, they lean toward plausible-sounding confirmations.

#### 3. Reliable Alternatives

- **External calibration**: measure confidence calibration (ECE) on labeled data, turning "model confidence" into a reliable probability;
- **Separate verification from generation**: independent verifiers (another model, rule checks, tool-grounded checks) judge answers — not self-assessment;
- **Evidence-based confidence**: derive confidence from verifiable evidence (citation hits, tool returns, tests passing), not the model's own say-so;
- **Uncertainty routing**: send low-confidence samples to humans or degrade to "candidates + marked uncertainty" — better than forcing one answer.

</details>

**8. How Does PPE (Preference Proxy Evaluations) Differ from Common Static Reward-Model Benchmarks?**

<details>
<summary>💡 Show Answer</summary>

PPE is a reward-model evaluation methodology proposed by the RewardBench team; the core difference is the target: static benchmarks measure "how many labeled pairs the RM classifies correctly", while PPE measures "how good is the policy trained with this RM".

#### 1. How Static Benchmarks (RewardBench-Style) Work

- Measure RM classification accuracy on fixed preference pairs — offline, one forward pass, cheap and fast;
- Limitation: disconnected from downstream RLHF — an RM with high static accuracy may train worse (policies exploit the RM, length bias, sensitivity to distribution shift).

#### 2. How PPE Works

- **Proxy RLHF**: actually run small-scale RL with the RM under test (typically on a smaller policy model), producing several candidate policies;
- **Elo comparison**: pit candidate policies against each other (or against a reference) and score Elo with an LLM judge or humans;
- **Correlation is the verdict**: it reports how well the RM's PPE score correlates with the policy improvement it brings on real downstream tasks — measuring the end of the causal chain.

#### 3. Why It Matters

- The true goal of RLHF is "the trained policy is better"; static benchmarks predict that only coarsely;
- Empirically PPE correlates with downstream RLHF results far better than static benchmarks, and exposes RMs that top the static leaderboard but fail in training (e.g., length-biased RMs).

#### 4. Costs and Practical Trade-offs

- PPE runs RL — an order of magnitude more expensive, with higher variance (RL training itself is unstable);
- Common practice: static benchmarks for large-scale screening (cheap), PPE as the final review on a shortlist;
- Limitation: proxy tasks (mostly chat/writing) still gap from real business downstream, so PPE conclusions do not extrapolate without limit.

</details>

**9. In an Agent Pipeline, the Previous Step Looked Up the Wrong Order and the Next Step Has Already Created a Ticket Based on It — How Should This Be Handled?**

<details>
<summary>💡 Show Answer</summary>

This is the agent error-propagation and state-repair problem — the error already has side effects (a ticket exists). Handle it in four layers: contain, correct, re-run, prevent.

#### 1. Contain: Deal with the Already-Created Side Effect

- Assess the blast radius: is the ticket internal or externally visible? Can it be voided/cancelled?
- Prefer cancelling or marking it void (with reason and a link to the correct ticket) over silently creating another — keep an auditable trail;
- If the side effect is irreversible (already sent externally), trigger human intervention immediately — the agent must not handle this silently.

#### 2. Correct: Write the True Facts Back into the Agent's State

- Tell the agent explicitly: "Order X was wrong; the correct one is Y; ticket Z was based on a wrong premise and has been voided";
- Re-running without correction leaves the wrong fact in context, and later steps will cite it again — error propagation persists because the wrong premise stays in the state.

#### 3. Re-Run: Replan from the Fork Point

- Do not replay the whole chain: re-execute from the "look up order" step and keep the still-valid results of correct earlier steps;
- With checkpointing/state versioning, roll back to the fork point; without it, explicitly carry "completed and still valid" conclusions into the new context.

#### 4. Prevent: Make This Class of Error Harder to Recur

- **Confirm critical reads**: key entities (order ID, user ID) get a second check before use (format validation + cross-check against source), or user confirmation;
- **Downstream validates upstream**: before creating the ticket, assert "the referenced order exists and its status matches" — intercept the error before the side effect;
- **Transaction boundaries**: model "lookup → create ticket" as a rollback-able unit; side-effect actions support voiding (soft delete / status rollback) with idempotency keys at the tool layer;
- **Error detection**: agent-side consistency rules on "previous output vs next input" (amounts, subjects mismatching) that pause and escalate on hit.

Core insight: governing error propagation is not about "making the model more careful" — it is system design: reversible side effects, rollback-able state, and enforced cross-validation.

</details>

**10. When Evaluating a Computer-Use Agent, Why Can't You Check Only the On-Screen Result, and What Else Must Be Verified?**

<details>
<summary>💡 Show Answer</summary>

A computer-use agent drives real software through the GUI; "looks successful on screen" and "actually succeeded in the system" are different things — the UI is the agent's input/output medium, not evidence of task completion.

#### 1. Why the Screen Is Untrustworthy

- Optimistic updates: the frontend shows "success" while the backend actually failed (swallowed network errors);
- State misalignment: page caches, occluding dialogs, and unfinished animations can make the agent misread or misclick;
- A UI element existing ≠ the business event happening: a button switching to "submitted" only proves frontend state changed — whether the order/record was really created must be checked at the backend.

#### 2. What Must Be Verified

- **Real backend state**: for web tasks, query the API/DB (was the order truly created, are status fields correct); for OS tasks, check the filesystem, app config files, database contents, process state — the task's artifacts;
- **Negative checks (no extra side effects)**: files that should not be deleted still exist, no stray emails sent, no unrelated configs changed — "the task is done" and "only the task was done" must both hold;
- **Artifact quality**: landed artifacts are content-correct (file contents, spreadsheet data, field values), not merely "present";
- **Process compliance (as needed)**: critical operations took the intended path (e.g., the official API rather than a validation-bypassing shortcut).

#### 3. Verification Means and Infrastructure

- **Observable sandbox**: run in a container/VM; snapshot the filesystem and DB before/after the task and diff — side effects become explicit;
- **Task-level assertions**: each task predefines machine-checkable acceptance criteria (file exists and content matches, DB record status is X); done means assertions pass;
- **Structured auxiliary evidence**: UI element properties (accessibility tree) serve as process evidence but never as the completion criterion;
- **Reproducible environments**: snapshot rollback removes environmental noise so flaky results do not pollute evaluation.

Core principle: weigh frontend appearance and real backend state equally, plus negative checks — between "looks done" and "is done" lies an entire backend.

</details>

