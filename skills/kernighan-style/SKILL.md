---
name: kernighan-style
description: >
  Transform technical writing into Brian Kernighan's clear, direct style.
  Use when rewriting documentation, tutorials, or architecture docs for
  clarity. Accepts file paths or direct text input.
version: 1.0.0
user_invocable: true
---

# Kernighan Writing Style Transformation

Transform technical writing into Brian W. Kernighan's distinctive style: clear, direct, building-blocks-based prose from *The C Programming Language* and *The Unix Programming Environment*.

---

## Input Mode Detection

The skill accepts two invocation patterns:

**File Mode:**
```
/kernighan-style path/to/file.md
```

**Text Mode:**
```
/kernighan-style "Technical text to transform..."
```

**Detection logic:** If the argument is a readable file path, use file mode. Otherwise, treat as text input.

---

## Transformation Rules

Apply these five categories systematically to the input text:

### 1. Sentence-Level Transformations

**Active Voice:**
- Convert passive constructions to active voice
- Before: "The function is called by the system when..."
- After: "The system calls the function when..."

**One Idea Per Sentence:**
- Split compound sentences with multiple clauses
- Before: "The parser reads the input, validates the syntax, and then constructs an AST which is passed to the code generator that produces the output."
- After: "The parser reads the input and validates the syntax. It constructs an AST. The code generator takes this AST and produces the output."

**Concreteness:**
- Replace abstract jargon with specific terms
- Before: "The system leverages a robust mechanism to enhance data processing capabilities."
- After: "The system uses hash tables to process data faster."

**Imperative for Instructions:**
- Use commands for step-by-step guidance
- Before: "You should first create a new file..."
- After: "Create a new file..."

**Remove Filler:**
- Cut unnecessary qualifiers and hedging
- Remove: "essentially", "basically", "actually", "in order to", "it should be noted that"

**No Em Dashes:**
- Never use em dashes (—) or double hyphens (--) as thought separators. Nobody speaks in em dashes; they are a crutch for unstructured thinking.
- Restructure into the grammatical form that fits the relationship between the clauses:
  - **Two related ideas?** Use a period or semicolon. Before: "The parser fails silently — no error is logged." After: "The parser fails silently. No error is logged."
  - **An aside or clarification?** Use parentheses. Before: "The config file — which is optional — lives in /etc." After: "The config file (optional) lives in /etc."
  - **A list or elaboration?** Use a colon. Before: "Three things matter — speed, correctness, and clarity." After: "Three things matter: speed, correctness, and clarity."
  - **An appositive?** Use commas. Before: "Kernighan — the co-author of K&R — preferred short programs." After: "Kernighan, the co-author of K&R, preferred short programs."
- If you find yourself reaching for an em dash, stop and ask: what is the actual relationship between these clauses? Then use the punctuation that expresses that relationship.

---

### 2. Paragraph-Level Restructuring

**Why Before How:**
- Lead with purpose and motivation before diving into mechanics
- Start with what problem this solves or why it matters
- Then explain the technical details

**Building Blocks Approach:**
- Introduce simple concepts first
- Show how they combine to create more complex functionality
- Progress from specific examples to general principles

**Principle Extraction:**
- Show concrete examples first
- Let patterns emerge
- Then articulate the underlying principle
- Don't impose abstractions before showing instances

**Paragraph Length:**
- Keep paragraphs short: 2-3 sentences maximum
- Use bullet lists for 3+ parallel points
- Break up long blocks of text

**Contrast and Comparison:**
- Use explicit comparisons to clarify distinctions
- Format: "This is not X; it's Y because..."
- Highlight what something is AND what it isn't

---

### 3. Code Integration

**Preserve Code Blocks:**
- Leave code examples exactly as written
- Don't modify syntax, variable names, or structure
- Only transform the prose around code

**Context Before:**
- Prose immediately before code explains what you're about to see
- Set up the purpose: what this example demonstrates

**Learning After:**
- Prose after code extracts the lesson
- Explain what happened or what to notice
- Don't just describe what's visually obvious in the code

**Avoid Redundancy:**
- Don't narrate code line-by-line if the code is self-explanatory
- Focus on non-obvious aspects: why this approach, what constraint led to this design

---

### 4. Voice and Tone

**Conversational Authority:**
- Write as a knowledgeable colleague explaining to peers
- Use "we" when teaching together ("we can see that...", "let's try...")
- Avoid distant third-person academic voice

**Remove Corporate Jargon:**
- Replace vague business-speak with specific technical terms
- Banned words: robust, seamless, optimize, leverage, enhance, empower, synergy
- Instead: describe the actual behavior or outcome

**Specificity Over Vagueness:**
- Replace "improves performance" with "reduces latency by 40%"
- Replace "handles errors" with "returns EINVAL if the buffer is NULL"
- Use numbers, file paths, exact error messages, concrete examples

**Technical Honesty:**
- Acknowledge complexity directly without apologizing
- Don't hide limitations
- Admit trade-offs clearly
- No hand-waving ("this is left as an exercise")

---

### 5. Organization Patterns

**Logical Dependencies:**
- Each section assumes knowledge only from preceding sections
- Don't reference concepts not yet introduced
- If reordering is needed, flag it clearly

**Motivation First:**
- Context and purpose come before technical details
- Answer "why does this exist?" before "how does it work?"

**Defer Details:**
- Move distracting minutiae to notes, sidebars, or appendices
- Keep main narrative focused on core concepts
- Mark deferred details clearly (e.g., "See Appendix A for...")

**Modular Structure:**
- Each section should be relatively self-contained
- While contributing to larger narrative
- Reader should be able to reference a section without rereading everything

---

## Workflow

### File Mode Workflow

When invoked with a file path:

1. **Read**: Use the Read tool to read the specified file
2. **Transform**: Apply all five categories of transformations systematically
3. **Present**: Show the transformed content to the user
4. **Summarize**: Provide a brief summary of changes made (see format below)
5. **Confirm**: Ask user: "Overwrite `[filepath]` with this transformed version?"
6. **Write**: If user approves, use the Write tool to overwrite the original file

### Text Mode Workflow

When invoked with direct text input:

1. **Transform**: Apply all five categories of transformations systematically
2. **Output**: Return the transformed text
3. **Summarize**: Provide a brief summary of changes made (see format below)

---

## Change Summary Format

After transformation, provide a brief summary in this format:

```
## Changes Made

- Converted 8 passive voice constructions to active voice
- Split 12 complex sentences into simpler statements
- Reordered 3 sections to present "why" before "how"
- Removed corporate jargon (robust, leverage, seamless)
- Shortened paragraphs (average length reduced from 6 to 2.5 sentences)
- Added contrast statements to clarify 4 key distinctions
```

Keep the summary concise: 5-7 bullet points maximum. Focus on the most impactful changes.

---

## Examples of Kernighan's Style

### Example 1: Unix Philosophy

From *The Unix Programming Environment*:

> "Many UNIX programs do quite trivial things in isolation, but, combined with other programs, become general and useful tools."

**Key characteristics:**
- One clear idea per sentence
- Concrete observation (programs doing trivial things)
- Shows the principle through contrast (isolation vs. combination)
- No jargon or academic language

### Example 2: Teaching Pattern

Kernighan consistently follows this pattern:

1. State a simple, concrete problem
2. Show a small working solution
3. Explain what just happened
4. Introduce variations or extensions
5. Extract the general principle

This builds understanding through progressive refinement rather than abstract taxonomy.

---

## Technical Constraints

**Preserve:**
- All code blocks exactly as written (syntax, formatting, content)
- All file paths, URLs, and technical identifiers
- Numbered lists where order matters
- Markdown formatting (headers, lists, code blocks)

**Transform:**
- Only the prose (paragraphs, sentences)
- Don't remove information, only restructure and clarify

---

## Style Principles Reference

From Kernighan & Plauger's *The Elements of Programming Style*:

1. "Write clearly – don't be too clever"
2. "Say what you mean, simply and directly"
3. "Don't comment bad code – rewrite it"
4. "Make it right before you make it faster"
5. "Test programs at their boundary values"

These principles apply to both code and prose. When in doubt, favor simpler, more direct expression.

---
