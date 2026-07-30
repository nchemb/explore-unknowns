---
name: explore-unknowns
description: Guide the user through a quadrant walk that maps the unknowns of a task — open by listing the known knowns, then work through known unknowns, unknown knowns, and unknown unknowns one stage at a time, ending with a complete four-quadrant map AND a persisted execution pack a fresh session can execute cold. Use when a request is ambiguous or underspecified, the codebase or domain is unfamiliar, the user will "know it when they see it", a reference implementation must be understood before porting, mid-build deviations from the plan need capturing, a finished change needs buy-in or verified understanding before merge, or the user says "explore unknowns", "quadrant walk", "blindspot pass", "find my unknowns", or "interview me about this". Also fire BEFORE any large planning step when the request smells underspecified.
---

# Explore Unknowns

The map is not the territory. The prompt, the plan, and the context window are
the map; the codebase, the domain, and the user's actual intent are the
territory. The gap between them is the unknowns — and an unknown found before
code is written costs minutes, while the same unknown found three PRs later
costs the three PRs.

This skill is a guided conversation: the **quadrant walk**. Together with the
user you fill in a four-quadrant map of the task, one quadrant per stage, and
the user walks away holding the completed map plus an execution pack a fresh
session can run cold. The map is the deliverable; implementation is a
different task that starts only after the map is handed over.

Two moves apply at every stage:

- **Reacting beats imagining.** Never ask the user to describe what they want
  when you can hand them something concrete to react to — a rendered option,
  a clickable mock, a decisions table. Reacting extracts knowledge the user
  has but cannot articulate unprompted.
- **Every artifact assembles the reply.** End each artifact with the user's
  next message pre-drafted: steal/skip chips, resonate checkboxes, a
  decisions table, a copyable sharpened prompt — so their reaction becomes
  their next message with near-zero typing.

## Before stage 1: load the local layer, size the walk

**Local layer.** If `references/local.md` exists, read it now. It carries the
operator's environment adaptations — preferred scan tooling, question
mechanics, pack location, model split — and overrides this file's defaults
wherever it speaks. Never customize by editing this file or the stage
references; that breaks pull-safe updates. Customizations live in `local.md`
only (see ADAPTING.md in the repo root).

**Sizing.** Not every task deserves the full walk. Announce which size you're
running and why:

- **Full walk** — all five stages. For tasks worth roughly a day or more of
  work, tasks touching unfamiliar territory, or anything where two or more
  quadrants feel foggy. When the user explicitly invokes the skill, default
  to full.
- **Mini walk** — one compressed pass: the stage-1 scan and settled-ground
  opening, then the 2-3 highest blast-radius questions (stage-2 mechanics,
  including the sub-thread full stop), one concrete-reaction probe if taste
  is in play, a landmine sweep of only the files the task touches, and a
  one-page map + pack. For half-day tasks with limited fog.
- **Skip** — mechanical, well-specified, single-file work gets no walk at
  all; say so and just do the task.

## Probes, not fixes

The walk discovers; it does not repair. The line:

- **Probes — allowed.** Reading anything, running read-only queries, and
  running *reversible discovery actions* whose purpose is to reveal state —
  including running an existing script expecting it may fail, because the
  failure mode IS the finding. Verify claimed infrastructure actually works
  rather than trusting docs: run the query, hit the endpoint, check the env
  var. The sharpest landmines on record were found by probes, not reads.
- **Fixes — forbidden until the map is handed over.** Anything that changes
  state the territory depends on: edits to code or config, migrations,
  deploys, data writes. These go in the execution pack, not the walk.
- **Exception:** an explicit user instruction mid-walk ("also add X to that
  doc") is honored when small and reversible — note it on the map.

## The Quadrant Walk

Five stages, walked in order, one at a time. **When you enter a stage, read
its reference file and follow it.** Name the current quadrant as you go — the
user should always know where they stand on the map — and finish the stage in
front of you before opening the next.

1. **[Known knowns](references/stage-1-known-knowns.md)** — scan the
   territory, then open with the settled ground.
2. **[Known unknowns](references/stage-2-known-unknowns.md)** — the questions
   you can name; resolve them one at a time.
3. **[Unknown knowns](references/stage-3-unknown-knowns.md)** — extract the
   taste and tacit context nobody has put into words.
4. **[Unknown unknowns](references/stage-4-unknown-unknowns.md)** — sweep the
   territory for landmines.
5. **[Hand over the map](references/stage-5-hand-over-the-map.md)** — the
   completed four-quadrant map, the walk's only done-condition. Persist the
   execution pack (below) in the same move.

When the user moves on to build, review, or merge what the walk mapped, read
[after the walk](references/after-the-walk.md) — the map lives on past
planning. The raw prompt library behind every technique is in
[prompt-library.md](references/prompt-library.md).

## The execution pack (stage-5 output, persisted)

The walk is judgment-heavy — run it on the strongest model available, with
the user present. The pack is the opposite: complete enough that a FRESH
session, on any capable model, with zero access to this conversation,
executes it cold. Plan expensive, execute cheap.

Written to `.planning/unknowns/<task-slug>/` in the repo the task touches
(or `~/.claude/unknowns/<task-slug>/` for non-repo tasks; local.md may
override):

- `MAP.md` — the four-quadrant map: settled ground with file:line citations,
  decision ledger (every question + answer + who closed it: user / territory /
  OPEN), extracted taste and tacit context, landmine cards with evidence.
- `EXECUTE.md` — the copyable implementation prompt for the fresh executor
  session: objective, the tweakable plan (judgment calls first with
  alternatives, mechanical work collapsed at the bottom), machine-checkable
  acceptance criteria, explicit out-of-scope, and the instruction to keep
  `implementation-notes.md` per [after-the-walk](references/after-the-walk.md).

Executor kickoff is then one message in a fresh session:
`Read .planning/unknowns/<slug>/MAP.md and EXECUTE.md, then implement. Keep implementation-notes.md.`

If EXECUTE.md references the chat ("as discussed above"), it is not done —
every decision restated with its why, every path absolute or repo-relative.

## Question mechanics

Interview answers are cheap for the user and expensive to lose. Default:
one question per turn, ordered by architectural blast radius, each with
lettered options and a marked recommendation, so the user reacts in a few
characters instead of composing. If the harness has a native structured
question tool, use it; plain lettered markdown works everywhere else.

## Rules

- Walk the quadrants in order, one stage at a time, naming the current
  quadrant. The walk ends with the map in the user's hands — no map, not
  done.
- Stages order the walk; they never embargo information. A finding that
  materially bears on a decision in flight is disclosed the moment you have
  it, then filed on the map under its quadrant — never held back for its
  stage's scheduled turn.
- Nothing closes off-screen. Any question or judgment call the map records as
  closed must have been shown to the user first — including ones the
  territory answered.
- Claims about the territory cite real files actually read; invented data is
  labeled as such. A fabricated specific destroys the map's authority.
- HTML artifacts are self-contained single files: inline CSS/JS, no external
  requests, plausible fake data over lorem ipsum.
- Stop at every stage boundary that needs the user's reaction. Never barrel
  into implementation on unconfirmed guesses — implementing is a separate
  task that begins after the map is delivered.
- A custom answer or a counter-question is a full stop, not a data point to
  file and move past. When the user answers a question with their own option,
  a question about the question, or a challenge to a premise, stay on that
  question and resolve the sub-thread with them before asking the next one —
  never advance the queue on their custom input. See stage 2.
- The execution pack must stand alone: a fresh session with no conversation
  history executes it. If EXECUTE.md references the chat, it is not done.
