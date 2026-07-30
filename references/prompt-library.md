# Prompt Library

The raw prompt patterns from Thariq Shihipar's *"A Field Guide to Fable:
Finding Your Unknowns"* ([thread](https://x.com/trq212/status/2073100352921215386),
Jul 2026), organized by phase. All credit for these patterns to the original;
they're preserved here because the walk's techniques are distilled from them —
use them as templates when the matching technique fires.

## Pre-implementation

### Blindspot pass (unknown unknowns)
Use the literal words "blindspot pass" and "unknown unknowns". Give context on who you are
and what you know.

- "I'm working on adding a new auth provider but I know nothing about the auth modules in
  this codebase. Can you do a blindspot pass to help me figure out my relevant unknown
  unknowns and help me prompt you better."
- "I don't know what color grading is but I need to grade this video. Can you teach me to
  understand my unknown unknowns about color grading, so that I can prompt better?"

### Brainstorms and prototypes (unknown knowns — "know it when I see it")
Identify and verbalize unknown knowns early — finding them during implementation is
expensive. Start almost every session with an exploration/brainstorm phase to set scope.

- "I want a dashboard for this data but I have no visual taste and don't know what's
  possible. Make me an HTML page with 4 wildly different design directions so I can react
  to them."
- "Before wiring anything up, make a single HTML file mocking the new editor toolbar with
  fake data. I want to react to the layout before you touch the real app."
- "Here's my rough problem: users churn after onboarding. Search the codebase and
  brainstorm 10 places we could intervene, from cheapest to most ambitious. I'll tell you
  which ones resonate."

### Interviews (known unknowns)
After brainstorming, give context about the problem to guide the questions.

- "Interview me one question at a time about anything ambiguous, prioritize questions where
  my answer would change the architecture."

### References (when you can't describe what you want)
The absolute best reference is source code — point at the folder, even in another language.
Diagrams, docs, pictures also work.

- "This Rust crate in vendor/rate-limiter implements the exact backoff behavior I want.
  Read it and reimplement the same semantics in our TypeScript API client."

### Implementation plans
Focus review on the parts most likely to change: data models, type interfaces, UX flows.

- "Write an implementation plan in HTML, but lead with the decisions I'm most likely to
  tweak: data model changes, new type interfaces, and anything user-facing. Bury the
  mechanical refactoring at the bottom, I trust you on that part."

## During implementation

### Implementation notes
New session for the build; pass the artifacts (spec + prototype) into the prompt.

- "Keep an implementation-notes.md file. If you hit an edge case that forces you to deviate
  from the plan, pick the conservative option, log it under 'Deviations', and keep going."

## Post-implementation

### Pitches and explainers (buy-in)
- "Package the prototype, the spec, and the implementation notes into a single doc I can
  drop in Slack to get buy-in. Lead with the demo GIF."

### Quizzes (verify your own understanding before merge)
Only merge after passing the quiz perfectly.

- "I want to make sure I understand everything that's happened in this change. Give me a
  HTML report on the changes for me to read and understand with context, intuition, what
  was done, etc. and a quiz at the bottom on the changes that I must pass."

## The core framing

- Known knowns: what's in the prompt — what you tell the agent you want.
- Known unknowns: what you haven't figured out yet, but know you haven't.
- Unknown knowns: so obvious you'd never write it down, but you'd recognize it on sight.
- Unknown unknowns: what you haven't considered at all. Do you know how good something can be?

Too specific → the agent follows instructions even when a pivot is right. Too vague → the
agent fills gaps with industry best practices that may not fit. Every explainer, brainstorm,
interview, prototype, and reference is a cheap way to find out what you didn't know before
it gets expensive to fix.
