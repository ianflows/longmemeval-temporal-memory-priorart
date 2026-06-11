# Temporal-Reasoning Guidance at the Memory Tool Boundary: A Low-Cost Method to Improve Long-Term Memory QA in LLM Agents

**Defensive Publication / Prior Art Disclosure**

- **Publication date:** 2026-06-11
- **Author / inventor:** Julian Leistad
- **Entities:** [IAN Agents](https://ianagents.com) · [IANFlows](https://ianflows.com) · [OKI10](https://oki10.com)
- **Nature of this document:** Defensive disclosure intended to establish a date of invention (prior art) and to place the method in the public domain. Also published on GitHub. This publication is made to prevent third parties from obtaining exclusionary patent rights over the method described herein.

---

## Abstract

This disclosure describes a low-cost method for improving long-term memory question answering (QA) in large language model (LLM) agents, with particular benefit to *temporal-reasoning* questions. In a long-term memory system for LLM agents (IAN Agents — discrete memories called "thoughts" stored in "chains", served via hybrid retrieval), the method injects a **temporal-reasoning instruction at the model's point of contact with memory**, namely: (a) inside the *descriptions* of the retrieval tools exposed over the Model Context Protocol (MCP), and (b) inside the "how to use your memory" section of the bot's system-prompt assembler — together with a **current-date anchor** ("today is X"). The instruction directs the model, when faced with a temporal question, to first sort the retrieved memories chronologically (each memory already carries its own date), identify the most recent one and what changed, and only then answer.

The key finding is that **the instruction alone produces the improvement** — no server-side reordering of the retrieved context is required; the model sorts the evidence for itself when instructed to do so. This makes the method universal (it applies whether memory is accessed via MCP tools or via the per-bot prompt assembler) and of near-zero cost (it is text only, with no change to retrieval ranking, scoring, or system architecture).

On a stratified 100-question sample of the LongMemEval-S benchmark, the method raised global accuracy from **58.0% to 81.0% (+23.0 points)**, with the largest gain on the temporal-reasoning category (**26.9% → 88.5%**). An ablation confirmed that adding server-side chronological ordering on top of the instruction produced **identical** accuracy to the instruction alone, demonstrating that the server-side ordering is redundant.

---

## Field

The disclosure relates to memory subsystems for autonomous and conversational LLM agents — specifically to the retrieval and presentation of long-term episodic/semantic memories to an LLM reader, and to improving the agent's accuracy on questions that require reasoning over *when* facts were recorded (recency, updates, chronological ordering).

---

## Background and Problem

Agentic LLM systems increasingly rely on external long-term memory: prior conversation turns, user facts, preferences, and events are written to a store and later retrieved to ground the model's answers. A substantial body of work (memory layers, knowledge graphs, retrieval-augmented memory) focuses on the *retrieval* side: which memories to fetch, how to rank them, and how to compress them.

Across published evaluations, **temporal reasoning is consistently the weakest category** of long-term memory QA. Even when the correct memories are retrieved, the reader frequently fails to:

1. order multiple dated memories chronologically;
2. distinguish the *most recent* state of a fact from earlier, superseded states (knowledge updates); and
3. compute relative-time or "what changed since" answers.

The naïve engineering response is to fix this on the *server* side — e.g., re-rank or re-sort retrieved memories by timestamp before handing them to the model, or to invest in a better retriever. The present disclosure shows that, for the temporal-reasoning failure mode, **the dominant lever is neither the retriever nor server-side ordering, but an instruction delivered to the reader at the moment it touches memory.**

---

## Detailed Description of the Method

The method operates inside a long-term memory system for LLM agents having the following pre-existing characteristics (the IAN Agents architecture):

- Memories ("thoughts") are stored in named "chains" and **each memory carries its own creation date / timestamp**.
- Memories are retrieved by a hybrid retrieval mechanism and returned to the agent either (i) through tools exposed over MCP, or (ii) assembled into the agent's system prompt by a per-bot prompt assembler.

The method adds the following, without altering retrieval ranking or storage:

### (a) Injection point 1 — MCP tool descriptions

The natural-language *description* fields of the memory-retrieval tools exposed over MCP (e.g., the "activate"/recall/search tools) are augmented with a **temporal-reasoning instruction**. Because the model reads tool descriptions when deciding how to use a tool and how to interpret its output, the instruction is delivered exactly at the boundary where the model consumes retrieved memory. This makes the guidance available to *any* client/agent that calls the tools, regardless of that agent's own prompt.

### (b) Injection point 2 — system-prompt assembler ("how to use your memory")

The per-bot system-prompt assembler contains a section instructing the agent on how to use its memory. The same **temporal-reasoning instruction** is inserted here, so that bots which consume memory through the assembled prompt (rather than via raw MCP calls) receive identical guidance.

### (c) Current-date anchor

A short **current-date anchor** ("today is X") is provided to the model so that relative-time reasoning ("most recent", "last week", "since then") has a fixed reference point. Without an explicit anchor the model cannot reliably resolve relative-time expressions.

### The instruction (semantic content)

When the question is temporal in nature, the model is directed to, in order:

1. **Sort** the retrieved memories chronologically using the date each memory already carries;
2. **Identify** the most recent relevant memory and **what changed** relative to earlier memories;
3. **Only then** compose the answer.

### Key finding — the instruction alone is sufficient

The central, non-obvious finding is that **the textual instruction alone produces the full improvement.** The system does **not** need to reorder, re-rank, or chronologically sort the retrieved context on the server before presenting it; when instructed, the reader sorts the dated evidence itself. Consequently:

- The method is **universal**: identical guidance works whether memory is reached via MCP tools or via the bot prompt assembler.
- The method is **near-zero cost**: it is text only — no retrieval-ranking change, no additional sort/compute stage, no architectural change, no model change, and no additional latency from re-ranking.

The production implementation is precisely this: the same instruction ported into the assembler ("how to use your memory") and into the MCP tool descriptions, plus the current-date anchor.

---

## Results

**Benchmark:** LongMemEval-S. **Reader model:** MiniMax-M3. **Retrieval:** IAN Agents `activate`, top-100. **Judge:** mimo-v2.5-pro. **Sample:** stratified n=100, proportional to the six LongMemEval question types; answerable questions only. **Runs:** single run.

### Table 1 — Global accuracy

| Condition | Global accuracy |
|---|---|
| Baseline (no guidance) | 58.0% |
| **With temporal guidance (instruction-only)** | **81.0%** |
| **Delta** | **+23.0 points** |

### Table 2 — Accuracy by question type (n=100, stratified)

| Question type | Baseline | With temporal guidance | Delta |
|---|---|---|---|
| temporal-reasoning | 26.9% | **88.5%** | +61.6 |
| single-session-user | 78.6% | 92.9% | +14.3 |
| knowledge-update | 81.2% | 93.8% | +12.6 |
| single-session-preference | 33.3% | 50.0% | +16.7 |
| multi-session | 51.9% | 59.3% | +7.4 |
| single-session-assistant | 100% | 100% | 0.0 |

The dominant gain is on **temporal-reasoning** (+61.6 points), the category the method directly targets. Notably, every category improves or holds, and none regress.

---

## Ablations

### Ablation 1 — Is server-side ordering needed? (n=20, top-K=100)

| Condition | Accuracy |
|---|---|
| Raw (no instruction, no ordering) | 50% |
| Instruction + manual (server-side) chronological ordering | 65% |
| **Instruction only (no server-side ordering)** | **65%** |

The instruction-only condition and the instruction-plus-manual-ordering condition are **identical (65% vs 65%)**. This confirms that **server-side chronological ordering is redundant**: the instruction alone captures the entire benefit. The reader performs the chronological ordering itself when told to.

### Ablation 2 — Is the retriever the lever? A/B of retrieval method (n=20)

| Retriever | Accuracy |
|---|---|
| `activate` (flat, top-100) | 50% |
| `search`-RRF "v3" | 45% |

Swapping the flat `activate` retriever for an RRF-fused "v3" `search` retriever was **neutral** (50% vs 45%, within noise for n=20). This shows the **retriever was not the lever** for the observed failure mode; the **reasoning guidance was**.

---

## Comparison to Prior Systems

> **Comparability caveat.** The numbers below come from systems evaluated under **different readers, judges, and/or question samples** than this work. In particular, the systems listed below were predominantly evaluated with **GPT-4o** as the reader, whereas this work uses the weaker **MiniMax-M3** reader and the **mimo-v2.5-pro** judge (not the GPT-4o judge used on the public leaderboard). These figures are provided for **context only** and are **not apples-to-apples**.

### Reported global accuracy of other long-term-memory systems

| System | Reported global accuracy | Reader |
|---|---|---|
| Zep / Graphiti | 71.2% | GPT-4o |
| Mem0 | 66.9% | GPT-4o |
| OpenAI Memory | 52.9% | GPT-4o |
| Full-context GPT-4o | (varies across reports) | GPT-4o |
| Various self-reported systems | 90%+ (no independent verification) | various |

Several systems self-report 90%+ accuracy without independent verification; such figures should be treated with caution.

### Per-type comparison — Zep (GPT-4o; from Zep's paper, Table 3)

| Question type | Zep (GPT-4o) | This work (MiniMax-M3, with guidance) |
|---|---|---|
| temporal-reasoning | 62.4% | 88.5% |
| multi-session | 57.9% | 59.3% |
| single-session-preference | 56.7% | 50.0% |
| knowledge-update | 83.3% | 93.8% |
| single-session-user | 92.9% | 92.9% |
| single-session-assistant | 80.4% | 100% |

The per-type comparison is presented strictly subject to the comparability caveat above (different reader, judge, and sample). It is included to situate the *shape* of the improvement, not to claim a head-to-head win.

---

## Validity / Audit

The judge (mimo-v2.5-pro) was **manually audited**. The audit confirmed that the judge marks answers as **incorrect when the chronological order is wrong**, and approves an answer **only when the underlying computation or ordering is genuinely correct**. This guards against the failure mode in which a reasoning-guidance instruction merely teaches the model to *sound* ordered without actually ordering correctly.

---

## Limitations

This disclosure deliberately states its limitations to support honest prior-art interpretation:

- **Sample size.** n=100 implies an approximate 95% confidence interval of **±8–10%** on the global figure; ablations at n=20 are wider still and are reported as directional.
- **Judge.** The judge is **mimo-v2.5-pro**, not GPT-4o (the public leaderboard's standard judge). Absolute numbers are therefore not directly comparable to leaderboard figures.
- **Sample composition.** Only **answerable** questions were used (no abstention / unanswerable set), so the result does not measure abstention behavior.
- **Reader.** The reader is **MiniMax-M3**, which is **weaker than the GPT-4o** reader used by most competing systems. This makes the magnitude of the improvement **more meritorious** (it was obtained with a weaker reader) but **not apples-to-apples** against GPT-4o-based reports.
- **Single run.** Results are from **one run**; no variance over repeated runs is reported.
- **Harness vs. production.** The benchmark measures a **harness**. The production implementation (the same instruction ported into the system-prompt assembler and the MCP tool descriptions, plus the current-date anchor) is a **portation of the identical instruction**, not a separately benchmarked artifact.

---

## Claims-Style Statements

The following clauses describe the method in claim style for the purpose of defining the disclosed subject matter and establishing prior art. They are descriptive, not a grant of rights.

1. **A method** for improving temporal-reasoning question answering in an LLM agent having a long-term memory of dated memories, the method comprising: injecting a temporal-reasoning instruction at the agent's point of contact with the memory, the instruction directing the agent, for a temporal question, to (i) sort retrieved dated memories chronologically, (ii) identify the most recent relevant memory and what changed, and (iii) answer thereafter — **without** server-side reordering of the retrieved memories.

2. **The method of clause 1**, wherein the point of contact comprises the natural-language description fields of one or more memory-retrieval tools exposed to the agent over a tool/function-calling protocol (e.g., MCP), such that any agent invoking the tools receives the instruction.

3. **The method of clause 1**, wherein the point of contact comprises a "how to use your memory" section of a system-prompt assembler that composes the agent's system prompt.

4. **The method of clause 1**, further comprising providing the agent with a current-date anchor enabling resolution of relative-time expressions.

5. **The method of clause 1**, wherein each retrieved memory carries its own date and the chronological sorting is performed by the LLM reader itself in response to the instruction, with no server-side sort, re-rank, or reordering stage applied to the retrieved memories.

6. **The method of clause 1**, applied identically whether the memory is accessed through the tool-protocol descriptions of clause 2 or through the prompt-assembler section of clause 3, thereby providing universal temporal-reasoning guidance across access paths.

7. **A system** configured to perform the method of any of clauses 1–6, comprising a memory store of dated memories, a hybrid retrieval mechanism, and at least one of (a) a tool-protocol interface whose tool descriptions embed the instruction and (b) a prompt assembler whose memory-usage section embeds the instruction.

---

## Reproducibility Notes

- **Benchmark:** LongMemEval-S.
- **Reader model:** MiniMax-M3.
- **Retrieval:** IAN Agents `activate`, top-100 (a flat hybrid retrieval). An RRF-fused "v3" `search` variant was also tested (Ablation 2).
- **Judge:** mimo-v2.5-pro, manually audited as described above.
- **Sample:** stratified n=100, proportional to the six LongMemEval question types (temporal-reasoning, single-session-user, knowledge-update, single-session-preference, multi-session, single-session-assistant); answerable questions only.
- **Conditions:** (1) baseline, no guidance; (2) with temporal guidance (instruction-only). Ablations at n=20: instruction-only vs. instruction+manual ordering; and a retriever A/B (`activate` vs. `search`-RRF "v3").
- **Runs:** single run per condition.
- **Method under test:** temporal-reasoning instruction injected at the memory boundary (MCP tool descriptions and/or prompt-assembler memory section) plus a current-date anchor; no change to retrieval ranking or storage.

---

## License / Dedication

This document is published as a **defensive disclosure** and is dedicated to the public for the purpose of establishing prior art. Anyone may read, reproduce, and practice the method described herein. No patent rights are asserted or reserved by the author over the disclosed method.

---

> **Nota (español).** Esta divulgación defensiva fue redactada y publicada por **Julian Leistad** el **11 de junio de 2026** para establecer fecha de invención (prior art) sobre el método de *guía de razonamiento temporal en el punto de contacto con la memoria* descrito arriba. Entidades asociadas: **[IAN Agents](https://ianagents.com)**, **[IANFlows](https://ianflows.com)** y **[OKI10](https://oki10.com)**. El hallazgo central es que **la instrucción sola** logra la mejora (de 58.0% a 81.0% global; temporal-reasoning 26.9% → 88.5%) **sin** reordenar el contexto del lado del servidor, lo que hace el método universal (sirve por MCP o por el assembler del bot) y de costo casi nulo.
