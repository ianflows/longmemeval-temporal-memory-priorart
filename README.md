# Temporal-Reasoning Guidance at the Memory Tool Boundary

**A low-cost method to improve long-term memory QA in LLM agents — and the LongMemEval-S numbers behind it.**

- **Published:** 2026-06-11
- **Author / inventor:** Julian Leistad
- **Built by:** [IAN Agents](https://ianagents.com) · [IANFlows](https://ianflows.com) · [OKI10](https://oki10.com)
- **What this is:** A defensive publication (prior art) + write-up of a benchmark result. The method is dedicated to the public — read it, use it, ship it.

---

## TL;DR

Long-term memory for LLM agents keeps failing on the same thing: **temporal reasoning** — ordering dated facts, finding the most recent one, knowing what changed.

The usual instinct is to fix it on the server (sort the retrieved memories by timestamp, or buy a better retriever). We found something cheaper and better:

> **Just tell the model to do it.** Inject a temporal-reasoning instruction *at the point where the model touches memory* — in the MCP tool descriptions and in the "how to use your memory" section of the prompt — plus a "today is X" date anchor. The model sorts the dated memories itself.

On LongMemEval-S (stratified n=100), this took global accuracy from **58.0% → 81.0% (+23 points)**, with temporal-reasoning jumping **26.9% → 88.5%**. And an ablation showed that adding server-side sorting on top of the instruction did **nothing** — the instruction alone is the whole win.

---

## How it works

The memory system (IAN Agents) stores discrete memories ("thoughts") in "chains". **Every memory already carries its own date.** Memories are retrieved by hybrid search and handed to the reader either over MCP tools or via the bot's system-prompt assembler.

The method adds three things — all text, no architecture change:

1. **Instruction in the MCP tool descriptions.** The retrieval tools' `description` fields tell the model how to reason about what they return. So *any* agent calling the tools gets the guidance.
2. **Instruction in the prompt assembler.** The same guidance goes into the "how to use your memory" section, for bots that read memory through the assembled prompt.
3. **A current-date anchor** ("today is X") so relative-time phrasing ("most recent", "since then") has a fixed reference.

The instruction itself, in plain terms:

> For a temporal question: **sort** the retrieved memories by their dates, **find** the most recent relevant one and **what changed**, *then* answer.

**The key finding:** the instruction **alone** is enough. You do **not** need to reorder the context server-side — the reader orders the dated evidence by itself when told to. That makes it:

- **Universal** — same text works via MCP or via the bot assembler.
- **Near-zero cost** — no re-ranking, no extra compute, no model swap, no latency hit.

---

## Results

**LongMemEval-S** · reader **MiniMax-M3** · retrieval **IAN Agents `activate` top-100** · judge **mimo-v2.5-pro** · stratified **n=100** (proportional to the 6 question types, answerable only) · single run.

### Global

| Condition | Accuracy |
|---|---|
| Baseline (no guidance) | 58.0% |
| **With temporal guidance** | **81.0%** |
| **Δ** | **+23.0 pts** |

### By question type

| Type | Baseline | With guidance | Δ |
|---|---|---|---|
| temporal-reasoning | 26.9% | **88.5%** | **+61.6** |
| single-session-user | 78.6% | 92.9% | +14.3 |
| knowledge-update | 81.2% | 93.8% | +12.6 |
| single-session-preference | 33.3% | 50.0% | +16.7 |
| multi-session | 51.9% | 59.3% | +7.4 |
| single-session-assistant | 100% | 100% | 0.0 |

Every type holds or improves; nothing regresses. The big swing is exactly the category we targeted.

### Ablations

**Is server-side sorting needed?** (n=20, top-K=100)

| Condition | Accuracy |
|---|---|
| Raw (no instruction) | 50% |
| Instruction + manual server-side ordering | 65% |
| **Instruction only** | **65%** |

Identical → **server-side ordering is redundant. The instruction is the lever.**

**Is the retriever the lever?** A/B (n=20)

| Retriever | Accuracy |
|---|---|
| `activate` (flat, top-100) | 50% |
| `search`-RRF "v3" | 45% |

Neutral (within noise) → **the retriever was not the lever; the reasoning guidance was.**

---

## How it stacks up (context only — read the caveats)

> ⚠️ **Not apples-to-apples.** The systems below were mostly evaluated with **GPT-4o** as the reader and the GPT-4o judge. We used the **weaker MiniMax-M3** reader and the **mimo-v2.5-pro** judge, on an answerable-only n=100 sample. Different reader, different judge, different sample. These are for *context*, not a head-to-head claim. (Getting these numbers with a *weaker* reader arguably makes the result more meritorious — but it's still not a fair direct comparison.)

| System | Reported global | Reader |
|---|---|---|
| Zep / Graphiti | 71.2% | GPT-4o |
| Mem0 | 66.9% | GPT-4o |
| OpenAI Memory | 52.9% | GPT-4o |
| Various self-reported | 90%+ (unverified) | various |

Per-type, **Zep (GPT-4o, their paper Table 3)** vs. this work:

| Type | Zep (GPT-4o) | This work (MiniMax-M3 + guidance) |
|---|---|---|
| temporal-reasoning | 62.4% | 88.5% |
| multi-session | 57.9% | 59.3% |
| single-session-preference | 56.7% | 50.0% |
| knowledge-update | 83.3% | 93.8% |
| single-session-user | 92.9% | 92.9% |
| single-session-assistant | 80.4% | 100% |

---

## Judge audit

The mimo-v2.5-pro judge was **manually audited**: it marks answers wrong when the **chronological order is wrong**, and only passes answers whose computation/ordering is **genuinely correct**. So the gain isn't the model learning to *sound* ordered — it's actually ordering correctly.

---

## Caveats (read these)

- **n=100** → ~**±8–10%** 95% CI on the global number; n=20 ablations are directional.
- **Judge** is mimo-v2.5-pro, **not GPT-4o** — absolute numbers aren't leaderboard-comparable.
- **Answerable-only** sample — no abstention/unanswerable testing.
- **Reader** is MiniMax-M3, **weaker than GPT-4o** (most competitors use GPT-4o).
- **Single run** — no repeated-run variance reported.
- The benchmark measures a **harness**; production is the **same instruction** ported into the assembler + MCP tool descriptions + date anchor.

---

## Reproduce

- **Benchmark:** LongMemEval-S
- **Reader:** MiniMax-M3
- **Retrieval:** IAN Agents `activate`, top-100 (flat hybrid). Also tried `search`-RRF "v3" (Ablation 2).
- **Judge:** mimo-v2.5-pro (manually audited)
- **Sample:** stratified n=100, proportional to the 6 LongMemEval types, answerable only
- **Conditions:** (1) baseline; (2) temporal guidance (instruction-only). Ablations at n=20.
- **The method:** temporal-reasoning instruction at the memory boundary (MCP tool descriptions and/or prompt-assembler memory section) + current-date anchor. No retrieval-ranking or storage changes.

---

## License

Published as a **defensive disclosure** and dedicated to the public to establish prior art. Use it freely. No patent rights asserted or reserved over the method.

---

> **Nota (español).** Método publicado por **Julian Leistad** (11-jun-2026) como prior art: una **instrucción de razonamiento temporal en el punto de contacto con la memoria** (descriptions de tools MCP + sección "cómo usar tu memoria" del assembler) más un ancla de fecha. **La instrucción sola** logra la mejora — sin reordenar del lado del servidor — y sube LongMemEval-S de **58.0% a 81.0%** global (temporal-reasoning **26.9% → 88.5%**). Universal (MCP o bot) y de costo casi nulo. Hecho con **[IAN Agents](https://ianagents.com)**, **[IANFlows](https://ianflows.com)** y **[OKI10](https://oki10.com)**.
