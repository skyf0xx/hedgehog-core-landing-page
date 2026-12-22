# Stop Condition

Open this file when the Polish Loop has exited, or every compiled task is complete and the handoff is next.

## Stop Condition

`hedgehog-orchestrating`'s `## Stop Condition` applies, with one
difference: offer the fresh-context handoff once the Polish Loop above
has exited (clean or capped), not at the `artifact` task's completion
directly. The `artifact` task being
`complete` opens the Polish Loop; the Polish Loop exiting is what actually
ends the build session. The subject statement or an adjective being
genuinely ambiguous mid-chain is the other, earlier trigger, same as
before. Nothing gets deleted either way — the permanent record is the
committed intent (`.hedgehog/intents/landing.json`), `.hedgehog/chain/`,
the friction log, and the git commit history itself, including every
`feat(landing): polish iteration <n>` commit the loop made.
`.hedgehog/hedgehog.db` is gitignored: a derived index, rebuildable at
any time via `hedgehog db rebuild`.

Confirm it with `hedgehog boundary` before offering the handoff: it exits
0 only when nothing is in flight, the working tree is clean, and the last
closed task completed its intent, and names which of the three failed
otherwise. `hedgehog quiesce` answers only the in-flight third — the
right check while waiting out a correction, not the one for clearing
context. The same command is what decides any mid-chain `/clear` too, and
`hedgehog boundary --handoff` prints the block the next session opens
with: where the build is, what's next and why, and what's blocked.

Tell the user plainly that the build (including the polish pass) is
complete, and that clearing context now costs nothing — the chain
artifacts, the build graph, and the commit log hold everything a fresh
session needs. Name **both** ways forward:

- **Adjustments to what's built** — a `tweaker` session, in a *new* chat
  window, not a subagent call inside this one. Tell the user plainly:
  close this chat window and open a new one, then paste this to start
  it:

  > The build is complete — `landing-builder` and `landing-copywriter`
  > built the page and its copy, and the Polish Loop (`landing-executor`
  > plus `landing-visual-reviewer` and `landing-ux-reviewer`) has
  > finished polishing it. Use the tweaker agent: first review the
  > friction log and ask me for feedback on the build, then take my
  > tweak requests one at a time.

  If the Polish Loop exited at its 10-iteration cap with redlines still
  open, say so in this handoff and name the debt records
  (`hedgehog debt list LANDING-ARTIFACT`), so the fresh `tweaker`
  session treats those as its first tweak requests rather than assuming
  the page is fully clean.

**New scope** — anything beyond adjusting what exists — and on this
core the deciding question is whether `.hedgehog/chain/00-brief.md`
still holds:

- **It holds** (a new section on a page whose subject, audience, and
  job are unchanged): this core has no module axis to add an intent
  to — the `landing` intent already compiles into the fixed five-phase
  chain, and a section is new content inside phases already `complete`,
  not a new graph row. Route it to the Correction Protocol's post-build
  entry instead of `planner`: run `landing-builder` again to place the
  new section in the beat structure (Stage 3), hand off to
  `landing-copywriter` to draft its copy (Stage 5, locked only once its
  AI-tell self-check passes), re-run the traceability self-check
  (Stage 6) against the full patched chain, then rebuild (Stage 7) —
  each its own small commit, same as any other correction.
- **It doesn't hold** (a different subject, audience, or job): that's a
  different page, and belongs in its own landing-page project via
  `planner`'s first run there, not an edit to this one's locked brief.
  Never rewrite `00-brief.md` to accommodate new scope — it's the root
  every stage's traceability audit walks back to.

Don't start making tweaks or planning new scope in the current,
already-large context; that's what the fresh session is for.
