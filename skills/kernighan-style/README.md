# Kernighan Writing Style Transformation

Transform technical writing into Brian Kernighan's clear, direct, building-blocks-based style.

## Usage

**File mode:**
```
/kernighan-style path/to/document.md
```

Reads the file, transforms it, and asks for confirmation before overwriting.

**Text mode:**
```
/kernighan-style "Your technical text here..."
```

Returns transformed text immediately.

## What It Does

Applies five categories of transformations:

1. **Sentence-level**: Active voice, one idea per sentence, concrete terms, remove filler
2. **Paragraph-level**: Why before how, building blocks, short paragraphs, contrast/comparison
3. **Code integration**: Preserve code, add context before/after
4. **Voice/tone**: Conversational authority, remove jargon, specificity, technical honesty
5. **Organization**: Logical dependencies, motivation first, modular structure

## Examples

**Before:**
> The system leverages a robust mechanism to enhance processing capabilities when data is received.

**After:**
> The system uses a hash table to process data faster.

**Before:**
> You should first create a configuration object in order to initialize the system.

**After:**
> Create a configuration object. Pass it to `initialize()`.

## References

Based on the writing style of Brian W. Kernighan from:
- *The C Programming Language* (with Dennis Ritchie)
- *The Unix Programming Environment* (with Rob Pike)
- *The Elements of Programming Style* (with P.J. Plauger)
