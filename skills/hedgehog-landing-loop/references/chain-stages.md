# The Chain Method stages

`landing-builder` runs Stages 1–3 and 6–7 and delegates Stages 4–5 to
`landing-copywriter`. Every stage below runs in this order, in one
continuous session across the two agents, and takes the prior stage's
output as its only input. Stage 2's dial table and voice spec are the one
parallel-input point; the rest is strictly sequential.

This table maps the stages against the compiled graph's five layers
(`workspace/core.yaml`), the coarser one-task-per-commit view. The two
granularities differ on purpose; `hedgehog-landing-loop`'s "The Loop"
relates the stages inside one layer to its single commit.

| Stage | Runs | Produces | Compiled layer | Commit |
|---|---|---|---|---|
| 1 | Subject/audience/job statement, adjective pairs, emotional sort, note timing | The emotional target spec, confirmed by the user | `feeling` | `feat(landing): strategy` |
| 2 | Dial table + voice spec, token system, signature element | The token system (`src/styles/global.css`) and signature element (`src/shapes/`) | `tokens` | `feat(landing): systems` |
| 3 | Per-section transition, weight, spacing, beat structure, archetype role | The pacing spec | `sequence` | `feat(landing): sequence` |
| 4 | Headline generation (via the `landing-copy` skill), run by `landing-copywriter` | The locked headline plus backups (`.hedgehog/chain/04-headline.md`) | `sequence` | bundled into `feat(landing): sequence` |
| 5 | Section copy, drafted in one pass by `landing-copywriter` via `landing-copy`, mapped onto Stage 3's section list, then an AI-tell self-check | Every section's locked body and CTA copy (`.hedgehog/chain/05-copy.md`) | `sequence` | bundled into `feat(landing): sequence` |
| 6 | Traceability, default-cluster, swap test, BMAD-fidelity, Chanel cut, Fitts's Law, affordance, gutter checks | Findings resolved against the chain, before building | `artifact` | bundled into `feat(landing): build` |
| 7 | The Astro/Tailwind/Motion implementation | The built page | `artifact` | `feat(landing): build` |

`workspace/core.yaml` declares `pattern: layered`: no module axis, one
dependent per layer. It declares no `verify_radius` or `exclusive: true`
(`hedgehog core show`), so `hedgehog-orchestrating`'s test-depth rule adds
nothing here; every stage self-tests, and `artifact` is the integration
point, the widest scope (`src/**`, `public/**`) whose verify (`pnpm build`)
proves the whole page compiles. Its verify also runs `pnpm brand-assets
--check`, which fails while the share image is the bootstrap placeholder.

Stages 1 and 2 are each one continuous judgment call, so each is one
stage. The headline is its own stage (4), one artifact and one checkpoint,
because it is the page's highest-leverage line and locks before any
section copy. Stage 5 drafts the whole page in one pass against Stage 3's
list, beats, and roles. Stages 4 and 5 run inside `landing-copywriter`
(pure prose, no code); see its file for the Writing standard and
self-test.

## Core Reference Points

Shared foundation for the chain's judgment calls:

- Donald Norman, *Emotional Design* — visceral / behavioral / reflective
  (Stage 1's emotional sort)
- Scott McCloud, *Understanding Comics* — panel transition taxonomy,
  closure (Stage 3's sequencing)
- Will Eisner, *Comics and Sequential Art* — page as one composition
  before it's a sequence (Stage 3's sequencing)
- Rudolf Arnheim, *Art and Visual Perception* — visual weight, tension,
  balance (Stage 2's dial reconciliation)
- Josef Albers, *Interaction of Color* — color as relational, not
  absolute (Stage 2's color dial)
- Dieter Rams / Massimo Vignelli — restraint as an emotional register
  (Stage 6's Chanel cut)
