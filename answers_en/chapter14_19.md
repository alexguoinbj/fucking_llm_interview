# 14.19 Mixed Practical Questions 2026-12-29 — Questions & Answers
> [⬅ Back to Index](../README_EN.md) · Chapter 14: Community & Practical Interview Selection · 10 questions

**1. How Is an Agent's Intent Classification Implemented? How Do You Build the Dataset, Split Training Data, and Set Fine-Tuning Hyperparameters?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Implementation Spectrum

- **Small-model classification (fine-tuned BERT)**: a labeled query→intent classifier — controllable, low latency, low cost; requires labeled data and training maintenance;
- **Direct LLM classification**: zero-shot/few-shot with intent definitions in the prompt — no training cost, adding intents is a prompt edit; but higher latency/cost and weaker stability;
- **Hybrid (production mainstream)**: LLM coarse classification → low-confidence falls back to rules or human confirmation; or rules first (keywords/regex for high-frequency intents) → LLM for the long tail.

#### 2. Dataset Construction

- **Source**: labeled real query logs are the core (covering the true distribution); cold start uses LLM-generated candidates + human calibration;
- **Coverage**: per-intent stratification (high-frequency/long-tail, standard/paraphrased/typo queries), plus ambiguous and mixed-intent samples;
- **Labeling spec**: clear intent-boundary definitions (which bucket does an ambiguous query belong to), dual annotation + adjudication, agreement rates reported;
- **Scale**: tens to hundreds per intent to start (simple intent classification works at hundreds scale); expand hard cases as needed.

#### 3. Splits and Hyperparameters

- **Splits**: train/val/test stratified (e.g., 8:1:1), **test set frozen** and same-distribution as training — preventing "split leakage" inflating metrics;
- **Fine-tuning hyperparameters** (BERT-class classifier):
  - Learning rate ~2e-5 (full) or LoRA (1e-4 class — steadier with little data);
  - Few epochs (2–3) — classification overfits quickly;
  - Early stopping on validation metrics;
- **Evaluation**: intent accuracy stratified by intent (overall accuracy hides small-intent collapse); ambiguous samples reported separately; badcases flow back into data augmentation.

#### 4. Engineering Points

- **Extensible intent taxonomy**: adding an intent = adding its labeled samples + incremental retraining — organize intent definitions and data for incremental growth;
- **Fallback design**: low confidence → clarification or human, never force-classify — a wrong classification (routing to the wrong chain) is worse than not classifying;
- **Monitoring**: online intent-distribution drift (new vocabulary, new query patterns) — drift is the retraining signal.

</details>

**2. How Do You Deploy a DeepSeek-Class LLM in Production on K8S with Container Scheduling?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Deployment Shape: Containerized Inference + K8S Orchestration

The mainstream shape is a **vLLM/SGLang inference engine containerized** on K8S GPU node pools: model weights mount via PVC or pull from object storage at startup, and the engine serves an OpenAI-compatible API.

#### 2. Key K8S Configurations

- **GPU node pools**: nodeSelector/taints pin inference Pods to GPU nodes; resources declared as extended resources (nvidia.com/gpu);
- **Model loading**: strategy for huge weights — PVC mount (pre-placed), object-storage download (via init containers), or baked into the image (huge image but fastest startup);
- **Scheduling and isolation**: GPU dedicated (default) vs shared (MIG partitions/time slicing for utilization); production vs experiment workloads isolated via priorities/quotas so experiments can't preempt production GPUs;
- **Rolling updates**: model-version Pod replacement must account for **load warm-up** — readiness probes gate traffic until weights finish loading.

#### 3. LLM-Specific Scheduling Considerations (vs Ordinary Services)

- **Cold-start breaks naive autoscaling**: an LLM Pod loads tens of GB of weights (minutes) — frequent HPA scaling is impractical; practice is **resident instances + request queueing**, sized for peaks or with faster loading;
- **VRAM is capacity**: per-card concurrency is decided by KV memory (see the banked KV cache question) — resource requests must match the memory budget;
- **GPU sharing**: small models can use MIG partitions or time slicing for utilization; large models usually get dedicated cards.

#### 4. Companion Infrastructure

- **Monitoring**: DCGM exporter for GPU metrics (utilization/memory/temperature) + service metrics (TTFT/throughput/queue depth);
- **Multi-model routing**: gateway routes by model name/traffic features to different deployments;
- **Capacity planning**: estimate cards from "tokens per request × QPS" (echoing the banked GPU-selection and cost questions).

</details>

**3. Enterprises Have Many Legacy Systems and Old Processes — How Do You Integrate Agents with Existing Systems Without Hurting Business Stability?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Challenge: Three Difficulties of Legacy Systems

- No modern APIs (only direct DB access, file exchanges, even manual operations);
- Unstable interfaces and business rules (one change breaks everything);
- Production systems can't afford mistakes — any agent misoperation could hit core business.

#### 2. Integration Patterns (Low Risk to High)

- **Adapter-layer isolation (the core pattern)**: agents don't connect to legacy systems directly — an **anti-corruption layer (adapter)** wraps them, translating legacy interfaces/data formats into a stable contract. Legacy changes only touch the adapter; the agent side is unaffected;
- **Read-only first**: integrate read-only queries (lowest risk), earn value and trust, then expand to writes;
- **Existing interfaces first**: if it can go through existing APIs/DB views/export files, don't touch the legacy system — "don't disturb" is principle one;
- **Add thin API layers**: when writes are truly needed, **add a thin wrapper API for the legacy system** (internally using the legacy system's stable entry points) rather than letting agents operate the database or business forms directly.

#### 3. Stability Guarantees

- **Isolation and rate limiting**: agent calls go through dedicated channels and quotas — agent-side anomalies don't crowd out existing business capacity;
- **Read-only accounts and least privilege**: integration accounts get minimal grants (echoing the banked Text-to-SQL read-only question — even an injection can't write);
- **Circuit breaking and degradation**: when the legacy system jitters, the agent side breaks the circuit and degrades (cached/default results), never amplifying the fault into the legacy system;
- **Canary and dual-run**: expand the agent user scope gradually; dual-run key scenarios (agent results vs human results) before scaling up.

#### 4. The Typical Evolution Path

1. Read-only QA (RAG over documents, no system touched) →
2. Query-tool integration (reading legacy systems via the adapter) →
3. Writes (human confirmation + thin API + outbox re-sending — see the banked dual-write consistency question) →
4. Full-flow orchestration (gradual automation once stable).
Each step has independent value and a rollback plan — "not hurting stability" is achieved by architectural layering, not by being careful.

</details>

**4. What Should the Pipeline of a Basic SFT Look Like? For a Single Clear-Task SFT, How Would You Design and Evaluate It?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Data Stage: Quality over Quantity

- **Collect**: real user queries + human high-quality answers (covering the task's real distribution and hard cases);
- **Clean**: dedup, PII masking, quality filtering (remove low-quality answers);
- **Format**: a unified instruction template (instruction + input + output) strictly consistent with the inference-time format;
- **Acceptance**: human spot-checks of answer quality (criteria: correct, complete, no hallucination); **data quality beats quantity** — thousands of good samples beat tens of thousands of noisy ones.

#### 2. Training Stage

- **Method choice**: little data (thousands) → LoRA (stable, fast, cheap); ample data and budget → full-parameter;
- **Hyperparameters**: LR by method (LoRA 1e-4 class, full 1e-5 class — see the banked LoRA LR question), few epochs (2–3, against overfitting);
- **Training monitoring**: train/validation loss curves; stop when validation rises (overfitting).

#### 3. Evaluation Stage (Three Layers)

- **Task eval set**: a frozen test set covering task difficulties — the primary metric;
- **General-capability regression**: same model before/after training compared on general benchmarks — guarding against "task better, general worse" catastrophic forgetting (see the banked cross-domain/forgetting question);
- **Human spot-checks**: real-query outputs manually assessed (tone/hallucination issues that automated metrics miss).

#### 4. The Iteration Loop

- Badcase attribution: task failures → add data / fix format / tune hyperparameters (one variable at a time);
- Pre-launch A/B against the old version or the base model;
- Long-term: real online queries continuously flow back as training data — SFT is an ongoing process, not a one-shot project.

</details>

**5. How Is Your Agent's Loop Designed? Did You Keep ReAct As-Is or Modify It?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Baseline: the ReAct Loop

Standard ReAct: think (analyze current state, decide the next step) → act (call a tool) → observe (get results) → loop until done or capped. It's the starting point for most agents — simple, general, interpretable.

#### 2. Common Modification Points (When to Deviate from Standard ReAct)

- **Upfront planning**: complex tasks produce a plan (sub-step list) before entering the execution loop (Plan-and-Execute hybrid) — preventing ReAct from getting lost in long tasks;
- **Reflection nodes**: on tool failure or abnormal observation, inject an explicit reflection step ("what went wrong, how to adjust") instead of blind retries (echoing the banked error-backfeeding question);
- **Memory/state access**: the loop reads/writes external state files and long-term memory — long-task progress isn't shouldered by dialogue history alone;
- **Compaction triggers**: after many rounds, context bloats — trigger compression or summarization;
- **Extended termination conditions**: not just "task done" but also "budget exhausted", "loop detected", "needs human" (linking to the banked loop-detection and fault-tolerance questions).

#### 3. The Cost of Modifications and the Principles

- **Every modification point needs regression evaluation**: modifying the loop can introduce new failure modes (e.g., reflection nodes causing hesitation) — run the regression eval set after each change;
- **Observability first**: full trajectory logs before modifying — otherwise you can't tell whether the change helped;
- Common motivations ranked: context management (most common) > failure recovery > planning capability > multi-agent coordination.

#### 4. The Decision Framework

- Simple tasks, few tools → standard ReAct suffices; modification is over-engineering;
- Long tasks, heavy context pressure → add state externalization and compression;
- High failure rates → add reflection and better retries;
- Complementary to the banked Workflow-vs-Agent selection question: **after choosing the agent route, the loop's concrete form (as-is or modified) is the next-level decision**.

</details>

**6. What Architectures Do BLIP's Image Encoder and Text Encoder/Decoder Use, and How Do Their Attention Mechanisms Differ?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Architecture Composition

- **Image encoder**: Vision Transformer (ViT) or ResNet — extracting image features (BLIP mainly uses ViT-B/16);
- **Text encoder and decoder**: based on **BERT architecture**, sharing the word-embedding layer — one text backbone with two usages:
  - Text **encoder**: bidirectional self-attention (no causal mask) — fully models context, outputting text features for image-text matching (ITM);
  - Text **decoder**: causal self-attention (masked) — autoregressively generates text step by step (caption generation).

#### 2. The Attention Difference (the Core Point)

- **Bidirectional vs causal**: the encoder is bidirectional (understanding — every word sees the whole sentence); the decoder is causal (generation — each word sees only the left side, never the "future");
- Shared embeddings but different attention masks — one backbone switches between "understanding mode" and "generation mode" via masks.

#### 3. Comparison with ALBEF (BLIP's Predecessor)

- ALBEF (banked): unimodal encoders + a separate multimodal encoder (cross-attention fusion) + momentum encoders;
- BLIP's evolution: no separate multimodal encoder — the text backbone **serves as both encoder (bidirectional) and decoder (causal)**, interacting with image features (cross-attention for ITM);
- BLIP's unique contribution: **captioning ability** — ALBEF could only understand, not generate descriptions; BLIP introduced the decoder making "image → description generation" possible, and proposed noisy-caption synthesis (using generated captions as training data).

#### 4. Fitting the Banked Content

- Bidirectional vs causal is the essence of the banked BERT-bidirectionality and Prefix LM questions ("attention masks decide task form");
- Cross-attention fusion = the multimodal-encoder mechanism of the banked ALBEF question;
- The lineage: BLIP → BLIP-2 (Q-Former bridging a frozen LLM) → the multimodal-LLM mainstream.

</details>

**7. In LoRA Fine-Tuning, Why Do You Need Ablation Experiments to Compare lora_target Combinations Like Q-Only, V-Only, and Q+V?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Problem: No Prior Answer for Injection-Target Selection

LoRA's lora_target decides which modules get the low-rank bypass (Q/K/V/O projections, FFN layers). Different modules contribute differently to task adaptation, **and the best choice varies by task** — there is no universally right configuration:

- Intuition says attention's Q/V is the common default (early LoRA papers' choice), but later research shows adding FFN layers or all linear layers often works better;
- Task-dependent: generative tasks and classification tasks have different optimal injection points.

#### 2. Why Ablation Experiments

- **Controlled comparison**: identical data and training config, varying only the injection target — directly observe each combination's validation loss/task-metric differences;
- Removes experience bias: "everyone adds Q+V" may not be optimal for YOUR task — measurement is the only basis;
- Ablation also answers "how much": target scope × rank combinations (more targets × smaller rank vs fewer targets × larger rank) are experimental variables too.

#### 3. Experiment-Design Essentials

- Each run varies **only lora_target**; other hyperparameters (LR, rank, alpha, epochs) stay fixed — otherwise the comparison is invalid;
- Unified evaluation: same validation set, same metrics (task metrics primary, training loss secondary);
- Record parameter count and training time — more targets mean more parameters; gains must be weighed against cost.

#### 4. Common Findings (Reference Only — Still Run Your Own)

- All-linear-layers (QKVO+FFN) usually beats attention-only — with proportionally more parameters and training time;
- Q/V-only is the low-cost baseline for quickly checking "is LoRA useful for this task at all";
- Start small and expand target scope until gains saturate — the cost/effect balance strategy.

</details>

**8. How Does DPO's Input Data Format Differ from SFT's? What Data Types Does Each Rely On During Training?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Data-Format Comparison

- **SFT (supervised fine-tuning)**: **labeled data** — each sample is (input x, one high-quality standard output y); the training objective directly fits the x→y mapping (standard-answer supervision);
- **DPO (direct preference optimization)**: **preference-pair data** — multiple candidate responses to the same input plus human preference ordering, commonly ⟨x, y_w, y_l⟩ (y_w preferred, y_l rejected).

#### 2. Training-Mechanism Differences (Determined by the Data Shape)

- SFT: cross-entropy loss directly fits the standard output — "this answer is right; learn it";
- DPO: **no reward model, no RL stage needed** — preferences directly optimize the policy so that y_w's relative probability exceeds y_l's (the implicit reward is the scaled log-probability ratio between policy and reference — echoing the banked KL/reference-model questions);
- The semantics differ: SFT teaches "what the correct answer looks like"; DPO teaches "which of two answers is better, and why" — the label is **relative preference**, not an absolute answer.

#### 3. Data-Acquisition and Annotation Differences

- SFT data: humans write high-quality answers (expensive, slow);
- DPO preference pairs: the model generates multiple candidates and humans rank them (more efficient annotation); or preferences come naturally from online feedback (likes/adoptions);
- How they connect: the common flow is SFT first (basic format and capability), then DPO for preference alignment — DPO needs an initial policy, which typically comes from the SFT model (echoing the banked reference-model/KL questions: DPO's reference model is the SFT-stage model).

#### 4. Applicability and Selection

- High-quality standard answers available → SFT (deterministic-output tasks: formats, extraction, code);
- Only relative preferences available ("A is better than B" with no unique right answer — style, safety alignment) → DPO;
- In practice they combine: SFT teaches capability + DPO aligns preferences.

</details>

**9. When Training a Pretraining-Data Scorer, Why Must Code, Markdown, and LaTeX Be Isolated and Protected Before Cleaning?**

<details>
<summary>💡 Show Answer</summary>

#### 1. The Problem: Unified Scoring Misjudges Structured Formats

Generic pretraining-data quality scorers (heuristic rules or model-based) are calibrated on **regular natural-language text** — Code, Markdown, and LaTeX **structured formats** receive systematically low scores from them:

- Code has short lines, high symbol density, repeated structures — heuristics like "average sentence length" or "punctuation distribution" judge it "low quality";
- LaTeX formulas and Markdown markup's non-natural-language traits get penalized too;
- Filtering by a unified threshold would **mis-delete large amounts of high-quality structured data** — destroying corpus diversity (code/math/documentation data draining away), directly damaging the model's ability in those domains.

#### 2. Why "Isolate Before Cleaning" Is the Right Order

- The scorer's calibration basis is natural language — its scores on structured data **carry no reference meaning**;
- First **classify and isolate by data type** (code/formula/table/plain text on separate paths), then apply **type-specific cleaning strategies** (code filtered by parse-ability, formulas by renderability) — instead of applying a unified score threshold;
- Wrong order = delete first, regret later — mis-deleted data cannot be recovered.

#### 3. Type-Specific Strategies After Isolation

- Code: syntax-parseability checks, sampled executability verification, per-language handling;
- Markdown/LaTeX: structural integrity checks (formulas render, markup balanced);
- Plain text: only here does the generic quality scorer (heuristics + model scoring) apply.

#### 4. The General Lesson

**A scorer's applicable scope must match the data type** — "one scorer for all data" is a classic data-pipeline trap. Consistent with the layering principles of the banked ETL and eval-set-stratification questions: classify first, apply per-type strategies, and only then accept uniformly.

</details>

**10. In Transformer Training, What Roles Do Learning-Rate Warmup and Subsequent Decay Play?**

<details>
<summary>💡 Show Answer</summary>

#### 1. Warmup: the Early-Training Stabilizer

Early in training: parameters are randomly initialized, Adam's second-moment statistics (v) are cold, and gradient directions are noisy. Jumping straight to a large learning rate:

- Large initial updates push parameters into bad regions (instability, even divergence);
- The adaptive optimizer's variance estimates are inaccurate (cold start), distorting the effective step size.

Warmup raises the LR from near-zero to the target over a short period — **small steps first to stabilize statistics and gradient directions, then accelerate**. Transformer training is especially warmup-sensitive (no CNN-style inductive biases; fragile early on).

#### 2. Decay: the Mid/Late-Stage Converger

- Mid/late training has stable gradient directions; a large LR hinders fine convergence (oscillating around optima);
- Decay (cosine/linear/stepped) gradually reduces the step size — big steps to explore, small steps to refine;
- Effect: better final convergence quality, smoother loss curves.

#### 3. Common Schedule Combinations

- **Linear warmup + cosine decay**: the most common for LLM training (warmup ≈ 0.5%–2% of total steps);
- Inverse-sqrt decay (the original Transformer paper), stepped decay (milestone-based);
- WSD (warmup-stable-decay): hold a high LR for most of training, decay quickly at the end — supporting continued training and checkpoint selection (echoing the banked scaling-law question's configuration context).

#### 4. Relation to Banked Content

The AdamW question covered the optimizer itself — warmup/decay is the **learning-rate schedule** dimension: the optimizer decides "how to update"; the schedule decides "how large each step is". The schedule is among the training hyperparameters with the largest effect on final quality — a wrong schedule wastes massive compute (echoing the banked scaling-law question's "configuration decisions").

</details>

