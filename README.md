<div align="center">

# Daniel Changmin Lee

### AI software engineer · agentic systems · cognitive architectures

I build AI systems end to end: the agent harness that runs the tools, the LLM infrastructure underneath it, and the memory and control research that decides what the model should compute next.

<sub>Python · Go · LLM & MCP · Docker / Linux / VPS · Cognitive architectures</sub>

</div>

---

## What I work on

**Agentic systems.** Multi-stage planners, tool-using agents, MCP tool federation, human-in-the-loop gates, and evaluation loops that keep long-running automation auditable instead of magical.

**LLM infrastructure.** Local inference backends (LLaMA 3.2 and friends), provider-agnostic model routing, embedding pipelines, and clean contracts between prompts, tools, and persisted state.

**Cognitive architectures.** Systems that predict, spend compute on surprise, and consolidate what they learn: HTM cortical clusters, sparse distributed representations, a thalamic sparse global workspace, hippocampal replay, and reservoir-based long-range routing.

**Operations.** Test harnesses that must run green before every checkpoint, append-only ledgers, and real deployment paths on Windows, Docker Compose, and Ubuntu systemd.

---

## Featured projects

### [DHE-v2](https://github.com/wkqchahwk/DHE-V2) · Predictive cognitive architecture
`Python`

A research-grade MVP of an HTM-first predictive architecture, built to be measurable rather than biologically complete.

- **Dense-to-SDR encoder** with stable top-k sparsity and a shared SDR contract across regions
- **Language regions** modelled after Wernicke (semantic parse, retrieval cues) and Broca (message plan, syntax frame, lexical selection)
- **Executive control** regions (DLPFC / ACC / OFC / basal ganglia) that set compute budget, monitor mismatch, and arbitrate competing plans
- **Hippocampus** with pattern separation, pattern completion, and replay-based sleep consolidation: memory that improves without backprop
- **Thalamic sparse global workspace** with surprise-based gating, plus **IP-ESN white-matter routing** for long-range dynamics
- **Confidence-gated compute**: high HTM prediction confidence takes the fast path; surprise wakes clusters, triggers completion, and re-plans

### [double-loop-harness](https://github.com/wkqchahwk/double-loop-harness) · Dual-loop trading research harness
`Python`

A production-shaped harness that runs a core strategy loop and a tactical loop on one account, built like an engine rather than a script.

- **Two loops, one ledger**: 4-hour core rebalancing and short-horizon tactical exits both write into a single append-only P&L ledger
- **Market intelligence layer** over funding, open interest, derivative metrics, and macro series, with fast-intel modes (`observe` / `shadow` / `demo`) gating LLM influence
- **Provider-agnostic LLM use**, so market reasoning is a module rather than a hard dependency
- **Auditable operations**: fill-quality tracking, exchange reconciliation status, and `harness.ledger_report`
- **Real deploy paths**: Windows launchers, Docker Compose with per-cache volumes, Ubuntu atomic release with rollback, and a Cloudflare container worker for observation-only runs

---

## Also building

- **Agentic security testing** (private) — a customized CyberStrikeAI build: MCP tool federation across HTTP / stdio / SSE, role- and skill-based agents, and knowledge retrieval wired into the decision loop.

---

## How I build

1. **Write the contract first.** Interfaces, schemas, and invariants before features, so components stay swappable.
2. **Make behaviour observable.** Ledgers, audits, and report tooling are part of the feature, not an afterthought.
3. **Checkpoint what is green.** Refactor behind tests, snapshot the known-good state, then keep moving.
4. **Ship it on the metal.** Anything worth building gets a deploy path, not just a notebook.

---

<div align="center">
<sub>Currently deepening work in agent evaluation and predictive architectures. Always happy to talk about LLM systems, memory, and control.</sub>
</div>
