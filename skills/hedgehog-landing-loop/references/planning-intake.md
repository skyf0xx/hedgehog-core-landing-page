# Planning intake (Phase 0, before any build phase)

Run once, before `bootstrap` scaffolds the workspace. `planner` owns this
section (see that agent for when it runs).

It opens with `hedgehog-planning-intake`'s Phase 0 (the vendored BMAD shelf,
archived to `.hedgehog/BMAD/`), then mines a one-paragraph subject
statement, the landing-page counterpart to that skill's Phase 1. The mined
draft becomes the first draft of `.hedgehog/chain/00-brief.md`, shown back
at Confirm & Lock.

1. **Run `hedgehog-planning-intake`'s Phase 0 in full**: state the BMAD
   attribution it states, then run `bmad-forge-idea`, `bmad-brainstorming`,
   `bmad-product-brief`, `bmad-prfaq`, `bmad-prd`, `bmad-ux`,
   `bmad-deep-recon`, archived to `.hedgehog/BMAD/` with the layout and
   `00-manifest.md` header that skill defines. The archive is immutable
   once written. **Before `bmad-ux` runs**, write this core's `bmad-ux.toml`
   (`references/bmad-ux-customize.toml` in this package) to
   `{project-root}/_bmad/custom/bmad-ux.toml` unless a project override
   exists there. It is `bmad-ux`'s own override mechanism and points its
   Design handoff mode at Google Stitch with a landing-page directive;
   `bmad-ux` still decides, and offers, fast-path, coaching-path, or Design
   handoff.
2. **Mine a draft subject statement** from `.hedgehog/BMAD/`: the
   concrete subject (what is this actually selling/announcing/showing),
   the audience, and the page's single job, sourced from the brief and
   PR-FAQ, the closest BMAD artifacts to one (the PRD's Glossary and
   deep-recon output add color). `00-brief.md` stays this thin: it is the
   root traceability walks back to, not a copy of the archive. The PRD's
   Features/FRs and the UX spec (`05-ux-spec/DESIGN.md`/`EXPERIENCE.md`)
   are read directly by `landing-builder` at the stage that needs them,
   because a locked color, typeface, mascot requirement, or section list is
   BMAD's committed material and one paragraph would lose it. Where BMAD
   leaves subject, audience, or job unresolved, ask; an audience or job
   nobody stated, mined, or confirmed is not invented.
3. **Write `.hedgehog/chain/00-brief.md`** — the mined subject statement,
   one paragraph, plus the audience and single job named explicitly.
   It is the root every traceability audit walks back to, its own file
   rather than a pointer into `.hedgehog/BMAD/`.
4. **Confirm & Lock** — show the mined subject statement, audience, and
   job back in plain terms, alongside which BMAD skills ran and where
   their output lives (`.hedgehog/BMAD/`), before writing anything to the
   build graph. State plainly what happens on confirmation: *"This locks
   in the brief, adds the `landing` intent to the build graph
   (`hedgehog intent add`), compiles it into the five-phase chain
   (`hedgehog plan`), commits (`chore(planning): intake`), and hands off
   to `bootstrap` to verify and commit the Astro workspace. `landing-builder`'s
   Stage 1 starts once that closes. Anything wrong or missing — say so
   now."* Wait for explicit go-ahead; a revision is another mining pass, not a
   Correction Protocol entry, since nothing downstream exists yet.
5. **Add the intent and compile the graph**: `hedgehog intent add --id
   landing --goal "<subject statement>" --outcome "<audience + single
   job>"` — one call, no `--rule`/`--depends-on`: with no module axis, this single
   intent compiles into the five phase tasks. `planner` installed this core
   before intake (`hedgehog core install landing-page`); if `hedgehog cores
   list` marks none installed, run that first. Run `hedgehog plan`, then
   `hedgehog status` to show the chain.
6. **Commit planning intake's output as one commit**,
   `chore(planning): intake` — the committed intent
   (`.hedgehog/intents/landing.json`), `.hedgehog/BMAD/`,
   `.hedgehog/chain/00-brief.md`, and root `CLAUDE.md`'s filled
   placeholders. `hedgehog db rebuild` re-derives the gitignored
   `.hedgehog/hedgehog.db` from the intent and git history.
7. **Hand off to `bootstrap`** once the commit lands.
