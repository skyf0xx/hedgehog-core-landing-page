---
name: hedgehog-landing-loop
description: Use for every unit of work on the landing-page core, from planning intake through the final build phase — the Chain Method's brief → feeling → tokens/element → sequence → artifact pipeline, gated by `hedgehog verify` and committed one phase at a time. Triggers on "next step", "next phase", "what's next", or the start of any work session on a bootstrapped landing-page project. Also covers this core's own planning intake and Correction Protocol.
---

# Hedgehog Landing Loop

The operating loop for a bootstrapped `landing-page` project. The cycle,
the Friction log, the Correction Protocol with its Post-build entry, and the
Stop Condition belong to `hedgehog-orchestrating`; this skill adds what is
specific to this core. The chain is linear, so `hedgehog claim --count N`
always returns one packet. `hedgehog status` and `hedgehog ready` are the
live state; `hedgehog core show` prints the five compiled phases.

This is the **Chain Method**: every visual choice traces back to a reason,
and no stage introduces a choice that doesn't originate in an earlier
stage's output. Stage 6's traceability self-check is where that is checked.

## Planning intake (Phase 0, before any build phase)

Run once, before `bootstrap` scaffolds the workspace — the vendored BMAD
shelf plus this core's own subject-statement mining into
`.hedgehog/chain/00-brief.md`, ending in Confirm & Lock. See
[planning intake](references/planning-intake.md) for the full procedure.
`planner` owns this section; see that agent for when it runs.

## The Chain Method stages

`landing-builder` runs Stages 1–3 and 6–7 directly and delegates Stages
4–5 (headline and section copy) to `landing-copywriter`, in order and in
one continuous session, from the confirmed subject statement through the
built page. See [the Chain Method stages](references/chain-stages.md) for
the stage table (what each runs, produces, and which compiled layer and
commit it bundles into) and the grounding behind each judgment call.

## The Loop (every unit of work)

1. **Claim.** `hedgehog claim --owner <owner> --count <n>` emits the packet
   for one ready compiled layer; `<owner>` is a stable session id. A layer
   is never handed out while a dependency is incomplete (`src/db/next.mjs`,
   `incompleteDependencies`).
2. **Map the packet's layer to the stages it bundles**, per [the Chain
   Method stages](references/chain-stages.md) (`feeling` = Stage 1,
   `tokens` = Stage 2, `sequence` = Stages 3–5, `artifact` = Stages 6–7),
   and **delegate to `landing-builder`, which runs every stage inside the
   claimed layer in one continuous session**, passing the full chain so
   far: an agent that sees only its direct input can't verify traceability
   back to the subject statement. A dispatch reporting `landing-builder` or
   `landing-copywriter` as not found right after `init`/`update` is covered
   by root CLAUDE.md's "Delegating on this host" note.
   For the `sequence` layer, `landing-builder` runs Stage 3, hands off to
   `landing-copywriter` for Stages 4–5 with the full chain plus Stage 3's
   output, and resumes when the headline and every section's copy are
   locked. It then presents the layer's artifact and self-tests against
   `landing-copywriter`'s output before `hedgehog verify`. Stage 4 locks the
   headline first; Stage 5 drafts every section in one pass against Stage
   3's locked list and runs the AI-tell self-check before presenting.

   **Relaying a live user-confirmation checkpoint to a delegated
   subagent.** Stage 1 carries a hard-stop checkpoint (Phase Transition
   Checks), and a delegated `landing-builder` has no channel to the user.
   The orchestrating session relays the confirmation, and the relay counts
   only if it quotes the user's actual words with provenance (*"Relaying
   the user's own confirmation, verbatim — user said: '\<exact words\>'"*)
   instead of asserting the outcome ("the user approved").
3. `landing-builder` and `landing-copywriter` self-test at every stage they
   own (see each agent's file) before presenting an artifact. Neither
   commits: `hedgehog verify` does, whichever agent produced the artifact.
   The one exception is `landing-executor`'s Polish Loop iteration commit,
   since that loop has no task to close. `landing-builder` carries `Bash`
   for dev/build/lint commands during Stage 7; `landing-copywriter` carries
   it only for reading/opening files.
4. Once every stage inside the layer is presented and user-locked, **run
   `hedgehog verify <task-id> --owner <owner>`**; the commit message is in
   [the Chain Method stages](references/chain-stages.md). Stage 2 writes
   outside the chain files and `src/styles/global.css` (the font install
   edits `package.json` and `pnpm-lock.yaml`; the signature element lands
   in `src/shapes/`), so the `tokens` layer's scope covers all of them. The
   blocked-task recovery and the claim refusal while any task is `blocked`
   are `hedgehog-orchestrating`'s cycle (`src/db/claim.mjs`, stop-the-line;
   `repro/claim-fanout-blocked-stop-the-line.mjs`).
5. **Repeat** — `hedgehog claim --owner <owner> --count <n>` again for
   the following layer.

## Friction log

On this core, friction worth logging includes a stage's instructions
unclear and the traceability self-check redlining the same underlying gap
twice.

## Correction Protocol

`hedgehog-orchestrating`'s `## Correction Protocol` applies, triggered
most often by Stage 6 surfacing something that doesn't trace back to the
subject statement or matches a known AI-default cluster. Core-specific
additions:

- **Chain files are patched in place.** `.hedgehog/chain/*.md` hold each
  stage's reasoning; the protocol's patch step edits the upstream
  stage's file, and the commit messages explain the change.
- **Fast-forwarding ripples further.** A token system change (Stage 2)
  reaches the signature element, the sequence (Stage 3), the headline
  (Stage 4, if the voice spec shifted) and the locked section copy (Stage
  5, re-drafted only for the sections the patch touches and re-passed
  through the AI-tell self-check), and the build (Stage 7), each its own
  small commit, in order.
- **Re-run Stage 6's traceability self-check against the patched chain
  before resuming.**
- `landing-builder` re-runs the affected stage among 1, 2, 3, 6, 7;
  `landing-copywriter` re-runs Stage 4 or re-drafts the affected Stage 5
  sections.

### Post-build entry

`hedgehog-orchestrating`'s `### Post-build entry` applies; the return
target is `tweaker`. This core routes here when something structural is
wrong (the voice spec itself rather than one line of copy), or when new
scope is additive with nowhere else to go: a new section under a brief
that still holds, since this core has no module axis for `planner`'s
Re-entry pass. In the additive case "patch" reads as "add". Stage 6
re-runs against the patched chain before handing back.

## Phase Transition Checks

Read [Phase Transition Checks](references/phase-transition-checks.md) when a layer is verified and the next phase is about to start, or Stage 2 is about to begin.

## Polish Loop

Once `hedgehog verify` commits `feat(landing): build`, the compiled graph
is done and the orchestrating session runs one more uncompiled pass before
the Stop Condition's handoff: a bounded loop (`landing-executor` plus
`landing-visual-reviewer` and `landing-ux-reviewer`, up to 10 iterations)
that polishes the rendered page, independent of the chain's traceability.
It has no `hedgehog claim` packet and no `hedgehog verify` gate. Read
[the Polish Loop](references/polish-loop.md) for the step sequence, the
exit rule, the iteration count, and what happens at the 10-iteration cap.

## Rules

- **Ingredients move in agreement.** Color, type, space, motion, copy
  rhythm, and pacing are reconciled into one system at Stage 2; a mismatch
  (warm color, cold type) is a defect fixed there, not in a polish pass.
- **The chain is sequential** except Stage 2's dial table and voice spec,
  which read the same sorted-adjectives input and can be produced together.
- **A wrong stage is fixed at its source** (the Correction Protocol).
- **Stage 6 blocks the build.** It can send the chain back to any earlier
  stage, naming the failed check, and a finding stops Stage 7 the way a
  failed gate stops a commit. It is `landing-builder` checking its own work
  at the same self-graded trust as every self-test here; no other agent
  checks this chain from outside it.

## Stop Condition

Read [Stop Condition](references/stop-condition.md) when the Polish Loop has exited, or every compiled task is complete and the handoff is next.
