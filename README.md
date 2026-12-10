<div align="center">

# Daniel Changmin Lee

### Building toward AI architectures that do not have to compromise with the GPU

I am interested in what comes after the Transformer era: architectures that are not shaped by von Neumann hardware.

<sub>Department of Artificial Intelligence · Seoul · Python · Go · HTM / SDR / predictive architectures · LLM internals</sub>

</div>

---

## Why I build

I got into AI in high school. In my first year I read the *Life 1.0 / 2.0 / 3.0* framing in Max Tegmark's **Life 3.0** and picked up a habit I still use: read the past to read the future. Books turned into an entrance exam, the entrance exam turned into the **Department of Artificial Intelligence**, and once I was inside I went back and walked the field's history in order. The first models that learned to filter noise instead of having it hand-coded. The algorithm era. Rule-based systems. Then LLMs, and the architectures Yann LeCun keeps pushing, JEPA among them.

The more I studied LLMs, the more interesting and the more unsatisfying they became. They are brilliant, and they are also a compromise: a structure shaped by von Neumann machines and GPU memory hierarchies rather than by how a mind could actually work. Most of what I build now sits on that question.

HTM was the first thing that pulled me in when I started doubting the obvious path. Its overhead on today's GPU stacks is punishing, which is exactly why I care: the interesting part is the potential waiting on the other side of that limit.

I also care about the substrate itself. Brains, and how to actually understand them rather than cite them.

---

## What I work on

- **Next-generation architectures.** HTM, sparse distributed representations, predictive and energy-based ideas, implemented and measured instead of admired.
- **LLM internals and the systems around them.** Local inference, embedding pipelines, agent harnesses, MCP tooling, evaluation loops.
- **Brain-first study tools.** Interactive material for learning neuroanatomy and function, because the architecture question is a neuroscience question too.
- **Operations.** Ledgers, reconciliation, deploy paths. A model that only runs in a notebook has not been tested.

---

## Featured projects

### [DHE-v2](https://github.com/wkqchahwk/DHE-V2) · Event-timed sequence memory without backprop
`Python`

An attempt to build memory the way cortex, thalamus, and hippocampus are organised, rather than the way a GPU prefers. HTM clusters, a sparse global workspace, hippocampal replay. The goal is not biological fidelity but a system whose timing, state transitions, and compute savings can be measured.

- **Dense-to-SDR encoder** with stable top-k sparsity and one shared SDR contract across every region
- **Thalamic sparse global workspace** with surprise-based gating, plus **IP-ESN white-matter routing** for long-range dynamics
- **Hippocampus** with pattern separation, completion, and replay-based sleep consolidation, so memory consolidates without backprop
- **Confidence-gated compute**: strong prediction takes the fast path, surprise wakes clusters and forces re-planning
- **Cortical language regions** sketched after Wernicke and Broca, with executive regions setting compute budget and arbitrating plans

### [double-loop-harness](https://github.com/wkqchahwk/double-loop-harness) · Dual-loop trading research harness
`Python`

The other half of the same belief: if a system cannot be operated, it has not been understood. A core strategy loop and a tactical loop run on one account, against real exchange mechanics, with everything audit-ready.

- **Two loops, one ledger**: 4-hour core rebalancing and short-horizon tactical exits write into a single append-only P&L ledger
- **Market intelligence layer** over funding, open interest, derivative metrics, and macro series, with fast-intel modes gating how much the model layer may influence decisions
- **Provider-agnostic LLM use**, so reasoning is a module rather than a hard dependency
- **Auditable operations**: fill-quality tracking, exchange reconciliation, and a ledger report CLI
- **Real deploy paths**: Windows launchers, Docker Compose with per-cache volumes, Ubuntu atomic release with rollback, and a Cloudflare container worker for observation runs

---

## Also building

- **Agentic security testing** (private): a customized CyberStrikeAI build with MCP tool federation, role- and skill-based agents, and knowledge retrieval inside the decision loop.
- **A brain study site**: interactive material I built for learning brain structure and function, moving from local files to public.

---

## How I build

1. **Write the contract first.** Interfaces, schemas, and invariants before features, so components stay swappable.
2. **Make behaviour observable.** Ledgers, audits, and report tooling are part of the feature, not an afterthought.
3. **Checkpoint what is green.** Refactor behind tests, snapshot the known-good state, then keep moving.
4. **Ship it on the metal.** Anything worth building gets a deploy path, not just a notebook.

---

<div align="center">
<sub>Currently working through architecture questions: what a memory system should be when it is not allowed to lean on backprop or a GPU-shaped assumption.</sub>
</div>
