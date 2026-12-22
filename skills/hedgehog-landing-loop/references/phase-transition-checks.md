# Phase Transition Checks

Open this file when a layer is verified and the next phase is about to start, or Stage 2 is about to begin.

## Phase Transition Checks

Before `landing-builder`'s Stage 2 starts, confirm Stage 1's subject/
audience/job statement has been shown to and confirmed by the user — not
just drafted. This is the cheapest point in the whole chain to correct
the core framing (nothing downstream exists yet); every stage after it
inherits that framing silently, and by the time copy is reviewed at
Stages 4–5, a wrong framing means unwinding several committed stages via
the Correction Protocol instead of one free revision here. If Stage 1
was run by a delegated `landing-builder` subagent instance, the
confirmation reaches it as a relay from the orchestrating session — see
The Loop above for the provenance statement that relay must carry.

Before Stage 5 starts, confirm Stage 4's headline has been presented to
and locked by the user, not just drafted — the page's section copy is
written against whichever headline is locked at Stage 4, so an unlocked
headline means the copy written against it is provisional too. Both
checkpoints run inside `landing-copywriter`'s own session, since it owns
both stages.

Before Stage 6 starts, confirm Stage 5's full section copy has been
presented to, locked by the user, and passed its AI-tell self-check —
Stage 6's traceability check reads confirmed, self-checked copy, not a
draft still awaiting review or still carrying an open finding.

Before Stage 7 starts, confirm:

- Stage 6 resolved clean, not with an open finding — a chain that hasn't
  cleared Stage 6 never reaches Stage 7; an open finding routes back to
  the stage it names.
- `hedgehog status` shows the `sequence` task `complete` (Stages 1–5's
  commits have landed).

Before `landing-builder`'s Stage 1 starts, confirm planning intake's
Confirm & Lock has held and its commit has landed. If not, stop and ask.

Before the Polish Loop starts, confirm `hedgehog status` shows the
`artifact` task `complete` — `landing-builder`'s initial build has
landed. The Polish Loop never opens against an unbuilt or partially
built page.
