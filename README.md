# english-nudge

**Practice English passively while you work with AI.**

If you're a non-native English speaker who already chats with AI agents every day, every prompt is a natural chance to sharpen your phrasing—without opening a separate language app or breaking your flow. `english-nudge` appends one brief, optional phrasing tweak at the end of a response whenever there's something worth fixing.

## Example

**You:**

> I want opensource it on github.

**Assistant:**

> *(Answers your question completely first...)*
>
> *Quick phrasing tweak:* "I want **to open-source** it on **GitHub**." ("Want" needs "to" before another verb, "open-source" is usually hyphenated as a verb, and "GitHub" is capitalized.)

## Why use it

* **Learn in context**: Turns your real daily questions and tasks into effortless English practice.

* **Task first**: Finishes your actual request before offering a single-line tip—no lectures or interruptions.

* **Zero noise**: Silently skipped for non-English messages, pure code/commands, and already-natural English.

* **Easy to scan**: Bolds only the changed words with a short reason why.

## Installation

### Option 1: Install via CLI (`npx skills`)

Install directly from GitHub for compatible agents (Claude Code, Codex, Gemini CLI, Cursor, and others):

```
npx skills add longxylab/english-nudge

```

### Option 2: Agent Skills (`SKILL.md`)

Import [SKILL.md](https://www.google.com/search?q=.%2FSKILL.md) directly into any agent or tool that supports the `SKILL.md` format. For a manual folder setup, place `SKILL.md` inside:

```
skills/english-nudge/SKILL.md

```

### Option 3: Custom Instructions / System Prompt

Copy the body of `SKILL.md` (everything below the `---` YAML frontmatter) into your assistant's custom instructions or system prompt.

## Customization

Edit the format line in `SKILL.md` if you want:

* Stricter or looser feedback thresholds

* Explanations in your native language instead of English

* A different label or Markdown style

## License

MIT