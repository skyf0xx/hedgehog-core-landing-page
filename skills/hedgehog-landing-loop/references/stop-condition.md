# Stop Condition

Open this file when the Polish Loop has exited, or every compiled task is complete and the handoff is next.

## Stop Condition

`hedgehog-orchestrating`'s `## Stop Condition` applies, with one
difference: the fresh-context handoff is offered once the Polish Loop has
exited (clean or capped), not at the `artifact` task's completion. The
`artifact` task being `complete` opens the Polish Loop; its exit ends the
build session. A genuinely ambiguous subject statement or adjective
mid-chain is the earlier trigger. The permanent record is the committed
intent (`.hedgehog/intents/landing.json`), `.hedgehog/chain/`, the friction
log, and the git history, including every polish iteration commit;
`hedgehog db rebuild` re-derives `.hedgehog/hedgehog.db`.

`hedgehog boundary` decides the handoff and any mid-chain `/clear`
(`hedgehog-orchestrating`, "Managing context"); `hedgehog boundary
--handoff` prints the block the next session opens with.

Tell the user the build (including the polish pass) is complete and that
clearing context costs nothing. Name both ways forward:

- **Adjustments to what's built**: a `tweaker` session in a new chat
  window, not a subagent here. Tell the user to close this window, open a
  new one, and paste:

  > The build is complete — `landing-builder` and `landing-copywriter`
  > built the page and its copy, and the Polish Loop (`landing-executor`
  > plus `landing-visual-reviewer` and `landing-ux-reviewer`) has
  > finished polishing it. Use the tweaker agent: first review the
  > friction log and ask me for feedback on the build, then take my
  > tweak requests one at a time.

  If the Polish Loop exited at its cap with redlines open, say so in the
  handoff and name the debt records (`hedgehog debt list
  LANDING-ARTIFACT`), so the `tweaker` session treats them as its first
  tweak requests.

**New scope**: the deciding question is whether
`.hedgehog/chain/00-brief.md` still holds.

- **It holds** (a new section on a page whose subject, audience, and job
  are unchanged): the `landing` intent already compiles into the fixed
  five-phase chain, so a section is new content inside `complete` phases,
  not a new graph row. Route it to the Correction Protocol's post-build
  entry instead of `planner`: `landing-builder` places the section in the
  beat structure (Stage 3), `landing-copywriter` drafts its copy (Stage 5),
  Stage 6 re-runs against the patched chain, then Stage 7 rebuilds, each its
  own small commit.
- **It doesn't hold** (a different subject, audience, or job): that is a
  different page, started in its own project via `planner`. `00-brief.md` is
  the root every traceability audit walks back to, so it is never rewritten
  to fit new scope.

Tweaks and new scope wait for the fresh session.
