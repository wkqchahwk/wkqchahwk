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

**Operations.** Test harnesses that run green before every checkpoint, append-only ledgers, and real deployment paths on Windows, Docker Compose, and Ubuntu systemd.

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

### [cyberst](https://github.com/wkqchahwk/cyberst) · AI-native security automation
`Go` · built on the open-source CyberStrikeAI platform

I run and extend a customized build of an agent-driven security testing platform: 100+ tool recipes, MCP transports (HTTP / stdio / SSE) with federation, role- and skill-based agents, and knowledge retrieval wired into the decision loop. My work here is the customization, integration, and agent configuration layer on top of upstream.

### GQOH · Double-loop strategy harness
`Python` · private

A production-shaped harness that runs a core strategy loop and a tactical loop against a live exchange sandbox: LLM-assisted market intelligence, allocation policy, an append-only PnL ledger with fill-quality and reconciliation checks, Telegram alerting, and a 100+ test suite that must stay green across checkpoints.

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
