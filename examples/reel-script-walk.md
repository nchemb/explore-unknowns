# Case study: stress-testing a freshly built pipeline skill (2026-07-30)

A real full walk, lightly redacted (project IDs, secrets, and account IDs
removed). Context: the operator had just finished building a content-pipeline
skill — research-grounded short-video script generation wired to a Supabase
analytics database, a voice-profile engine, and a downstream video-cut
pipeline. It looked done. The walk ran BEFORE its first real invocation.

Total walk time ≈ 30 minutes. Verdict up front: **the design survived; the
plumbing didn't.** Run #1 would have died twice.

## Stage 1 — known knowns

The agent scanned before speaking: read the skill and every file it
referenced, then *probed* the infrastructure the skill assumed — listed the
database's actual tables, checked function signatures, checked env vars,
checked data freshness. The opening message delivered the settled ground
with citations plus four landmines found by the scan:

1. **Wrong database project ID baked into the skill** — inherited from an
   older skill it replaced. Nasty twist: the wrong project carried *orphaned
   copies* of the search RPCs, so a "does the RPC exist?" pre-flight passed —
   then any real call would runtime-error on the missing table.
2. **The embedding API key wasn't in the shell env** (it lived in another
   project's `.env.local`).
3. **Freshness assumption false** — the skill assumed a nightly sync cron;
   the data was 6-7 days stale. The cron was configured but silently dead.
4. **The vector index was 80% blind** — most of the corpus had no embeddings,
   so semantic search saw a fifth of the data.

Lesson the case study exists to teach: **none of these are visible by reading
the skill.** They surfaced because stage 1 probes the territory instead of
trusting the doc.

## Stage 2 — known unknowns (and two reversals)

Questions went one per turn, blast-radius first, each with a recommendation:

- **Sync ownership** → user decided the skill triggers the sync itself when
  data is stale >24h.
- **Embedding backfill** → "run it once now." The agent ran the existing
  backfill script as a *probe* — and it failed with a quota error: **the
  embedding provider's account was dead.** The deepest landmine of the walk,
  found only because probes are allowed to fail informatively.
- **Sub-thread full stop #1:** asked which URL types the "base it on this
  post" mode should support, the user answered with a counter-question —
  "doesn't the database already have this data?" They were right. An entire
  planned scraping-and-cookies branch died; the mode became a
  database-first lookup.
- **Sub-thread full stop #2:** the quota failure raised "where do embeddings
  come from now?" The user challenged the premise twice ("nothing should be
  through API keys", "doesn't the database handle this?"). Staying on the
  sub-thread — instead of advancing the queue — surfaced that the database
  platform ships a **built-in embedding model**, keyless. That reversed the
  agent's own earlier recommendation (self-hosting the model), and became
  the walk's biggest architectural decision: migrate to the DB-native
  embedder, re-embed the corpus, kill the dead key entirely.

## Stage 3 — unknown knowns

The agent wrote the same script beat in **four incompatible registers**
(tight declarative / loose rant / story cold-open / numbered economy, all
with clearly-fake numbers) and asked which one the user would deliver
verbatim on camera. The user picked one in seconds — a format the skill's
draft had NOT defaulted to.

Two deliberate context probes then extracted the walk's best finding, the
**"80% law"**: the user revealed they never film scripts verbatim — they
iterate to "80% good," then freestyle. That reshaped three parts of the
design (modular droppable beats, an approval gate that stops at 80% instead
of wordsmithing, and a learning loop that diffs script vs. filmed transcript
to close the gap over time). No direct question would have gotten this; the
concrete sample plus a film-habit probe did.

## Stage 4 — unknown unknowns

Systematic sweep of every file the task touches. New cards on top of the
stage-1 finds: an env file in a sibling project pointing at the *wrong
database* (explaining how the wrong-ID disease spread), an unguarded reuse
risk on a comment-keyword automation, an undocumented convention about where
cut artifacts live, and the recorded death-cause of the previous attempt at
this same skill (auto-invocation + heaviness) — kept as a design constraint.

## Stage 5 — the map + pack

Persisted to `.planning/unknowns/reel-script/`:

- `MAP.md` — four quadrants, a decision ledger with who-closed-what
  (user / territory / OPEN), 8 landmine cards with evidence.
- `EXECUTE.md` — standalone build prompt: the embedder migration as tweakable
  judgment calls with alternatives, skill patches, 8 machine-checkable
  acceptance criteria (down to exact `grep -c` and SQL assertions), explicit
  out-of-scope list.

A different session executed the pack cold the same day. The migration
landed; the skill's first real run happened on live data with zero metered
API spend.

## What made the walk earn its time

- **Probes over trust:** 5 of 8 landmines were invisible in the files and
  only appeared by touching the territory (table lists, env checks, one
  deliberately-run failing script).
- **The full-stop rule:** both major design reversals came from user
  counter-questions the queue was forbidden to steamroll.
- **Concrete samples:** the highest-value tacit fact (the 80% law) cost one
  four-option reaction, not an interrogation.
- **The pack split:** the walk ran on a frontier model with the user present;
  the execution ran later, cold, on a different session — and needed nothing
  from the chat.
