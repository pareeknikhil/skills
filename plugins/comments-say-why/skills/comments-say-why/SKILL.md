---
name: comments-say-why
description: Use whenever you write or edit code in any language. Write a comment only when it explains something the code cannot say (a reason, constraint, workaround, warning, or unit); never restate the code or narrate the change. On lines you are already editing, remove comments that only repeat the code.
---

# Comments say why

Code says what it does. A comment earns its place only by saying what the code cannot.

Explain only reasons supported by the code, documentation, or user-provided context. Never invent intent, constraints, or issue references.

## Write a comment only for

- **A reason that isn't obvious:** `# Retry 3 times: the auth API often fails on the first call.`
- **A constraint or invariant:** `// Keep this list sorted by date; the binary search below depends on it.`
- **A workaround with an issue reference:** `# Workaround: the HTTP library drops headers on redirects (issue #1234); remove after upgrading.` (Illustrative issue number; use a verified reference.)
- **A warning:** `// Deletes the files permanently; there is no undo.`
- **Units or assumptions:** `timeout = 30  # seconds`

## Never write

| Kind | Wrong | Instead |
|---|---|---|
| Repeats the code | `// Loop over users` above a loop over users; `# Get the user` above `user = get_user(id)` | No comment |
| Describes the change, not the code | `# Now we also validate the email`; `// Removed the cache because it causes stale reads` | Commit message |
| Pointing at line numbers or files | `// See line 95 of utils.py` | Name of the function or symbol `// See parse_user()` |

If a comment is needed to explain *what* a block does, prefer a clearer name. When within the requested scope, extract a well-named function or rename the variable.

## Cleaning up: only on lines you are already editing

Delete an existing comment only if both are true:
1. It just repeats what the code says, and
2. It sits on or directly above a line you are changing anyway.

Leave every other existing comment alone, even if it is clutter. Unrelated deletions make a commit harder to review.

## Never delete

- Docstrings and API doc comments (`"""..."""`, `/**...*/`, `///`). They are documentation and not "why" comments. Update docstrings when your code changes make them inaccurate.
- License and copyright headers.
- `TODO` / `FIXME` notes, especially ones that link to an issue or ticket.
- Lint and tool directives: `# noqa`, `# type: ignore`, `// eslint-disable-next-line`, `# pragma`, `//go:` lines, `@ts-expect-error`.
- Markers that tools rely on, such as generated-file headers and code-owners or region markers.

## Check before finishing

For each comment you added: would a reader lose something real if it were deleted? If not, delete it.
