---
name: jobs-ive-3-review
description: Use when reviewing a design, feature, UI, API, or spec against a consistent standard — before shipping, before merging a UI change, when a design "feels off" but nobody can say why, when a review keeps every option, or when deciding whether something is genuinely simple or merely sparse.
---

# Ruthless Design Review

One fixed set of questions, asked every time, of every design. Consistency is the point: the same standard applied repeatedly is what builds taste and what makes "finished" mean something.

**Core principle:**

> Minimalism removes things. Simplicity resolves things.

Bad minimalism hides controls and leaves the person confused. Real simplicity absorbs the complexity into the product; good form then makes the resulting behaviour feel understandable, calm, and desirable.

## When to Use

- Before shipping or merging any user-facing change
- A design "feels off" and nobody can articulate why
- A spec has accumulated toggles, modes, or an "Advanced" section
- Choosing between two working alternatives
- Auditing the output of **jobs-ive-1-essence** or **jobs-ive-2-form**

**Not for:** correctness, security, or performance review — use the dedicated review skills for those. This asks whether the thing is *right*, not whether it *works*.

## The Eight Questions

Answer all eight, in writing, in order. An unanswered question is a failed review.

1. **What is this fundamentally for?** One sentence, no conjunctions.
2. **What can disappear?** Name specific elements, options, states, and steps, each with a disposition — **cut, combine, absorb, or defer** (definitions in **jobs-ive-1-essence**; use that vocabulary so reviews stay comparable). If the design has two independent axes, ask whether it is presented as a matrix or sliced into separate lists — slicing a matrix into tabs hides it rather than reducing it.
3. **What is the user being forced to understand unnecessarily?** Every concept the product could have absorbed instead. Ask of each option: **what should the default be, and does the right default make this option unnecessary?** A better default is usually the strongest available resolution.
4. **Is the hierarchy obvious within five seconds?** Look at it cold and report the first three things you saw. **Cite the artifact** — screenshot path, URL, or `N/A — description only`. If you cannot look, say so, supply your prediction *labelled as a hypothesis*, name the test someone must run, and carry it into the verdict as a required item. A description-only review **cannot return Ship.**
5. **Does the form explain the function?** Or does it require a label, a tooltip, or a paragraph to be intelligible?
6. **Where can care — or carelessness — be sensed?** Both directions. Name the details that convey each.
7. **Is this genuinely simple, or merely sparse?** Was the difficulty resolved, or just hidden behind a disclosure triangle?
8. **Are we keeping an option because it is good, or because choosing is uncomfortable?** Ask of every option, flag, preference, and mode.

## How to Answer Honestly

| Question | Fails when the answer is | Passes when the answer is |
|---|---|---|
| 1. What for | "It lets users export, filter, share and audit" | "Get evidence into a ticket a colleague can act on" |
| 2. Disappear | "Nothing, it's all been requested" | A specific list, with dispositions |
| 3. Unnecessary understanding | "The UI is self-explanatory" | "Four formats, seven toggles, and what a preset is" |
| 4. Five seconds | Inferred from the code | Looked at the running thing, cold, and reported |
| 5. Form explains function | "The tooltip clarifies it" | The shape makes the behaviour legible unaided |
| 6. Care | Only carelessness, or only care | Both, named concretely |
| 7. Simple or sparse | "It's minimal" | "Sparse — the difficulty moved to Advanced" |
| 8. Options | "It's cheap and opt-in" | "Uncomfortable. Prototype both, choose, delete one." |

**Question 4 requires looking.** Run it, screenshot it, glance at it before reading it. A hierarchy judgement derived from source is not a hierarchy judgement.

## Verdict

Close every review with one of three, plus the reason:

- **Ship** — all eight answered, nothing outstanding. Unavailable if question 4 was not actually looked at.
- **Edit** — specific cuts or absorptions required; name them, in priority order.
- **Undecided** — an option survives on discomfort **and you cannot name its resolution**. Prototype the alternatives, choose, then re-review.

**Edit vs. Undecided:** if you can name and defend the resolution, it's Edit. If choosing requires seeing the alternatives built, it's Undecided. Options surviving on discomfort do not automatically mean Undecided.

**"Ship with nits" is not a verdict.** Either the nits matter (Edit) or they don't (Ship).

**Sequencing is allowed; softening is not.** Edit may name which of its items block the release and which are follow-ups — that is a real conversation, not a loophole. What it may not do is call the design finished. Log the deferred items as named debt with the reasoning attached, never as "polish."

**Care findings are not mitigation.** Question 6 requires naming genuine care, and under social pressure that praise will try to migrate into the verdict to soften it. Keep it in question 6. Soften delivery all you like; never soften a finding.

## Red Flags in Your Own Review

- You answered fewer than eight questions
- Question 1 needed a comma splice
- Every option survived, and the justification was implementation cost
- "Put it behind Advanced" appeared as a resolution
- The hierarchy verdict came from reading the component
- You wrote "looks good" without naming what it should feel like
- "We'll let telemetry decide" — a deferred verdict pretending to be a plan
- The review found only removals, never a resolution
- A confident five-second verdict with no artifact cited — the easiest sentence to fabricate in the whole review
- Question 6's praise reappearing in the verdict as a reason to ship

**Reviewing your own work:** you cannot see it cold, so manufacture distance — leave a day, view it at a different size, or have someone else do the five-second look. Note in question 4 which you did.

## Rationalizations

| Excuse | Reality |
|---|---|
| "The design is obviously fine" | Then the eight answers take five minutes. Write them. |
| "Reviewing my own work is pointless" | The questions are the point, not the reviewer. Consistency beats objectivity. |
| "This is too small to review" | Small changes are where sparseness accumulates unnoticed. |
| "It matches the existing pattern" | The existing pattern was never reviewed either. |
| "Stakeholders already approved it" | Approval is not a design standard. Bring them the eight answers. |
| "It's minimal, so it passes 7" | Question 7 exists specifically to catch that answer. |

## Keeping the Mechanism, Not the Manner

Do not import harshness — abrasiveness was personality, not method. The mechanism worth keeping is clarity, selection, iteration, and an unusually high threshold for saying "finished." Be exacting about the work and decent to the people who made it.

## Related

**jobs-ive-1-essence** for the editorial pass that answers questions 1–3 and 8. **jobs-ive-2-form** for the craft pass that answers 4–6. This skill is the standing audit that keeps both honest.
