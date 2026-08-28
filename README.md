# make-knowledge-cards

`make-knowledge-cards` is a Codex Skill that turns pasted articles or local Markdown and plain-text files into concise knowledge cards for review and study.

The Skill extracts the source's most important ideas, removes repetition, and keeps every card focused on one knowledge point. It aims for 5–8 cards but produces fewer when the source does not contain enough distinct information.

## Features

- Extracts central concepts, claims, mechanisms, distinctions, and procedures.
- Produces one distinct knowledge point per card.
- Removes rhetorical repetition and nonessential details.
- Preserves the source language unless another language is requested.
- Uses only information supported by the source.
- Includes a source-supported example or a self-check question on every card.
- Adjusts the number of cards to the source's actual information density.

## Requirements

- Codex with Skill support.
- An article pasted into the prompt, or a local `.md`, `.markdown`, or `.txt` file.

The Skill has no runtime dependencies and includes no custom scripts.

## Installation

Copy the Skill directory into your Codex skills directory:

```text
<CODEX_HOME>/skills/make-knowledge-cards/
├── SKILL.md
└── agents/
    └── openai.yaml
```

If `CODEX_HOME` is not configured, the default personal skills directory is usually `~/.codex/skills`.

## Usage

Invoke the Skill by name and provide either pasted text or a supported local file.

### Pasted article

```text
Use $make-knowledge-cards to turn the following article into knowledge cards:

<paste article here>
```

### Local file

```text
Use $make-knowledge-cards to create knowledge cards from ./notes/attention.md.
```

### Request another output language

```text
Use $make-knowledge-cards to turn ./notes/attention.txt into knowledge cards written in Chinese.
```

## Output format

Each card follows this structure:

```markdown
## Card N: <specific title>

**Core knowledge:** <one concise, self-contained knowledge point>

**Explanation:** <a brief explanation grounded in the source>

**Example:** <a source-supported example>
```

When the source does not contain a suitable example, the final field becomes a self-check question:

```markdown
**Self-check:** <a question answerable from the card and source>
```

## Example

Input:

```text
Spaced practice means reviewing material across multiple sessions instead of concentrating all study into one session. The delay between reviews makes retrieval more effortful, which can strengthen later recall.
```

Output:

```markdown
## Card 1: Spaced practice

**Core knowledge:** Spaced practice distributes review across multiple sessions rather than concentrating it in one session.

**Explanation:** Delays between reviews make retrieval more effortful and can strengthen later recall.

**Self-check:** How does spaced practice distribute study over time?
```

Only one card is produced in this example because the input contains one distinct knowledge point. The Skill does not split content merely to reach the usual 5–8 card target.

## Supported inputs

- Text pasted directly into the conversation.
- Local Markdown files: `.md` and `.markdown`.
- Local plain-text files: `.txt`.

## Limitations

The Skill does not directly support:

- Web-page fetching.
- PDF documents.
- Images or scanned documents.
- Anki deck creation or export.
- Graphical card interfaces.

Convert unsupported source material to Markdown or plain text before using the Skill. The Skill will not invent missing facts, examples, definitions, or conclusions.

## Project structure

```text
.
├── README.md
└── skills/
    └── make-knowledge-cards/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

- `SKILL.md` contains the selection rules, output contract, and quality checks.
- `agents/openai.yaml` contains the display name, short description, and default invocation prompt used by Codex.

## Validation

Validate the Skill with the official `quick_validate.py` script included with `skill-creator`:

```powershell
python <path-to-skill-creator>/scripts/quick_validate.py ./skills/make-knowledge-cards
```

A successful validation prints:

```text
Skill is valid!
```

The validator checks the Skill structure, name, frontmatter, and unfinished scaffold placeholders. It does not replace behavioral testing with realistic source articles.

## Contributing

Contributions should keep the Skill focused and dependency-free. When proposing a change:

1. Preserve the rule that each card covers exactly one knowledge point.
2. Test short, long, repetitive, conceptual, and procedural source texts.
3. Confirm that unsupported claims or examples are never added.
4. Run the official validator before submitting the change.

## License

This project is licensed under the [MIT License](./LICENSE).
