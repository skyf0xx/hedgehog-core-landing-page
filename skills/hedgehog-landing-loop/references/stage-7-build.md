# Stage 7 — Build

Open this file when Stage 6 has no open findings and Stage 7 begins.

## Stage 7 — Build

**In:** the full chain, reconciled through Stage 6.
**Out:** the built Astro page.

- Replace the placeholder `src/pages/index.astro` with the real page,
  assembled from `src/sections/` components in Stage 3's order. Carry
  the placeholder's `<head>` over: the `favicon.svg`, `favicon.ico`,
  and `apple-touch-icon.png` links, `og:*` and `twitter:*` tags, and
  `<title>` and description set from the locked headline and copy.
- Replace the placeholder share image: run `pnpm brand-assets --name
  "<brand or product name>" --color "<accent token hex>" --background
  "<contrast token hex>"`, with hex values taken from the Stage 2
  `@theme` block. It rewrites `public/favicon.*`,
  `public/apple-touch-icon.png`, and `public/og-image.png`
  (1200x630). The `artifact` layer's verify fails while `og-image.png`
  is still the placeholder.
- Implement each section's Motion timeline per the pacing spec.
- Wire Lenis once, globally, matching the specified scroll feel.
- Implement the signature element exactly as specified in
  `src/shapes/`, referenced from whichever sections Stage 2's
  continuity rule calls for.
- Place the locked headline and every section's final copy verbatim.
  Read `.hedgehog/chain/05-copy.md`'s markdown structure literally: `<p>`
  for a plain paragraph, `<ul>` for `-`, `<ol>` for `1.`, a callout
  treatment (token-system-consistent inline emphasis or bordered
  fragment, not a plain `<p>`) for a bolded standalone line, a
  section-scoped `<h3>` for `###`, and the CTA button/link markup for
  `>`. Don't rewrite copy for "flow," and don't reinterpret or collapse
  a shape — the format chosen per section is part of the spec.
- Never deviate from the token system — no ad hoc hex, spacing, or font
  outside `@theme`. A felt need for one is a Stage 2 gap.
- Never simplify, embellish, or "improve" the signature element during
  implementation — build it exactly as specified, or flag it.
- Never reorder sections or change a transition type from Stage 3 — a
  spec that seems wrong at implementation time is a Correction Protocol
  case routed back to Stage 3, not a unilateral fix.
- Never install a library outside this core's locked stack — a felt
  need for one usually signals a gap upstream, not a build-time
  shortcut.
- If anything genuinely can't be built as written (browser constraint,
  library limitation), stop and flag it to the owning stage rather than
  substituting your own interpretation.

**Verify:** `pnpm astro check`, `pnpm lint`, `pnpm build`, and `pnpm
brand-assets --check` all clean.
