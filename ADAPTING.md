# Adapting explore-unknowns to your setup

The core files (SKILL.md + references/stage-*.md) are pull-safe: never edit
them to customize. Everything environment-specific lives in
`references/local.md` — untracked by git, loaded by the skill before stage 1,
and authoritative wherever it speaks.

Copy the template and fill in what applies:

```bash
cp references/local.md.example references/local.md
```

## What belongs in local.md

| Section | What it overrides | Examples |
|---|---|---|
| Scan tooling | How stage-1/stage-4 sweeps run | "Use the code-graph MCP on indexed repos, parallel read-only subagents elsewhere" |
| Question mechanics | How stage-2 questions render | "Always use the harness's native question tool with a marked recommendation; never free-text asks" |
| Pack location | Where stage-5 persists | "Monorepo: packs go in `docs/planning/unknowns/` instead" |
| Model split | Who walks, who executes | "Walk on the frontier model; packs must be executable by the mid-tier model" |
| House conventions | Anything the walk should respect | "Our repos ban committing planning files — pack goes to `~/notes/` instead" |

## A real filled example

The fork author's own local.md (secrets and machine paths removed):

```markdown
# local.md — this machine's walk adaptations

## Scan tooling
Prefer GitNexus (code-graph MCP) for stage-1 and stage-4 sweeps on indexed
repos — `query` for execution flows, `context` for callers/callees, `impact`
for blast radius. Check index freshness first; stale → reindex or fall back
to parallel Explore subagents. Unindexed/markdown repos: targeted greps +
probes beat graph tooling.

## Question mechanics
Always the native AskUserQuestion tool: lettered options, recommendation
first and marked "(Recommended)". Multi-question calls only when the
questions are independent; sub-thread full stop applies regardless.

## Pack location
Repo tasks: `.planning/unknowns/<slug>/` (committed — planning artifacts are
tracked here). Non-repo tasks: `~/.claude/unknowns/<slug>/`.

## Model split
Walks run on the strongest available model. EXECUTE.md must be runnable by
a mid-tier model in a cold session: no chat references, decisions restated
with their why, absolute or repo-relative paths only.
```

## Contributing upstream vs keeping local

If an adaptation would help everyone (a new probe pattern, a better stage
technique), PR it against the core files. If it encodes YOUR environment
(tool names, paths, team rules), it stays in local.md. The test: would a
stranger's walk improve with this line? Core. Only yours? Local.
