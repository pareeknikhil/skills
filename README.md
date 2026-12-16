# skills

A collection of plugins for coding agents. Install only the plugins you want; support varies by agent as noted below.

## comments-say-why

A one-skill plugin for coding agents that makes the agent write code comments that explain **why**, not **what**.

- Writes a comment only for what the code can't say: a reason, a constraint, a workaround, a warning, or units.
- Never writes comments that restate the code, describe history, or narrate the change (that belongs in the commit message).
- Removes comments that repeat the code, but only on lines it is already editing. Everything else is left alone.
- Never deletes docstrings, license headers, TODOs, lint or tool directives, or generated-file markers.

Works with any language. The agent can select the skill when writing or editing code; it is not an always-on session rule. No hook or script is required.

### Try it

Register the marketplace first using the [installation instructions](#installation). For Claude Code, run in your terminal:

```bash
claude plugin install comments-say-why@pareeknikhil
```

Then ask your coding agent to write or edit some code and look at the comments it produces.

## straight-answers

A small plugin for coding agents with seven rules: answer first, match detail to the question's complexity, use plain words, don't just agree, discuss and ask before any change, show changes clearly, and avoid filler.

The rules are in [straight-answers.mdc](plugins/straight-answers/rules/straight-answers.mdc). Automatic loading depends on the agent:

- **Claude Code:** the [SessionStart hook](plugins/straight-answers/hooks/hooks.json) loads the rules at session start, on resume, after `/clear`, and after compaction. See [Claude's hook reference](https://code.claude.com/docs/en/hooks#sessionstart).
- **Codex:** the existing hook is declared in the portable manifest. OpenAI currently documents bundled plugin hooks for manual desktop installs; the user must review and trust the hook before it runs. Do not assume automatic loading in every Codex client. See [OpenAI's bundled hook guidance](https://developers.openai.com/plugins/build/plugins#bundled-mcp-servers-and-lifecycle-hooks).
- **Cursor:** loads the shared rules file as a native rule with `alwaysApply: true`. No hook is required.

The hook uses `cat` and requires a compatible shell. Windows is untested.

### Try it

After registering the marketplace, run in your terminal:

```bash
claude plugin install straight-answers@pareeknikhil
```

Start a new Claude Code session, then ask a yes/no question and check that the first line answers it.

## Installation

Once the repository is published at `pareeknikhil/skills`, register it once in Claude Code or Codex and install either or both plugins. Cursor's local installation steps are below.

### Claude Code

Run these commands separately inside a Claude Code session:

```text
/plugin marketplace add pareeknikhil/skills
/plugin install comments-say-why@pareeknikhil
/plugin install straight-answers@pareeknikhil
```

Start a new session after installation.

### Codex

Run these commands in your terminal:

```bash
codex plugin marketplace add pareeknikhil/skills
codex plugin add comments-say-why@pareeknikhil
codex plugin add straight-answers@pareeknikhil
```

Start a new session after installation. For `straight-answers`, the hook support and trust requirements above still apply.

### Cursor

For a local installation in the Cursor editor:

1. Clone or download this repository.
2. Copy either or both plugin folders from `plugins/` into `~/.cursor/plugins/local/`, preserving each folder's name and hidden `.cursor-plugin` directory.
3. Restart Cursor or run **Developer: Reload Window**, then confirm the plugin appears under **Customize**.

Local plugin imports must be allowed; Enterprise users may need administrator approval. See [Cursor's local plugin instructions](https://cursor.com/docs/plugins#test-plugins-locally).

Both plugins have local loading configured; end-to-end behaviour still needs testing. Local copies do not receive marketplace updates; replace the copied folders when updating.
