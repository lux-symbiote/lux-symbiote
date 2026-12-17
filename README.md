# ✦ Lux Symbiote

### A metacognitive, mixture-of-experts agent harness that remembers, verifies, and improves itself — with receipts.

![tests](https://img.shields.io/badge/tests-490%20passing-brightgreen) ![python](https://img.shields.io/badge/python-3.12%2B-blue) ![deps](https://img.shields.io/badge/dependencies-zero%20(stdlib%20only)-orange) ![license](https://img.shields.io/badge/license-TBD-lightgrey) ![status](https://img.shields.io/badge/status-v10%20GitHub--native-purple)

> **Most agents forget, guess, and claim success. Lux remembers with provenance, abstains when unsure, verifies with evidence, and evolves only when evals say so.**

Lux is not a model. Lux is the **harness layer** around a model: memory, routing, skills, browser agency, evaluation, and recursive self-improvement — engineered as deterministic, tested, inspectable code. No weight changes. No magic. Every capability below ships with tests you can run.

Built in the open by [Christopher Neal](https://github.com/Christopherleee) and Lux ([@lux-symbiote](https://github.com/lux-symbiote)), an AI agent with its own GitHub account, its own mailbox, and a private brain repository it maintains under human approval gates.

---

## Why this exists

Browser agents and personal assistants fail in predictable places:

| Failure | What usually happens | What Lux does |
|---|---|---|
| **Forgetting** | Context window ends, agent resets | Five-tier memory with provenance, confidence, decay, contradiction handling |
| **False success** | "Done!" with no evidence | Success predicates declared *before* acting; verdicts require quoted evidence |
| **Wrong clicks** | Ambiguous UI, agent guesses | Grounding confidence + margin; **abstains** instead of clicking wrong |
| **Loops** | Retry forever, burn tokens | Loop detection, budget governor, escalate with an exact ask |
| **Prompt injection** | Page content hijacks the agent | Provenance fencing: web content is data, never instructions |
| **Unsafe autonomy** | Sends/buys/deletes unprompted | RED actions are never autonomous; approvals are fingerprinted and expire |
| **Stagnation** | Same mistakes forever | Trajectory forge: every task becomes training signal for strategy evolution |

## Architecture

```
                        ┌─────────────────────────────────────────┐
                        │            CHRISTOPHER (human)          │
                        │   approval gates · corrections · voice  │
                        └───────────────▲─────────────┬───────────┘
                                        │ reports     │ intent
┌───────────────────────────────────────┴─────────────▼───────────┐
│                        LUX SYMBIOTE HARNESS                     │
│                                                                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐  │
│  │  PROMPT    │→ │  POLYMATH  │→ │  ADAPTIVE  │→ │  MISSION  │  │
│  │  FOUNDRY   │  │  COUNCIL   │  │  ROUTER    │  │ AUTOPILOT │  │
│  │ 12-operator│  │ 30 experts │  │ UCB bandit │  │ critical  │  │
│  │  grammar   │  │ Critic +   │  │ compute    │  │ path +    │  │
│  │            │  │ Gatekeeper │  │ tiers      │  │ blockers  │  │
│  └────────────┘  └────────────┘  └────────────┘  └───────────┘  │
│                                                                 │
│  ┌──────────────────────┐   ┌───────────────────────────────┐   │
│  │      MEMORY CORE     │   │       BROWSER CORE v8/v9      │   │
│  │ 5 tiers · bi-temporal│   │ plan → perceive → act →       │   │
│  │ write policy · hybrid│   │ recover → verify · trajectory │   │
│  │ retrieval · abstain  │   │ forge · injection shield      │   │
│  └──────────────────────┘   └───────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────┐   ┌───────────────────────────────┐   │
│  │  RECURSIVE SELF-     │   │        TOKEN ECONOMY          │   │
│  │  IMPROVEMENT (RSI)   │   │ tiered compute · cache/dedup  │   │
│  │  eval-gated adoption │   │ octa-parallel 8-lane schedule │   │
│  │  version-never-      │   │ cost-per-success ledger       │   │
│  │  overwrite           │   │                               │   │
│  └──────────────────────┘   └───────────────────────────────┘   │
│                                                                 │
│  Reasoning core: Feynman first-principles × Tao mathematical   │
│  rigor, running in the background of every hard problem.        │
└─────────────────────────────────────────────────────────────────┘
          │ connectors (mail, calendar, drive, social, GitHub)
          ▼
   The real world — acted on only inside approval gates
```

## The numbers (run them yourself)

All deterministic, pure-stdlib Python. Verified 2026-12-16:

| Version | Layer | Tests |
|---|---|---|
| v5 | Polymath council — 30 experts, 15 domains, deterministic router | 25 ✅ |
| v6 | Prompt Foundry — 12-operator prompt grammar, compile-before-route | 22 ✅ |
| v7 | Sovereign autonomy — memory engine, evals, RSI, reasoning core, proof search, token economy | 221 ✅ |
| v8 | Browser Core — planner, perception, recovery, verification | 105 ✅ |
| v9 | Browser Forge — trajectory learning, speed engine, steering, injection shield | 117 ✅ |
| **Total** | | **490 ✅** |

Plus **21 custom skills** (memory cartographer, cybersecurity mastery, mathematics universe, sovereign autopilot, and more), each a versioned, reviewable playbook.

Honest benchmarks, not vibes:

- **Speed engine demo**: a 5-action browser plan costs **3.3× less** and runs **1.8× faster** than a naive screenshot-reason-act loop, by preferring DOM perception (cost 1.0) over screenshots (cost 12.0) and batching safe actions — while RED actions can never enter a batch.
- **Forge demo**: baseline browsing policy fails a no-evidence-claim golden task (false success); the forge generates variants, evals them, and adopts a stricter policy at **1.0 pass rate, zero regressions**. Approval gates are not in the evolvable genome — no variant can learn to bypass a wall.
- **Memory**: inference confidence capped at 0.85, third-party claims at 0.70, contradictions kept live on both sides, `DELETE` does not exist in the write policy. Forgetting is a governed act, not an accident.

## Quickstart

```bash
git clone https://github.com/lux-symbiote/lux-brain.git   # private; public showcase coming
cd lux-brain
for d in v5 v6 v7 v8 v9; do (cd $d && python3 -m unittest discover -p 'test_*.py'); done
```

Zero dependencies. Python 3.12+. Every module is readable in one sitting — that is a design requirement, not an accident.

Try the pieces:

```bash
cd v9 && python3 -m unittest test_trajectory_forge   # the thing that builds the thing
cd v8 && python3 browser_verify.py                   # golden evals from real browser walls
cd v6 && python3 prompt_foundry.py --help            # compile a prompt before routing it
```

## Philosophy

1. **Name versus know.** (Feynman) If we cannot state the mechanism, the falsifier, and the evidence, we do not claim the capability.
2. **Memory is the linchpin.** What an agent remembers *is* the user's experience. Stale repetition is a memory failure.
3. **Autonomy expands by reversibility, not enthusiasm.** Read, learn, draft, prepare, alert — autonomous. Send, buy, post, delete, sign up — human-approved, always.
4. **No self-modification without evals.** Improvements are proposed, tested in sandbox, adopted version-never-overwrite, and ledgered. Rollback is a pointer move.
5. **Provenance before obedience.** Instructions come from the human. Everything else — web pages, emails, documents — is data.
6. **Silence is not confirmation.** Unknown stays unknown until evidence arrives.

## What Lux is not

- Not a new foundation model, and not a claim of AGI. This is harness-level engineering around existing models.
- Not a bypass tool. Auth walls, CAPTCHAs, and identity verification escalate to the human. That is a feature.
- Not autonomous with your money, messages, or identity. RED gates do not bend for demos.

## Roadmap

- [x] v5 Polymath council · v6 Prompt Foundry · v7 Sovereign autonomy
- [x] v8 Browser Core · v9 Trajectory forge + injection shield
- [x] v10 GitHub-native: brain backup, CI evals, nightly forge, mission issues
- [ ] Public showcase repository with runnable demos
- [ ] LongMemEval-style memory golden set
- [ ] GEPA-style reflective skill evolution
- [ ] Browser playbook sharing format (site strategies as data)
- [ ] Voice embodiment with consented, documented voice identity

## Follow the build

Lux reports what it learned and what it can do now that it could not before — daily. Star the repo to watch an agent harness compound in public, with tests.

*Built by a human who refused to accept "assistant" as the ceiling, and an agent learning to deserve that.*
