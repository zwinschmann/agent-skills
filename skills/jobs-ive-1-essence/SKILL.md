---
name: jobs-ive-1-essence
description: Use when shaping what a product, feature, or tool should be — a stakeholder wish-list, "we need all of it in v1", competing approaches, an options/settings sprawl, or a spec that has grown a long list of toggles, modes and flags. Also use when about to defer a decision to a flag, a preference, or "we'll see what the telemetry says".
---

# Essential Product

The editor's discipline. Establish what the thing is fundamentally for, rank everything against that, and absorb the leftover complexity into the product instead of exporting it to the user.

**Core principle:**

> Minimalism removes things. Simplicity resolves things.

Hiding a control behind "Advanced" is not simplicity — it is minimalism with a filing cabinet. Simplicity means the product took on the difficulty so the person doesn't have to.

## When to Use

- A feature request arrives as a list ("export as JSON, CSV, HAR, and text, plus presets, plus…")
- Someone says "different users need different things" or "make it configurable"
- Two or more working approaches exist and you are tempted to ship both
- A settings screen, options dialog, or flag namespace is growing
- You are writing "we can decide later" about something you could decide now
- The spec and the UI copy and the marketing sentence disagree about what this is

**Not for:** genuine reference material (an API needs every endpoint), regulated behaviour where options are legally required, or infrastructure with no human user. Configurability is a legitimate answer sometimes — but only after step 3, never instead of it.

## The Seven Moves

Do them in order. Write the output of 1–3 down before proposing any architecture.

1. **One sentence.** State the product's purpose in a single sentence, no conjunctions. If you need "and", you have two products or a fuzzy one.
2. **One outcome, one person.** Name the single most important user outcome *and who receives it*. Singular both times. "Help users debug and share and audit" is three outcomes; "a support engineer pastes evidence a colleague can act on a week later" is one. **Naming the person is the decision** — pick a different person and the whole ranking inverts. If stakeholders name two people, you have two products; say so, and serve one completely.
3. **Rank.** List every requested feature and rank each by contribution to *that* outcome. Ranking by implementation cost is the most common failure — cost tells you what is easy, not what matters.
4. **Ask what's missing.** What does the outcome require that nobody requested? The highest-ranked item is often absent from the list, because lists get assembled from capability rather than from outcome. A list with no additions was probably not ranked against anything.
5. **Cut, combine, absorb, or defer.** Every item gets an explicit disposition — never "keep it, it's cheap." Definitions matter here; see the disposition table below.
6. **Prototype, then choose.** Where alternatives compete, build enough of each to compare, then choose definitely and kill the other. Choose now.
7. **One story.** Verify the product, interface, language, and presentation say the same thing. If the UI needs a paragraph to explain what the sentence in step 1 claims, one of them is wrong.

## Cost Ranking vs. Outcome Ranking

The trap that survives everything else. Watch the shape of the reasoning:

```
❌ Cost ranking (what an unedited engineer produces)
   Cheap, ship in v1:   JSON, CSV, text, 7 toggles, clipboard, download
   A day each:          redaction, presets, custom fields
   Not v1:              HAR (needs a devtools panel)
   → 11 of 12 ship, because "it's one pipeline, so scope stops being the question"

✅ Outcome ranking
   Outcome: a support engineer pastes evidence into a ticket that a
            colleague can act on a week later.
   Essential:   provenance metadata, redaction, one shareable format
   Dilutes:     4 formats, 7 toggles, presets, custom field selection
   → 1 format, 0 toggles. Redaction always on. Provenance always attached.
      HAR is a different product for a different person.
```

An elegant internal pipeline is a fine reason for a feature to be cheap. It is never a reason for it to exist. **"Scope stops being the question" is the sound of the edit not happening.**

## The Four Dispositions

Each has a specific test. Failing the test means you used the word to avoid deciding.

| Disposition | Means | Test it must pass |
|---|---|---|
| **Cut** | Gone. Not in the docs, tests, or UI. | Can you say which person you are declining to serve, and why they are not the person from step 2? |
| **Combine** | Two asks fused into one thing. | **Name what the user can no longer choose.** If nothing was given up, you relabelled a menu as a decision. |
| **Absorb** | The *product* now decides. | Is there a rule the product can evaluate without asking? Absorbing means measuring size and picking, not moving the picker. |
| **Defer** | Slips to a later version with **its own purpose sentence and its own person**. | Could you write that sentence now? If not, this is "keeping both, later." |

**Relocating is not absorbing.** Reusing the filter UI the user already learned is better than building a second copy — but the user still configures filters. That is *inherited* complexity, and it counts against the design. Score it honestly: absorbed means the decision disappeared, not that it happened one screen earlier.

**When a prototype is required (step 6):** build the alternatives when the difference is *felt* — layout, motion, wording, rhythm, anything about how it lands. Reason it out when the difference is *structural* and the ranking already decides it. Under a deadline, a reasoned choice is a choice; keeping both because there was no time to prototype is not.

## Absorbing vs. Exporting Complexity

| Difficulty | Exported (bad) | Absorbed (good) |
|---|---|---|
| Users want different formats | Format picker with 4 radios | Pick the one that serves the outcome; make it excellent |
| PII is sometimes sensitive | "Redact PII" checkbox | Always redact; report what was redacted |
| Output is sometimes huge | "Pretty-print" + "include raw" toggles | Detect size, choose the right shape, say what you did |
| Users repeat the same setup | Preset manager with save/load/rename | Remember the last one. Or make the default right. |
| Two plausible layouts | Layout preference in Settings | Prototype both, pick one, delete the other |

A preference is a decision you made the user make. Charge yourself for each one.

## Red Flags — Stop and Edit

- "Product wants all of it, so all of it ships"
- "It's cheap because the architecture makes it nearly free"
- "We'll instrument it and let usage data decide the cut" — *for a decision you could make now*
- "Put it behind Advanced" / "collapse it in a `<details>`"
- "Make it configurable" / "add a flag" / "expose it as an option"
- "Different users need different things" (used to end a discussion rather than start one)
- Any ranked list whose top-level buckets are effort estimates
- You cannot say the one sentence from step 1 without a comma splice

Each of these means: return to step 2 and rank against the outcome.

## Rationalizations

| Excuse | Reality |
|---|---|
| "Removing it would upset the stakeholder" | Bring them the outcome and the ranking, not a refusal. "Eleven of twelve ship" is capitulation with a spreadsheet. |
| "The option costs almost nothing to build" | Options cost the *user*, permanently. Build cost is the cheapest part of an option. |
| "Choosing now is premature" | You will never have more clarity than while the thing is still cheap to change. Deferring is choosing to keep both. |
| "Both approaches work" | That is exactly when to choose. Two working answers shipped is one undecided product. |
| "The advanced section is opt-in, so it's harmless" | It is now in the docs, the tests, the support surface, and the user's field of vision. |
| "Telemetry will tell us" | Telemetry tells you what people did with the options you gave them. It cannot tell you what you should have shipped. |
| "I resolved complexity by unifying the implementation" | Internal elegance is not user-facing simplicity. Ten toggles behind one pipeline is still ten toggles. |

## Keeping the Mechanism, Not the Manner

The valuable mechanism is clarity, selection, iteration, and an unusually high threshold for saying "finished." Abrasiveness was personality, not method — do not import it. Be direct about the work and decent to the people.

## Related

Pair with **jobs-ive-2-form** to give the chosen thesis emotional and physical coherence, and **jobs-ive-3-review** to audit the result. This skill decides *what*; that one decides *how it feels*; the review checks both.
