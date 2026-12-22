# Polish Loop

The compiled graph is done once `landing-builder` commits `feat(landing):
build`, and the orchestrating session runs this uncompiled pass before the
Stop Condition's handoff, driven directly like the Correction Protocol's
post-build entry. It has no `hedgehog claim` packet and no `hedgehog verify`
gate. It opens only when `hedgehog status` shows the `artifact` task
`complete`.

**Why this is separate from Stage 6.** Stage 6 gates traceability and the
usability formulas before any Astro exists. The Polish Loop runs on the
rendered, interactive page and catches what only shows up once it is real:
AI-tell visual patterns, uneven gaps, scan-pattern and interaction
friction, and taste, none of which re-opens the chain's artifacts.

All three Polish Loop agents work on their own editorial judgment, not a
checklist from the chain's generation-time rules: a finished page invites
critique-and-improve, a sharper instinct than generating a first draft.
`landing-executor` has full license over the page's markup, styling, and
copy substance (it can rewrite a sentence, cut a paragraph, or restructure
a section), bounded by the locked stack and token system and by never
touching `.hedgehog/chain/*.md`, the record of the first draft's reasoning.

1. **`landing-executor`** applies the current iteration's redlines (none,
   on the first pass — the first pass reviews `landing-builder`'s output
   as-is) directly to the built page.
2. **Build and screenshot**: each reviewer builds and serves the page
   fresh, never against a stale render.
3. **Both reviewers run in parallel**, independent of each other:
   `landing-visual-reviewer` for AI-tell patterns, gap/rhythm, and visual
   taste; `landing-ux-reviewer` for scan-pattern, flow/friction, and
   interaction taste. Each returns redlines or clean.
4. **Decide:**
   - Both clean → exit the loop, proceed to the Stop Condition.
   - Either has redlines, and the iteration count is below 10 → commit
     nothing yet, return to step 1 with the combined redlines for
     `landing-executor` to apply as the next iteration.
   - Either has redlines, and 10 iterations have already run → exit the
     loop anyway (the cap is a backstop against unproductive churn, not
     a quality gate). Record each open redline with `hedgehog debt add
     LANDING-ARTIFACT "<redline>"`, commit the records (`chore: build
     graph records`), and name them in the handoff to `tweaker`
     (`hedgehog debt list LANDING-ARTIFACT`).
5. **Commit each iteration separately** as `feat(landing): polish
   iteration <n>`: `landing-executor`'s own act, one commit per pass
   through steps 1–3.

`<n>` is the count of `polish iteration` commits (`git log --grep "polish
iteration"`) since the loop was last opened; a later `tweaker` session or
post-build entry that re-invokes the loop starts a fresh count.
