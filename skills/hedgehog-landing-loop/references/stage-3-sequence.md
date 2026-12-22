# Stage 3 — Sequence

Open this file when Stage 2 is locked and Stage 3 begins.

## Stage 3 — Sequence

Sets section order, transitions, weight, beat structure, and archetype
roles.

**In:** Stage 2's token system and signature element, Stage 1's note-
timing spec, plus `EXPERIENCE.md`'s Information Architecture where it
exists.
**Out:** per-section transition type, relative section weight, per-
transition spacing, sub-section beat structure, and each section's copy
archetype role.

If `EXPERIENCE.md` names a fixed section list, every section it names
gets its own slot — never dropped or folded into a neighbor. Where it's
silent, derive order from the AIDA beat-map.

Treat sections as panels in sequence, after McCloud's panel-transition
taxonomy (*Understanding Comics*): moment-to-moment, action-to-action,
subject-to-subject, scene-to-scene, aspect-to-aspect, non-sequitur.
Assign each jump a deliberate transition type — an unstated reason is
what Stage 6 flags. Section size signals emphasis; gutter/spacing
signals pace. Check the whole scroll reads as one composition before
checking any section alone. Any element introduced (a signature-element
reappearance, a callback, a visual setup) must have a stated payoff
later in the sequence, or it's cut. Cap the number of choices/elements
held on one screen at once (Hick's/Miller's Law).

Place the peak moment and ending treatment at the exact section the
sequence puts them — if pacing wants them elsewhere, resolve that
conflict explicitly.

**Copy archetype role.** Assign each section exactly one role from this
fixed set — the taxonomy Stage 5 maps section-by-section when it invokes
`landing-copy`:

- **Hero** — beneath the headline; names the mechanism, bridges to
  credibility
- **Problem** — the gap the headline's outcome would close
- **Mechanism** — how the product closes that gap
- **Proof** — evidence the mechanism's claim is true
- **Objection** — names and answers a specific hesitation
- **CTA** — the ask, wherever it falls

Every section carries exactly one role. A section needing both
Mechanism and Proof is two jobs — give the second its own slot. The CTA
is a placement decision (a single blockquote line per Stage 5's output
format), made alongside whichever role that section's prose carries —
not a role itself. Don't assign a role a section doesn't need; a short
page might skip Objection entirely. Assign roles in the same pass as
beat structure, from the same AIDA beat-map and section list.

**Self-test:**

- Every transition has a stated reason.
- Chekhov's gun: every introduced element has a stated payoff later, or
  is cut.
- The whole sequence reads as one composition.
- Peak moment and ending treatment are placed.
- Every section has exactly one archetype role; the CTA blockquote is a
  placement decision, not a second role.
- Every `EXPERIENCE.md`-named section appears with its own slot.
