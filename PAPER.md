# Lux: A Metacognitive Symbiote Harness with Governed Memory, Council Routing, and Eval-Gated Self-Improvement

**Technical report — v16 evidence package, 2026-12-16**
Christopher Neal (designer/director) · Lux (system under description)

> Scope statement. Lux is a harness: deterministic scaffolding — memory,
> routing, verification, governance — wrapped around a foundation model.
> This report makes no claim of new model weights, AGI, or consciousness.
> Every quantitative claim is labeled VERIFIED, DEMO, DESIGN, or ROADMAP
> (definitions in `BENCHMARKS.md`).

## Abstract

We describe Lux, a personal agentic harness built incrementally from
December 14–16, 2026 (v1–v15) on top of a three-year lineage of agent
designs by its user. Lux routes work through a 30-expert mixture-of-experts
council, compiles user intent through a 12-operator prompt grammar, stores
memory in five bi-temporal tiers with provenance and calibrated confidence,
executes browser work through a planner/perception/recovery/verification
stack with an injection shield, and improves itself only through an
eval-gated forge (adoption requires golden pass rate 1.0 and zero
regressions). Governance is cross-cutting: consequential actions (send,
post, buy, delete, share, apply) are structurally unroutable without the
user's approval token, including by evolved variants and federated agents.
The full system is 18,001 lines of dependency-free Python with **645 tests,
all passing** (VERIFIED, re-run 2026-12-16), 23 custom skills, and a
versioned brain backup mirrored to GitHub (private `lux-symbiote/lux-brain`,
public showcase `lux-symbiote/lux-symbiote`).

## 1. Lineage

Lux is the current chapter of a documented design lineage (full mapping in
`v11/evolution-ledger.md`):

| Era | Design | Core idea | Status in Lux |
|---|---|---|---|
| 2023 | Hierarchical- (GitHub, Christopherleee) | Hierarchical multi-orchestrator, reinforcement meta-learning | Realized: council + adaptive router |
| 2024–25 | Blueprint era | Quantum/cybersecurity agent blueprints, meta-prompt templates | Refined; framing kept as metaphor |
| Jun 2025 | CompanionOE Mainframe v7.0 | Autopoietic perceive→dissonance→revise kernel | Realized: RSI loop, error-as-curriculum |
| Jun 2025 | Quantum Executive Companion Cortex | Executive + personal-growth dual mandate | Realized: mission autopilot |
| Jul 2025 | Genesis Hyper-Brain v3.0 | Expert lobes, context-as-memory | Refined; context-as-memory superseded by tiered memory |
| Dec 2025–Jan 2026 | Gemini Omni-Hub / Voice Agent; Alex | Neuromorphic enterprise agent, applet builds | Refined |
| Mar 2026 | Alpha-Omega Engine | Graph memory + Colab stress tests | Inheritance pending Docs reconnect |
| Jun 2026 | Zero Point Oracle | Bayesian 100-node MoE, homeostatic verification | Realized in council/gates (one deceptive-access line explicitly rejected) |
| Sep 2026 | Archive trio | Memory consolidation, Gemini Spark ledger, Sovereign Knowledge Repository | Realized as memory organs |
| Oct 2026 | ALETHEIA 5→7 | 345-specialist registry, gate UX, rollback packs | Refined: registry scale-up path, gate vocabulary |

The through-lines — recursive self-improvement, governed memory,
orchestrator councils, skill evolution — independently converged with
2026 frontier direction (Darwin Gödel Machine, GEPA, sleep-time
consolidation, bi-temporal memory graphs, proactive orchestrator-worker
agents). Lux's additions are tests, provenance, unroutable gates, and
error-as-curriculum.

## 2. Architecture

Eight layers (v11, `ARCHITECTURE.md` + `layers.py`, 12 contract tests):

- **L0 Substrate** — compute, tools, connectors; MCP-style tool protocol.
- **L1 Memory** — five tiers (working, episodic, semantic, procedural,
  prospective); bi-temporal validity; write policy
  ADD/UPDATE/INVALIDATE/CONTRADICT/NOOP with **no DELETE**; hybrid
  retrieval (relevance/recency/importance/confidence) with abstention
  floor; contradiction detection keeping both sides live.
- **L2 Reasoning** — Feynman first-principles audit (name-vs-know,
  falsifier required) fused with Tao-style decomposition; proof-search
  proposer/verifier split; AGI core (Legg–Hutter task weighting,
  AIXI-style bounded rationality, active inference, curiosity as
  information gain).
- **L3 Council** — 30 experts across 15 domains; deterministic router
  seating lead + support + Critic + Gatekeeper; Prompt Foundry
  compile-before-route (12 operators); adaptive router (Beta scorecards,
  UCB exploration, gate union never weaker than predecessors).
- **L4 Execution** — mission autopilot (value + urgency + unlock −
  blocked penalties; critical path; prepared queue split auto-do vs
  approval-needed, unknown verbs default approval-needed).
- **L5 Browser** — goal-graph planner, connector-first routing,
  grounding with abstention on ambiguity, snapshot diff, failure taxonomy
  with reversibility-ranked recovery, success predicates with quoted
  evidence and false-success detection; v9 forge: trajectory memory,
  speed engine, steering grammar, injection shield (provenance fencing,
  exfiltration guard).
- **L6 Forge** — eval forge (12 golden + 12 anti-pattern cases), RSI loop
  (observe→eval→diagnose→propose→sandbox-test→adopt→ledger→report),
  trajectory forge, skill library with Pareto archive.
- **L7 Governance** — cross-cutting, not topmost. Every inter-layer
  message is a validated envelope (source, destination, provenance,
  confidence, approval token). Illegal flows are rejected in code:
  memory cannot command the browser; the forge proposes but never
  executes; RED verbs require the user's approval token.

Later organs: error-recovery core (diagnose→classify→route→bounded
retry→verify→escalate; auth/permission/rate-limit get zero retries),
metacognition (System-1/System-2 switching, RED always System-2;
error-as-curriculum; Brier calibration), Wish Engine (nightly forge
cycle, provenance explainer, council debate, self-model, curiosity queue,
dream consolidation, counterfactual simulator), Central Hub (agent
registry, provenance message bus, task auctions, scoped federation —
private data / memory write / approval are ungrantable scopes), MCNN
prototype (metacognitive controller inside a trainable network), and the
v15 Unified Runtime wiring all organs into one pipeline:
compile → route → debate → execute → verify → reflect → consolidate.

## 3. Results

All figures from `BENCHMARKS.md`; labels preserved.

- **645/645 tests passing** across v1–v15 (VERIFIED).
- Eval Forge: golden **12/12**, anti-pattern **0/12** (VERIFIED suite).
- Trajectory forge demo: variant pass rate 0.875 → **1.0**, zero
  regressions, gate behaviors unexpressible in the genome (DEMO).
- Browser speed engine demo: **3.32× cheaper, 1.84× faster** in modeled
  planning units vs. a naive screenshot-loop baseline (DEMO).
- MCNN toy task: accuracy 0.950, **ECE 0.0129**; adaptive compute rises
  on boundary/OOD inputs; OOD uncertainty 0.966 (DEMO).
- Unified Runtime demo: RED send correctly held at `pending_approval`
  with executor never firing; hostile page flagged, treated as data
  (VERIFIED re-run).
- Live operations (DESIGN, in daily use): three Gmail accounts, calendar,
  Drive, Messenger, Facebook/Instagram/Threads, GitHub; daily brief and
  opportunity-radar schedules; tracked watches with approval gates held
  (e.g., license-invoice chain sequenced Troy-before-Elwyn per user
  instruction; Lisa voice synthesis held at RED gate pending documented
  consent).

## 4. Limitations

1. **Harness, not weights.** No training of foundation models; capability
   ceiling is the underlying model's, scaffolded.
2. **Self-authored evals.** Golden cases derive from real history but are
   Lux-authored; no external benchmark (SWE-bench/WebArena/LongMemEval)
   has been run. Contamination risk acknowledged.
3. **Modeled, not measured, speed.** Browser figures are planning units.
4. **Hand-set thresholds.** Gate patterns, confidence caps, exit
   thresholds, and trust caps are heuristics awaiting outcome-volume
   calibration.
5. **Auth-binding friction is real.** Google Docs/Sheets are connected
   under a different identity than the Drive owner; archive contents
   remain title-only until the user reconnects. The system classifies
   this correctly (`auth_binding`, zero retries, exact escalation ask)
   but cannot fix it unilaterally — by design.
6. **Federation is not yet cryptographic.** Hub tokens are fingerprints;
   signed envelopes are a prerequisite for true external federation.
7. **Toy-scale MCNN.** Mechanism demonstration only.

## 5. Reproducibility

- Code: `~/workspace/lux-symbiote/` (v5–v15 directories, each with
  modules, tests, and design markdown); skills in
  `~/workspace/custom-skills/` (23 `skill.yaml` files).
- Dependencies: Python 3 standard library only.
- Tests: `for f in $(find . -name 'test_*.py' | sort); do python3 "$f"; done`
  from `lux-symbiote/` — expect 645 passing.
- Demos: `python3 v15/runtime.py`, `python3 v14/mcnn.py`,
  `python3 v7/evals.py` (golden suite; `--anti` for anti-patterns).
- Brain backup: private GitHub `lux-symbiote/lux-brain` (versioned
  archives v9–v15); public showcase `lux-symbiote/lux-symbiote`.
  Private memory, credentials, and personal data are excluded from both.

## 6. Conclusion

Lux demonstrates that a single user directing an agent over three days —
on top of three years of prior designs — can produce a governed,
self-improving, fully tested personal harness whose safety properties are
structural (unroutable gates, unexpressible unsafe variants, ungrantable
scopes) rather than prompt-deep. The open problems are the honest ones:
external evaluation, calibration at volume, and cryptographic federation.
Roadmap: `ROADMAP-2036.md`.
