# Stage 2 — Systems

Open this file when Stage 1 is confirmed and Stage 2 begins.

## Stage 2 — Systems

Sets the dial table, the voice spec, the token system, and the
signature element, in one pass.

**In:** Stage 1's sorted adjectives, note timing, peak moment, ending
treatment, plus `DESIGN.md` where it exists.
**Out:** the dial table, the voice spec, the written token system
(`src/styles/global.css`'s `@theme` block, installed typefaces), and
the signature element (`src/shapes/`).

**The dial table.** Assign a direction on every visual dial for every
adjective. Where `DESIGN.md` names a `status: final` color/typeface/
radius/component, that value is the dial's direction — cite the
adjective it satisfies rather than landing on a different value for the
same slot. Where two adjectives conflict on one dial, state which wins
and why.

The dial table's rows: **color** (hue, saturation, contrast, where
color is withheld), **type** (letterform character, scale jump,
tracking/leading, weight contrast), **space** (density, margin around
the signature element, grid regularity vs. deliberate breaks),
**motion** (easing, load sequencing, presence/absence), **imagery/
texture** (photography vs. illustration vs. abstraction, grain, crop),
**form** (straight vs. curved, hard vs. soft, outlined vs. filled,
symmetry, line weight, depth), **signature element** (a distinct
ingredient from form — see below), **copy rhythm** (the voice spec's
dial, reconciled here), **pacing** (Stage 3's dial, reconciled here via
note timing).

**Governing rule:** ingredients must move in agreement. Warm color with
cold type, or calm motion with urgent copy, cancels into noise instead
of a mood.

**Voice spec.** Write from the user's side of the screen. Active voice
by default, one job per line. You have veto power over an adjective: if
it's unwritable without filler ("innovative," "seamless"), send it back
to Stage 1 rather than writing around it.

Register is a dial, not a default — name it explicitly. Read the
visceral adjectives for how much energy, bluntness, and informality the
voice should carry, and state that as a rule Stage 5 can apply
literally ("short, blunt declaratives; contractions on; fragments
allowed for emphasis"), not a mood ("keep it punchy"). "Bold/confident"
or "urgent/energetic" (the same pair driving the 1.75–2 type-scale ratio
below) call for a genuinely punchy register, not just a bigger headline.

Register is not a waiver on Stage 5's Writing standard. It changes
energy and bluntness — it never licenses hedge stacks, unnamed
authority, manufactured drama, or unsupported claims. If a register
seems to need one of those, the register is overreaching the brief;
revise the register rather than breaking the standard. Every claim that
needs a mechanism gets a stated reason-why — never a bare assertion.

**The token system.** Collapse intentions into: 4–6
named hex values, 2+ type roles, a type scale ratio (below), one
corner-radius ruling, a spacing unit, an easing family, a copy voice
(with the register above) with top/heart/base timing attached where
relevant. Reconcile any conflict between dials, voice, and note timing.
Write this as the real `@theme` block in `src/styles/global.css`,
replacing the core's placeholder tokens entirely.

**Type scale is a ratio, not a guess per heading.** Pick one ratio and
derive every size from it. Bind the ratio to the driving adjectives:

| Target feeling | Ratio | Display size (`clamp()`) | Body size |
|---|---|---|---|
| Minimal/zen, trustworthy/calm | 1.25 (Major Third) | `clamp(2.5rem, 5vw, 4rem)` | `1rem`–`1.125rem` |
| Luxurious, cozy/intimate | 1.333 (Perfect Fourth) | `clamp(2.75rem, 6vw, 5rem)` | `1rem`–`1.125rem` |
| Playful, nostalgic | 1.5 (Perfect Fifth) | `clamp(3rem, 7vw, 6rem)` | `1rem` |
| Bold/confident, urgent/energetic | 1.75–2 | `clamp(3.5rem, 9vw, 7.5rem)` | `1rem` |
| Futuristic, maximalist/entertain | 2+ (uncapped) | `clamp(4rem, 11vw, 10rem)` or larger | `0.9375rem`–`1rem` |

The point of the ratio is contrast: body text stays near 1rem while
display climbs, so the jump reads as deliberate. Express every type
role as a `--text-*` token in `@theme` (`--text-display` yields
`text-display`; `--font-size-*` generates nothing), derived from the
ratio (`display = body × ratio⁴`, `h2 = body × ratio³`, etc.). A role
that doesn't fit the chain means the scale needs revisiting.

**Pick and install the actual typefaces — never ship `system-ui`.**
The placeholder font tokens are a system stack so the pipeline
compiles, not a choice. If `DESIGN.md` names typefaces, install those —
a different pair from the dial alone is not a substitute even if it
satisfies the same adjective. Only where `DESIGN.md` is silent, choose
a characterful display face and a restrained body face from the
letterform-character dial, and install as pinned dependencies:

```bash
pnpm add @fontsource-variable/<display> @fontsource-variable/<body>
```

Prefer `@fontsource-variable/*` (one file, full weight/width axis).
Fall back to `@fontsource/*` only when a face has no variable build,
adding just the weights the dial calls for. Import once in
`src/styles/global.css` above the `@theme` block, then point
`--font-display`/`--font-body` at the family names — self-hosted and
pinned, never a Google Fonts `<link>`:

```css
@import 'tailwindcss';
@import '@fontsource-variable/fraunces';
@import '@fontsource-variable/inter';

@theme {
  --font-display: 'Fraunces Variable', serif;
  --font-body: 'Inter Variable', sans-serif;
}
```

A `@fontsource-variable/*` family name ends in `Variable` (`'Inter
Variable'`, not `'Inter'`) — getting this wrong silently falls back to
the browser default, with no error. Verify the faces actually load and
render before committing.

**Signature Element.** If `DESIGN.md` names a required mascot, motif,
or recurring asset, that's the signature element (or a required
companion) — define its rules against what `DESIGN.md` specified.
Otherwise pull one visual artifact from the subject's own physical/
material world — not a decoration library — and define:

- **Source** — must originate in the actual subject
- **Persistence** — repeats identically, or evolves across the page
- **Continuity** — crosses section boundaries, or returns at intervals
- **Scale range** — monumental to incidental
- **Literalness** — literal artifact vs. abstracted quality

If the element repeats, define exactly how it's allowed to evolve
across recurrences (identical repetition vs. a specific variation rule)
rather than leaving it to repeat identically or mutate arbitrarily.

Name the geometry personality (organic, angular, mixed, geometric-
precise) and element family — not the construction technique itself;
`landing-shapes` supplies that. Output into `src/shapes/`,
built via `landing-shapes`: a generator, formula, measurement, or
sourced Lucide icon — never a hand-typed freehand coordinate.

**Self-test:**

- Every dial direction traces to a named adjective or a `status: final`
  `DESIGN.md` value.
- Ingredients move in agreement — check copy rhythm against the visual
  dials specifically (e.g. a "bold" type scale with a neutral voice
  spec).
- Voice spec states register as an explicit rule traced to an
  adjective, not a mood.
- Every claim in the voice spec needing a mechanism has a stated
  reason-why.
- The signature element's source traces to the subject statement or a
  `DESIGN.md` asset — name the sentence/section it came from.
- If `DESIGN.md` exists, every named color/typeface/pattern matches it
  or is clearly new ground.
- The token system is the single place spacing/color/type/motion values
  live.
