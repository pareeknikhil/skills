# Skills

Practical skills for better AI-assisted software development—because developers still own the decisions.

Install only the plugins you want. Support varies by coding agent, as noted below.

## 1. Available skills

> ### 1.1 `comments-say-why`
>
> **Purpose:** Keep code comments focused on **why**, not **what**.
>
> - Adds comments only for reasons, constraints, workarounds, warnings, or units.
> - Avoids comments that repeat the code or narrate a change.
> - Removes redundant comments only on lines the agent is already editing.
> - Preserves docstrings, license headers, TODOs, tool directives, and generated-file markers.
>
> **Best for:** Writing or editing code in any language. The skill is selected per task and is not an always-on session rule.
>
> [Read the skill instructions](plugins/comments-say-why/skills/comments-say-why/SKILL.md)

> ### 1.2 `straight-answers`
>
> **Purpose:** Get direct, clear answers and easy-to-review code changes—not automatic agreement.
>
> - Answers the question first and matches detail to the task.
> - Uses plain language and checks facts instead of simply agreeing.
> - Proposes changes before editing and waits for approval.
> - Shows proposed edits with file locations and focused diffs.
> - Avoids filler and unnecessary options.
>
> **Best for:** Sessions where you want concise answers and explicit approval before changes. Invoke it directly when you want it applied throughout the session.
>
> [Read the skill instructions](plugins/straight-answers/skills/straight-answers/SKILL.md)

Both plugins are instruction-only: no hooks or scripts are required.

## 2. Installation

Register `pareeknikhil/skills` once in each coding tool, then install either or both plugins.

### 2.1 Claude Code

Run these commands separately inside a Claude Code session:

```text
/plugin marketplace add pareeknikhil/skills
/plugin install comments-say-why@pareeknikhil
/plugin install straight-answers@pareeknikhil
```

Start a new session after installation.

### 2.2 Codex CLI

Run these commands in your terminal:

```bash
codex plugin marketplace add pareeknikhil/skills
codex plugin add comments-say-why@pareeknikhil
codex plugin add straight-answers@pareeknikhil
```

Start a new session after installation.

### 2.3 Cursor

Register the marketplace in your terminal:

```bash
cursor-agent plugin marketplace add https://github.com/pareeknikhil/skills
```

Then install the plugins interactively:

1. Run `cursor-agent` and type `/plugin`.
2. Open the **Marketplace** tab and select `comments-say-why`, `straight-answers`, or both.
3. Install each selected plugin using **User** or **Project** scope.

Adding the marketplace does not install its plugins. User-scope installation is also available in the Cursor editor. See [Cursor's installation guidance](https://forum.cursor.com/t/unable-to-find-a-cli-command-to-install-a-cursor-plugin-after-adding-its-marketplace-repository/166016).

## 3. Try the skills

### 3.1 `comments-say-why`

Ask your coding agent to write or edit code, then inspect whether its comments explain a reason or constraint instead of restating the code.

### 3.2 `straight-answers`

- **Claude Code:** Invoke `/straight-answers:straight-answers`.
- **Codex CLI:** Invoke `$straight-answers`.

Ask the agent to follow the skill throughout the session.

## 4. License

MIT License. See [LICENSE](LICENSE).
