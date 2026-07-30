# explore-unknowns

**A quadrant walk for AI coding agents: map a task's unknowns before you build,
and walk away with an execution pack any fresh session can run cold.**

The prompt, the plan, and the context window are the map; the codebase, the
domain, and your actual intent are the territory. The gap between them is the
unknowns — and an unknown found before code is written costs minutes, while
the same unknown found three PRs later costs the three PRs.

This skill turns that into a guided conversation with your agent. Five stages,
one per quadrant, ending with a persisted map + implementation prompt:

| Quadrant | What it holds | How the walk gets it |
|---|---|---|
| Known knowns | The settled ground | Agent scans the territory first, opens with facts + citations |
| Known unknowns | Questions you can name | Interview, one question per turn, blast-radius order, recommendation attached |
| Unknown knowns | Taste you can't articulate | Concrete samples to react to — "reacting beats imagining" |
| Unknown unknowns | Landmines nobody asked about | Adversarial sweep of every file the task touches, evidence-backed cards |

## What it caught on its first documented run

A freshly built content-pipeline skill, stress-tested with a full walk before
run #1 ([full case study](examples/reel-script-walk.md)):

- **8 landmines, 2 fatal** — a wrong database project ID (with orphaned RPCs
  that made the pre-flight check pass, then runtime-error), and a dead
  embedding-API quota discovered by *probing* (running an existing backfill
  script and watching it 429).
- A silently-dead nightly cron, a vector index blind to 80% of its corpus,
  and an env file pointing at the wrong database.
- Two design branches reversed by user counter-questions the skill's
  full-stop rule refused to steamroll past.
- Taste extracted via a 4-register sample the user picked from in seconds —
  producing a design principle no direct question would have surfaced.

Cost: ~30 minutes. Cost of finding the same things in run #1: a confusing
failure, a debugging session, and a script grounded on week-old data.

## Install

Works with any harness that supports [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)
(Claude Code, compatible CLIs/IDEs):

```bash
git clone https://github.com/nchemb/explore-unknowns ~/.claude/skills/explore-unknowns
```

Then in a session:

```
/explore-unknowns <the task you're about to start>
```

or say "quadrant walk", "blindspot pass", "find my unknowns", "interview me
about this".

## How a walk feels

1. **Known knowns** — the agent scans first (parallel subagents / code graph),
   then opens with what's already settled, cited, and flags what it's merely
   assuming. Load-bearing findings are disclosed immediately, never held for
   their stage.
2. **Known unknowns** — one question per turn, biggest blast radius first,
   lettered options + a recommendation. **Your counter-question is a full
   stop:** the agent resolves your pushback before advancing the queue —
   custom answers are the highest-value input the walk gets.
3. **Unknown knowns** — the agent hands you something concrete to react to
   (four incompatible renderings of the same thing, a mock, a sample file)
   plus deliberate probes: who consumes this, where does it run, what does
   done look like.
4. **Unknown unknowns** — an evidence-backed landmine sweep: things that bite
   silently, unwritten conventions, and *why the last attempt at this died*.
5. **Hand over the map** — the four quadrants as one artifact, plus the
   execution pack.

## The execution pack (what makes this fork different)

The walk is judgment-heavy — run it on your strongest model, with you present.
Execution is mechanical — the pack makes it runnable by any capable model in a
fresh session with zero chat history. Plan expensive, execute cheap.

Stage 5 persists to `.planning/unknowns/<task-slug>/`:

- `MAP.md` — four quadrants, decision ledger (every question + who closed it),
  landmine cards with evidence
- `EXECUTE.md` — standalone implementation prompt: judgment calls first with
  alternatives, mechanical work collapsed, machine-checkable acceptance
  criteria, explicit out-of-scope

Kick off the build later with one paste:

```
Read .planning/unknowns/<slug>/MAP.md and EXECUTE.md, then implement. Keep implementation-notes.md.
```

## Sizing

Full walk for day-plus or foggy tasks. **Mini walk** (scan → top-3 questions →
one taste probe → landmine sweep → one-page map) for half-day tasks. Skip for
mechanical work — the skill says so instead of ritualizing.

## Probes, not fixes

During a walk the agent may read anything and run *reversible discovery
actions* — including running an existing script expecting it might fail,
because the failure mode is the finding. It may not change state the
territory depends on. Fixes go in the pack. This line is what lets the walk
find "the API quota is dead" without becoming an unplanned refactor.

## Customizing

Your environment adaptations (scan tooling, question UI, pack location, model
split) live in `references/local.md` — untracked, pull-safe, never edit the
core files. Template: `references/local.md.example`. Guide: [ADAPTING.md](ADAPTING.md).

## Lineage & credits

- **Ideas:** Thariq Shihipar's *"A Field Guide to Fable: Finding Your
  Unknowns"* ([thread](https://x.com/trq212/status/2073100352921215386)) —
  the four-quadrant framing and the raw prompt patterns, preserved in
  [references/prompt-library.md](references/prompt-library.md).
- **Base skill:** forked from [dzhng/skills](https://github.com/dzhng/skills)
  `explore-unknowns` (MIT) — the five-stage walk structure and stage
  references.
- **This fork adds:** the persisted execution pack + plan-expensive/execute-cheap
  split, walk sizing (full/mini/skip), the probes-not-fixes rule, the
  sub-thread full-stop rule in stage 2, the local adaptation layer, and a
  documented real-world case study.

## License

MIT — see [LICENSE](LICENSE).
