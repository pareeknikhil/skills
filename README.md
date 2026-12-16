# skills

A collection of plugins for coding agents. Install only the plugins you want; support varies by agent as noted below.

## comments-say-why

A one-skill plugin for coding agents that makes the agent write code comments that explain **why**, not **what**.

- Writes a comment only for what the code can't say: a reason, a constraint, a workaround, a warning, or units.
- Never writes comments that restate the code, describe history, or narrate the change (that belongs in the commit message).
- Removes comments that repeat the code, but only on lines it is already editing. Everything else is left alone.
- Never deletes docstrings, license headers, TODOs, lint or tool directives, or generated-file markers.

Works with any language. The agent can select the skill when writing or editing code; it is not an always-on session rule. No hook or script is required.

The instructions are in [SKILL.md](plugins/comments-say-why/skills/comments-say-why/SKILL.md).

### Try it

Register the marketplace first using the [installation instructions](#installation). For Claude Code, run in your terminal:

```bash
claude plugin install comments-say-why@pareeknikhil
```

Then ask your coding agent to write or edit some code and look at the comments it produces.

## straight-answers

A small plugin for coding agents with seven rules: answer first, match detail to the question's complexity, use plain words, don't just agree, discuss and ask before any change, show changes clearly, and avoid filler.

Invoke straight-answers and ask the agent to follow it throughout the session.
Automatic selection is also possible, but session-wide activation is not guaranteed.
No hooks or scripts are required.

The instructions are in [SKILL.md](plugins/straight-answers/skills/straight-answers/SKILL.md).

### Try it

After registering the marketplace, run in your terminal:

```bash
claude plugin install straight-answers@pareeknikhil
```

Start a new Claude Code session and invoke `/straight-answers:straight-answers`. Ask it to follow the skill throughout the session.

## Installation

Register `pareeknikhil/skills` once in each coding tool you use, then install either or both plugins using the steps below.

### Claude Code

Run these commands separately inside a Claude Code session:

```text
/plugin marketplace add pareeknikhil/skills
/plugin install comments-say-why@pareeknikhil
/plugin install straight-answers@pareeknikhil
```

Start a new session after installation.

### Codex CLI

Run these commands in your terminal:

```bash
codex plugin marketplace add pareeknikhil/skills
codex plugin add comments-say-why@pareeknikhil
codex plugin add straight-answers@pareeknikhil
```

Start a new session after installation. Invoke `$straight-answers` and ask it to follow the skill throughout the session.

### Cursor

Register the marketplace in your terminal using Cursor's CLI:

```bash
cursor-agent plugin marketplace add https://github.com/pareeknikhil/skills
```

Then install the plugins interactively:

1. Run `cursor-agent` and type `/plugin`.
2. Open the **Marketplace** tab and select `comments-say-why`, `straight-answers`, or both.
3. Install each selected plugin, choosing **User** or **Project** scope.

Adding the marketplace does not install its plugins. User-scope installations are also available in the Cursor editor. See [Cursor's installation guidance](https://forum.cursor.com/t/unable-to-find-a-cli-command-to-install-a-cursor-plugin-after-adding-its-marketplace-repository/166016).

## License

MIT License. See [LICENSE](LICENSE).
