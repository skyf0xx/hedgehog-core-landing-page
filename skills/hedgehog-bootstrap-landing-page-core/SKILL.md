---
name: hedgehog-bootstrap-landing-page-core
description: Use once, at the start of a new Hedgehog project on the landing-page core, to land the pre-verified Astro + Tailwind v4 workspace and verify it's green. Runs as the only move of the `bootstrap` agent on this core — there are no add-on steps, unlike full-stack-app. Invoked automatically by `planner` after Confirm & Lock.
---

# Hedgehog Bootstrap — landing-page Core

Lands a `landing-page` project's whole workspace by copying this package's
pre-built, pre-verified `workspace/` (Astro, Tailwind v4 CSS-first token
layer, and the library set: Motion, Lenis, SplitType, ogl, Lucide). The
output is deterministic, so it is committed once upstream rather than
re-derived per project. There are no add-ons and no per-project decisions.

## What lands

Everything under this package's `workspace/`, copied to the repo root. The
tree shows the files; these are the facts it doesn't:

- `package.json` has a `dev` script (`astro dev`) and every stack library
  pinned.
- `src/pages/index.astro` is a placeholder proving the build pipeline;
  `landing-builder`'s output replaces it.
- `public/` holds neutral placeholder `favicon.svg`, `favicon.ico`,
  `apple-touch-icon.png`, and a 1200x630 `og-image.png` written by
  `tools/brand-assets.mjs` (`pnpm brand-assets`); the placeholder page's
  `<head>` links them with `og:*` and `twitter:*` tags, and `landing-builder`
  regenerates them at Stage 7.
- `src/styles/global.css` carries the Tailwind v4 CSS-first import and the
  `@theme` token block (no component classes, no plugin beyond the base)
  with placeholder tokens (neutral palette, system type stack, 1.25-ratio
  `--text-*` scale, 4px spacing unit) that `landing-builder` overwrites at
  its systems stage, swapping in real `@fontsource-variable` faces. Core
  guarantees the block is wired into the build, not any values.
- `src/sections/`, `src/shapes/`, `src/assets/` are empty (`.gitkeep`).

`node_modules` is not part of the copy; `pnpm install` regenerates it from
the committed `pnpm-lock.yaml`.

## Steps

### 1. Confirm this hasn't already run

A prior `feat(landing): workspace` commit (`git log
--grep="^feat(landing): workspace"`) means core landed: stop.
`astro.config.mjs` at the repo root without that commit means the files are
on disk but not yet installed, verified, and committed: continue at step 3.
A landed core that seems wrong is a Correction Protocol case
(`hedgehog-landing-loop`), patched at the specific file.

### 2. Land this package's `workspace/`

`hedgehog init --landing-page` and `hedgehog core install landing-page`
both land this package's `workspace/` at the repo root (including
`core.yaml`) and fill this core's section into root `CLAUDE.md`. `planner`
runs `hedgehog core install landing-page` before planning intake, so the
files are normally on disk: if `astro.config.mjs` is missing, run it now.

### 3. Install

```bash
pnpm install
```

This produces no lockfile changes. A diff means the shipped
`pnpm-lock.yaml` doesn't match `package.json`, a packaging bug (see **If
verification fails**).

### 4. Verify

```bash
pnpm astro check
pnpm build
```

Both must be clean: no type errors, and a build with no warnings. The copy
is proven by running the gate every phase runs.

### 5. Commit

```
feat(landing): workspace
```

One commit for all of core. It is the record that core landed; `bootstrap`
checks the commit log for it.

## If verification fails

A clean copy of `workspace/` that fails `astro check` or `pnpm build`, or
needs a lockfile change, means the shipped template is broken. Stop and
report what failed; the fix is a new package version of `workspace/`.

## Constraints

- Run once per project, as the `bootstrap` agent's only move on this core.
- Chain Method phase content (adjectives, tokens, signature element,
  sequence, built page) is `landing-builder`'s work, after this step.
