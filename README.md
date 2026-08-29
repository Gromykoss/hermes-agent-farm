# Hermes Agent Farm

Production multi-agent system: 1 operator agent + 6 project profiles + a junior
operator node, running autonomously on a single VPS. Every artifact the agents
produce passes an independent verification loop before it ships.

![farm demo](hermes-farm-demo.gif)
*(44s terminal demo — live service list, cron fleet, MoA presets; video: `hermes-farm-demo.mp4`)*

## Architecture

```
                    ┌─────────────────────────────┐
                    │   Sergey G. (human)         │
                    │   Telegram / approvals      │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   Hermes Operator           │
                    │   infrastructure, security, │
                    │   cross-profile verification│
                    └──────────────┬──────────────┘
                                   │  Buzz relay (Nostr-based agent-bus)
        ┌──────────┬───────────┬───┴────────┬───────────┬──────────┐
        │          │           │            │           │          │
   ┌────▼───┐ ┌────▼───┐ ┌─────▼────┐ ┌─────▼────┐ ┌────▼───┐ ┌────▼───┐
   │profile │ │profile │ │ profile  │ │ profile  │ │profile │ │profile │
   │  A     │ │  B     │ │  C       │ │  D       │ │  E     │ │  F     │
   └────┬───┘ └────┬───┘ └────┬─────┘ └────┬─────┘ └────┬───┘ └────┬───┘
        │          │          │            │           │          │
        └──────────┴──────────┴─────┬──────┴───────────┴──────────┘
                                    │
                          ┌─────────▼─────────┐
                          │  Shared services   │
                          │  • cron fleet (29) │
                          │  • MoA verification│
                          │  • message router  │
                          └───────────────────┘
```

- **1 operator** — infrastructure, security audits, cross-profile fact-checking
- **6 project profiles** — each owns one project end-to-end (content, crypto
  signals, ops automation), isolated context, isolated credentials
- **Junior node** — second operator on a separate machine, tasks come directly
  from the human, reports are verified by the operator

## Key mechanisms

**MoA (Mixture of Agents) verification.** Tasks run maker → checker: a
different model family reviews the maker's output; an aggregator merges
verdicts. Default is REJECT — work ships only when the checker confirms it.
This catches silent drift and hallucinated "done" states.

**Cron fleet (29 autonomous jobs).** Nightly routines, content pipelines, KPI
reports, governance audits, watchdogs. Jobs are designed *silent by default*:
they only emit output when something changed or something is wrong.

**Message router.** A relay-based bus routes mentions between agents. Outbound
requests from agents are written through the router (agents have no direct
write access to each other) — every transfer is logged, delivery is verified.

**Governance audit (8 layers).** Periodic audit across: canon → norms →
execution → instructions → context → files → results → evaluation. Findings
become either auto-fixable (allowlist) or reported to the human.

**Failure classification.** Every error is classified before response
(REASONING / TOOL / MEMORY / ORCHESTRATION / EVALUATION / COST) with a defined
recovery path per class. Incidents land in a scorecard.

## Cost engineering

Model routing by task class: cheap fast models for routine ops, stronger
models for coding and review. Off-peak scheduling for heavy jobs. Result:
~9x reduction in LLM spend versus single-model baseline, with quality guarded
by MoA instead of by model size.

## What is public

- [Alikhan](https://github.com/Gromykoss/Alikhan) — WhatsApp AI agent running a
  real construction operation (14 report tables, 837 work orders processed)
- [rab9-crypto-bot](https://github.com/Gromykoss/rab9-crypto-bot) — crypto
  trading signals with AI analysis (production)
- [hermes-skills-public](https://github.com/Gromykoss/hermes-skills-public) —
  production agent skills in battle-report format

Client-project internals stay private. This README describes architecture
only — no credentials, no client paths, no runtime data.

## Contact

Sergey G. — [github.com/Gromykoss](https://github.com/Gromykoss) ·
gromyko.ss@icloud.com · [@gromykoss](https://t.me/gromykoss)
