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
- **Brain-first study tools.** Interactive material for learning neuroanatomy and function, because the architecture question is a neuroscience question too. See [neuroatlas-viewer](https://github.com/wkqchahwk/neuroatlas-viewer).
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

### [quant-harness](https://github.com/wkqchahwk/quant-harness) · Quant trading harness (experimental)
`Python` · public docs, private implementation

Built like infrastructure rather than a script: two strategy loops on one account, one append-only ledger, exchange reconciliation, and risk gating tied to evidence. It is still experimental and runs on a demo account.

- **Two loops, one book**: a 4-hour core loop and an intraday tactical loop share one broker, one risk gate, and one ledger
- **Ledger first**: every trade is stored as confirmed, estimated, or model, and only confirmed fills count as evidence for increasing budget
- **Evidence-gated allocation**: per-direction budget with trial sizing and blocks, never blending simulated results into real ones
- **Limits as code**: 3x total notional, 1.5x per side, and fail-closed behaviour when reconciliation or quotes degrade
- **Real operations**: atomic Ubuntu releases with automatic rollback, Docker Compose with per-cache volumes, and an observation-only container deployment

Strategy definitions, signal research, and audit reports stay in a private repository.

---

### [qr-revive](https://github.com/wkqchahwk/qr-revive) · Recovering QR payloads from photographs that decoders give up on
`Python`

A short project I took on because the failure was interesting: a QR module photographed two pixels wide is a sampling problem, not an image-quality problem, so upscaling cannot fix it and super-resolution invents edges that break the error correction.

- **Module-space reconstruction** instead of image upscaling: rectify the projective distortion, estimate the point-spread function, solve for module values, restore the known function patterns
- **Restoration** with Richardson-Lucy over a PSF sweep plus a module-space binary MAP solver
- **Verification is the gate**: a payload is reported only when the Reed-Solomon checksum passes, so nothing is guessed silently
- **Result**: recovers 95 of 120 synthetic degradation cases where stock zxing-cpp manages 31 and a Lanczos-upscale retry manages 74, at a 0.01 s median
- **Search with early exit** across geometry seeds, version hypotheses, restoration parameters, and ECC/mask combinations
- **Offline by default** with a CLI, Python API, GUI, and Windows drag-and-drop launchers, plus hardened I/O for untrusted files

---

### [neuroatlas-viewer](https://github.com/wkqchahwk/neuroatlas-viewer) · 3D neuroanatomy in the browser
`JavaScript` · [live demo](https://wkqchahwk.github.io/neuroatlas-viewer/)

A viewer for one real postmortem sample, built because reading about the arousal network in text was not enough for me to actually understand it.

- **Single-sample truth instead of a painted average**: 16 regions of the EXC001 arousal network in their original coordinate space, not a smoothed group template
- **Korean-first UI, English-friendly search**: Korean and English structure names both resolve, since the learner is usually reading English papers
- **Static WebGL viewer**: no accounts, no backend, opens in the browser; tests check the data files the page actually loads
- **Honest scope**: single sample, small original labels, no MRI cross-sections yet, educational use only and not validated for clinical use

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
