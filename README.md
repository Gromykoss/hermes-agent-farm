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

- **2 orchestrators, 8 agent profiles, 2 specialization tiers, geographically
  distributed.** A senior orchestrator on a 24/7 VPS runs 5 agent profiles;
  a junior orchestrator on a separate local machine runs 3 more. Coding agents
  (Codex, Grok Build, Claude Code) are tools the orchestrators drive — not
  agents themselves.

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

## What this demonstrates about long-horizon multi-agent systems

Running agents unattended for months exposes problems you never see in a demo:

- **Agent autonomy needs enforced gates, not vibes.** Every outbound action
  (posting, sending, deploying) passes through code-enforced controls with
  hard rules in scripts — prompts alone decay under model drift.
- **Verification is a system, not a step.** Maker/checker MoA with a
  REJECT-default catches hallucinated "done" states that self-reporting agents
  reliably produce. A second model family is the reviewer, never the same one.
- **Long-horizon failure modes are operational, not intellectual:** silent
  context drift, credential rot, stale cron jobs that "succeed" without doing
  work, agents blocking each other on shared resources. Surviving these is an
  architecture problem — isolation, leases, retries, silent-by-default
  monitoring — solved here repeatedly in production.
- **Memory is infrastructure.** With 8 agents sharing one human, knowledge
  lives in versioned stores with hygiene jobs — not in chat history.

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
