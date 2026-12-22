# Phase Transition Checks

Open this file when a layer is verified and the next phase is about to start, or Stage 2 is about to begin.

## Phase Transition Checks

Before Stage 2 starts, the user has confirmed Stage 1's subject/audience/job
statement (not just seen a draft). This is the cheapest point to correct
the framing, since every later stage inherits it and a late fix unwinds
committed stages via the Correction Protocol. A delegated `landing-builder`
receives the confirmation as a relay carrying the provenance statement
`hedgehog-landing-loop`'s "The Loop" specifies.

Before Stage 5 starts, the user has locked Stage 4's headline; the copy is
written against it. Both checkpoints run inside `landing-copywriter`'s
session.

Before Stage 6 starts, the user has locked Stage 5's full section copy and
it has passed its AI-tell self-check, so Stage 6 reads confirmed copy.

Before Stage 7 starts, confirm:

- Stage 6 resolved clean, not with an open finding — a chain that hasn't
  cleared Stage 6 never reaches Stage 7; an open finding routes back to
  the stage it names.
- `hedgehog status` shows the `sequence` task `complete` (Stages 1–5's
  commits have landed).

Before Stage 1 starts, planning intake's Confirm & Lock has held and its
commit has landed; otherwise stop and ask.

Before the Polish Loop starts, `hedgehog status` shows the `artifact` task
`complete`: the loop never opens against an unbuilt or partial page.
