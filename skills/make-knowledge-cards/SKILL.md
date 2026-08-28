---
name: make-knowledge-cards
description: Convert pasted articles or local Markdown and plain-text files into a concise set of knowledge cards. Use when a user wants the most important ideas extracted for review or study; do not use for web pages, PDFs, Anki export, or graphical card interfaces.
---

# Make Knowledge Cards

Turn the source into a compact study aid that stays faithful to the source.

## Accepted input

- Use text pasted by the user, or read a user-provided local `.md`, `.markdown`, or `.txt` file.
- If the source is a web page, PDF, Anki deck, image, or another unsupported format, explain that it is unsupported and ask the user to paste or provide the content as Markdown or plain text. Do not fetch or convert it as part of this skill.

## Select the knowledge

1. Identify the source's central claims, concepts, mechanisms, distinctions, or procedures.
2. Merge overlapping points and omit introductions, transitions, rhetorical repetition, and minor details unless they are necessary to understand a core idea.
3. Aim for 5–8 cards. Produce fewer when the source does not contain enough distinct, important ideas; never split one idea merely to reach the target.
4. Keep exactly one knowledge point per card. Split a card only when it contains independently useful ideas.
5. Use only information supported by the source. Do not invent facts, examples, implications, definitions, or answers. When the source is ambiguous, preserve the uncertainty or omit the point.

## Write the cards

Preserve the source language unless the user asks for another language. Present the cards in source order when that helps comprehension; otherwise order them from foundational to more specific ideas.

Use this structure for every card:

```markdown
## Card N: <specific title>

**Core knowledge:** <one concise, self-contained knowledge point>

**Explanation:** <a brief explanation grounded in the source>

**Example:** <a source-supported example>
```

If the source does not provide a suitable example, replace `**Example:**` with a `**Self-check:**` question that can be answered solely from the card and source. Do not create a hypothetical example and present it as source material.

Before returning the cards, verify that each card covers one distinct point, repeated content has been removed, every statement is traceable to the source, and the number of cards reflects the source's actual information density.
