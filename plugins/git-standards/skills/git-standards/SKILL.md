---
name: git-standards
description: Apply consistent branch names, commit messages, and pull request titles and descriptions. Use when naming or creating a branch, preparing or creating a commit, or creating or updating PR text—not for implementing code changes.
---

# Git standards

Apply the fixed conventions below across repositories. Do not infer a different
style from recent commits or PRs. If an explicit repository instruction conflicts
with these conventions, flag the conflict.

## Scope

- Inspect Git state and relevant diffs as needed to write accurate names and text.
- Before branch or PR operations, identify the actual source branch, upstream
  repository, target branch, and destination remote. Do not assume `origin` is
  upstream or that the default branch is named `main`.
- This skill does not prescribe code changes, formatting, test execution,
  CI monitoring, repository setup, or release management.
- Perform only the requested operation. A request for suggested names or text
  does not authorize creating branches, committing, pushing, or publishing a PR.

## Branches

- For a new contribution, branch from the latest upstream base branch.
- Create one branch per change using `feature/<short-kebab-case>`.
- Use lowercase words separated by hyphens, complete project terms, and correct
  spelling, such as `feature/reset-history`. Use `feature/`, not `feat/`.
- For an existing contribution, continue on its current branch. Do not rename a
  branch associated with an open PR just to match this convention.
- Do not commit directly to the default or protected base branch.

## Commits

- Use `<type>: <imperative summary>` with no space before the colon and no
  trailing period.
- Choose the type that describes the committed changes:
  - `feat`: add a capability.
  - `fix`: correct a bug.
  - `refactor`: restructure code without intentionally changing behavior.
  - `style`: formatting-only changes.
  - `docs`: documentation changes.
  - `test`: add or update tests.
  - `build`: build tooling, packaging, or distribution changes.
  - `ci`: continuous-integration or automated release workflow changes.
  - `chore`: maintenance not covered by another type.
- Examples: `fix: reset plot history` and `refactor: share reset handling`.
- Include only the requested changes in the commit.
- Base the message on the staged diff. When suggesting a message for unstaged
  work, make clear which changes it describes.
- Before creating a commit, run `git diff --check` for unstaged changes and
  `git diff --cached --check` for staged changes. Report any whitespace errors.

## Pull requests

- Target the intended upstream base branch identified above.
- Use an action-oriented, sentence-case title without a commit-type prefix or
  trailing period, such as `Reset all plots together`.
- Describe the final changes in the full PR diff, including corrections made
  during review. Explain the problem and resulting behavior; omit abandoned
  approaches and conversational history.
- Always include `## Summary` and `## Validation`. Preserve additional sections
  required by the repository's PR template.
- Keep `Summary` concise: explain the purpose and resulting change.
- Add `## Changes` when the implementation details need a separate explanation.
  For changes spanning distinct areas, use descriptive topic headings instead,
  such as `Visualization`, `Acquisition`, and `Maintenance`.
- Use `Changes` rather than `What changed`, and `Validation` rather than
  `Testing`, to keep section names consistent.
- Add `## Notes` only for relevant context not covered elsewhere.
- Omit unnecessary sections and avoid repeating the same details.
- Use this minimal structure for small PRs, replacing the placeholders:

```markdown
## Summary

- <What changed and why.>

## Validation

- <Checks already performed and their results.>
```

- Report only observed or supplied validation results. Mention checks known not
  to have run and their reasons when available. If no results are available,
  write `Validation results not provided.`
- Add `Closes #<number>` only when merging fully resolves that issue.
- Push, create, or update a PR only when requested.
