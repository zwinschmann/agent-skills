---
name: jobs-ive-2-form
description: Use when giving something its form — visual design, layout, typography, colour, motion, sound, copy tone, physical detail — or when work is "fine but generic", "looks templated", needs to feel considered, or you are about to choose spacing, easing, radii and weights. Also use when about to judge a design from a description, a diff, or a spec rather than from the running thing — the skill exists to correct that, not to license it.
---

# Desirable Form

The craftsperson's discipline. Decide what the thing should make someone *feel*, translate that into concrete material decisions, then build it and look at it until the result feels inevitable rather than styled.

**Core principle:** Beauty here is not decoration applied at the end. It is the means by which behaviour becomes understandable, calm, and desirable. Form explains function or it is ornament.

## When to Use

- Something works but reads as generic, templated, or "stock SaaS kit"
- You are about to pick type scale, colour, radius, shadow, easing, or spacing
- Motion, sound, haptics, packaging, or physical detail need deciding
- A design needs to feel *considered* and you cannot say why it doesn't
- You are reviewing a UI from source code rather than from the running thing

**Not for:** deciding *what* to build or what to cut — use **jobs-ive-1-essence** first. Form cannot rescue an unedited product; it can only make a clear thesis feel true.

## The Seven Moves

1. **Name three feelings.** Pick exactly three intended feelings — e.g. *calm, precise, warm* — and write them down before any value is chosen. Three, not one (too thin to guide) and not six (mush). **At least one must pull against another.** *Clean, minimal, modern* are three synonyms: they satisfy the count and arbitrate nothing. *Quiet* vs. *candid* is a real pair — one wants less, the other wants enough context to be honest — and every hard decision gets settled by that tension.
2. **Translate them.** Build a table mapping each feeling to concrete decisions in proportion, colour, material, typography, motion, and sound. Every token should trace back to a feeling.
3. **Prototype for real.** Build it and look at it. Real data, real widths, real dark mode, real slow network, real reduced-motion. Never judge from a description, a spec, an ASCII sketch, or a polished render.
4. **Remove seams.** Unnecessary transitions, borders, containers, states, and visual noise. Fewer parts, more continuity.
5. **Perfect the unnoticed.** The clipped marker, the baseline that misaligns by 2px, the empty state, the second line of a long label, the plural in the copy. People feel these without naming them.
6. **Intentional, not merely attractive.** For each element ask: is it here because the design needs it, or because it looked nice? An attractive element with no job is noise.
7. **Iterate to inevitable.** Compare variants pairwise, keep the winner, discard the rest, repeat. Stop when it feels inevitable — as though no other version was available — not when it feels decorated.

**Constraints are floors; feelings arbitrate above the floor.** Accessibility, i18n, and performance can contradict a named feeling outright — *quiet* genuinely wants less contrast than WCAG allows. The constraint wins, every time, and you do not get to claim it was derived from a feeling. Say which decisions came from the floor rather than from the direction.

**Stopping test for step 7.** "Inevitable" is not self-certifiable, so use proxies: you can state why each alternative lost; nothing remains that you would change if you had another hour; removing any element makes it worse rather than cleaner; and someone else's five-second look lands where you intended. Missing any of those means iterate again.

## Step 1–2 Worked Example

Never skip to the token table. The table is only trustworthy as a *derivation*:

```
Feelings: calm · precise · warm

calm     → no hover lift, no shadow, one accent hue, generous vertical air,
            exactly one motion moment, hold stale data instead of skeleton-flashing
precise  → hairline 1px rings not blurred shadows, strict 3-row baseline grid so
            values align across a row, grotesque with designed figures, -0.02em on
            display numerals, domains that don't exaggerate
warm     → off-black #0b0b0b not #000, off-white surfaces, sentence case labels
            instead of tracked-out ALL CAPS, copy that names the comparison
            ("vs prior 30 days") rather than asserting a bare +12.3%
```

Now the values have a reason, and a reviewer can argue with the reason instead of your taste.

## Prototype, Don't Describe

The most common failure is a confident, detailed critique produced entirely from reading source. It catches real bugs and still gets the form wrong, because proportion, rhythm, timing, and weight are not legible in code.

| Judged from | What you cannot see |
|---|---|
| Source code | Whether 40px actually reads as the hero, how the row scans, real rhythm |
| A spec or ASCII sketch | Optical alignment, crowding, whether the gesture lands |
| A polished render / mockup | Motion timing, real content lengths, loading and empty states |
| One screenshot | Dark mode, 768px, a 47-character label, zero data |
| **The running thing, twice, side by side** | — this is the only honest input |

If you cannot run it, say so and mark the form judgements provisional. Do not launder them as conclusions.

**"Provisional" must be earned, not sprinkled.** The label is a general-purpose escape hatch: any confident critique-from-nothing can wear it and look compliant. To earn it you must also:

- **Name the single decision most likely to be wrong**, and state its fallback.
- **List what you would look at, in priority order**, and what observation would falsify each judgement.
- **Separate three things explicitly** — *derivation* (safe on paper: feelings → decisions), *prediction* (labelled as such), and *form verdicts* (withheld).

A provisional judgement with no falsification list is a conclusion in disguise.

**Dark mode is selected, never flipped.** Choose steps: surface off-black rather than pure black, ink tiered (roughly 100 / 60 / 45%), and add an anchor where a thin light stroke would otherwise float on a dark field. Each step is a decision you can defend, not an inversion.

## Removing vs. Resolving

Deleting elements is the easy half and it plateaus at "sparse".

- **Removed:** dropped the decorative icon, killed the shadow, cut the hover lift.
- **Resolved:** the sparkline bleeds edge to edge so the card has one graphic gesture instead of a floating rectangle beside a number; the delta sits on the value's baseline so a row reads as one phrase.

Resolving means fewer parts doing more work. Aim there.

## Building Taste

Taste is sensitivity to proportion, timing, language, and emotional resonance, built over thousands of comparisons. It cannot be codified, but it can be accelerated deliberately:

- **Force pairwise choices.** Two variants, pick one, state in one sentence why. Never "both are good."
- **Record preferences.** Keep a running note of choices made and the reason. Contradictions in that note are where your taste is still forming.
- **Critique against a consistent standard.** Same questions every time — see **jobs-ive-3-review**.
- **Raise the threshold for "finished."** One more iteration than feels necessary is usually the one that makes it inevitable.

## Red Flags

- No feelings named — the work opened with a token table or a hex list
- "I read the component and here's what's wrong with how it looks"
- Every element has the same radius, same soft shadow, same 2px hover lift
- Colour spent on identity where it should carry information (polarity, status)
- Motion that reveals nothing; a count-up on a number; hover lifts everywhere
- Tracked-out ALL-CAPS eyebrow labels
- Only one version was ever considered
- Dark mode derived by flipping light values automatically rather than selecting steps
- "It looks good now" with no statement of what it should feel like

## Rationalizations

| Excuse | Reality |
|---|---|
| "I can tell from the code" | Code shows structure, never proportion, rhythm, or timing. Run it. |
| "The mockup is basically the product" | Mockups have ideal content and no states. Real data breaks form. |
| "Feelings are too vague to be useful" | Vague until translated. That is what step 2 is for. |
| "I don't have time to build variants" | One variant means you had no comparison and therefore no judgement. |
| "It's minimal, so it's clean" | Sparse ≠ simple. Sparse hides; resolved absorbs. |
| "Nobody will notice that detail" | They will feel it. Unnoticed care is how care is sensed at all. |
| "It's attractive, so it earns its place" | Attractive with no job is noise. Intentional is the bar. |

## Related

Requires a decided thesis: use **jobs-ive-1-essence** first. Audit the result with **jobs-ive-3-review**. For chart-specific colour, marks, and legends, defer to a dataviz skill if one is available; for brand tokens, defer to the relevant brand skill — this skill governs the *method*, not the palette.
