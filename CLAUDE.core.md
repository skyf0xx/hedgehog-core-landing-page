## This project's core: landing-page

The Chain Method: brief → feeling → tokens/element → sequence →
artifact, where every visual choice traces back to a sentence that
caused it. No domain data, no backend — a single (or few-page) marketing
site, built once through a fixed pipeline rather than iterated on
freely.
<!-- hedgehog:bootstrap-only start -->
See `.hedgehog/BMAD/` for the vendored BMAD-METHOD shelf's raw
output and `.hedgehog/chain/` for this core's own archival planning
intake output — the subject statement, the adjective/note tables, and
the token system, written by `planner` and `landing-builder` and patched
afterwards only through the Correction Protocol (`hedgehog-orchestrating`).
<!-- hedgehog:bootstrap-only end -->

The Chain Method decides *what* the signature element is and *why*, sourced
from the subject statement and audited for traceability. `landing-shapes`
decides *how* to build it and every other shape, divider, or icon.

### The skills

- **`hedgehog-landing-loop`** — the operating loop for this core: planning
  intake, the Chain Method's stage-by-stage build, the Correction Protocol,
  and the Polish Loop. Invoke it at the start of any build session and for
  "what's next"; it owns which agent runs which stage.
<!-- hedgehog:bootstrap-only start -->
- **`hedgehog-bootstrap-landing-page-core`** — run **once**, at project
  start, to land the pre-verified Astro + Tailwind workspace. Skip if
  the `feat(landing): workspace` commit already exists.
<!-- hedgehog:bootstrap-only end -->
- **`landing-shapes`** — the shape/divider/icon construction library:
  geometry personality, curve and angular CSS/canvas techniques, Lucide as
  the pinned icon source. `landing-builder` invokes it at its systems,
  sequencing, and build stages.
- **`landing-copy`** — the copywriting pipeline: fact ledger, role-by-role
  drafting pass, Writing standard, and AI-tell self-check. `landing-copywriter`
  invokes it for the headline (Stage 4) and the full page's section copy
  (Stage 5).
- **`conventional-commits`** — splits a multi-phase working-tree pass back
  into per-phase commits (mainly Correction Protocol cleanups).

### The agents

`landing-builder` and `landing-copywriter` run the Chain Method's seven
stages, and the Polish Loop (`landing-executor`, `landing-visual-reviewer`,
`landing-ux-reviewer`) runs after the build lands. `hedgehog-landing-loop`
owns which agent runs which stage and the stage-to-layer mapping.

## The constants (do not deviate)

### Stack (locked, every project — no add-ons on this core)

**Astro** (zero-JS-by-default shell, islands only where interaction is
genuinely needed) · **Tailwind v4, CSS-first** (config as token layer
only — no component library on top) · **Motion**, scoped to
CSS/transform targets only, no plugins (primary animation engine; owns
the sequencing pacing and top/heart/base fade timing) · **Lenis**
(smooth-scroll feel, the "weight and suspension" dial) · **SplitType**
(line/word/char copy-reveal splitting) · **Signature element & shape
construction** — the `landing-shapes` skill: geometry personality, the
curve/angular CSS and Canvas 2D technique library, Lucide as the pinned
icon source · **`@fontsource-variable/*`** (self-hosted variable
typefaces, picked per brief at Stage 2 — never `system-ui`, never an
external font request) · **`astro:assets`** (`<Image />`/`<Picture />`
for every raster image — format conversion, `srcset`, and reserved
space; a bare `<img>` is a defect) · **`sharp`** via
`tools/brand-assets.mjs` (favicon, apple-touch icon, and the 1200x630
`og-image.png`; `pnpm brand-assets` writes them, `--check` fails while
the share image is the placeholder) · **`ogl`** (lightweight WebGL) or a raw shader (a
continuous background field spanning the full page height, so sections
read as windows onto one surface) · **CSS `clip-path` irregular edges +
`mix-blend-mode` overlap + negative-margin overlap** (section boundary
treatment — breaks the hard horizontal seam between sections without a
new dependency) · **CSS `mask-image` + noise pattern** (texture/grain
layer) · **React Three Fiber** (rare — only when the subject is
genuinely spatial; default is to skip it).

This core has no design-handoff tool: visual decisions come from
`landing-builder`'s token system and the `landing-shapes` techniques. The
stack is locked. A package name that changed upstream is verified against
current docs, and a gap in the list (a component library, a second icon
set) sends the build back to the Ingredient Vocabulary to derive the right
choice. `landing-shapes` owns shape construction (a formula or a sourced
Lucide icon, never hand-typed coordinates).

### Layout

```text
astro.config.mjs     Astro workspace root
src/
  pages/              one file per page (usually just index.astro)
  sections/           one component per page section, in sequencing order
  shapes/             the signature element + any other section shapes/dividers, built via landing-shapes
  assets/             raster images, imported as modules and rendered through astro:assets `<Image />`
  styles/             global.css — @fontsource-variable imports + Tailwind v4 CSS-first import + the `@theme` token layer (hex values, font families, `--text-*` scale, spacing unit, easing family from the systems stage)
.hedgehog/
  hedgehog.db         the build graph — the landing intent, its five compiled tasks, verifications; gitignored, derived from the committed intents/ via `hedgehog db rebuild`
  intents/            the committed intent records
  BMAD/               vendored BMAD-METHOD shelf's raw output (brief, PR-FAQ, PRD, UX spec, research) —
                       archival, from planner
  chain/              this core's own planning intake output — subject statement, adjective tables,
                       token system, signature element spec, sequence spec — from planner and landing-builder, patched only via the Correction Protocol
```

### Core rule

**One page, one job.** The subject statement names it; every downstream
choice traces back to that sentence or gets cut (`hedgehog-landing-loop`).
