---
name: conventional-commits
description: Writes Git commit messages in the Conventional Commits format from the staged changes. Use when the user asks to commit, to write or improve a commit message, to split changes into several commits, or to prepare a changelog-friendly history.
license: MIT
---

# Conventional Commits

Write a commit message that says what changed and why, in a format that release tools can parse.

## Steps

1. Run `git status --short` and `git diff --staged`.
2. If nothing is staged, show the changed files and ask which ones to include. Never run `git add -A` on your own.
3. Look for secrets in the diff: `.env` files, private keys, tokens. If you find one, stop and tell the user.
4. If the staged changes do unrelated things, suggest separate commits and say which files go in each.
5. Pick the type, then write the message.
6. Show the message. Run `git commit` only if the user asked you to commit.

## Format

```text
<type>(<optional scope>): <summary>

<optional body: why the change was needed>

<optional footer>
```

| Type | Use it for |
| --- | --- |
| `feat` | A new capability the user can see |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `refactor` | A code change with no change in behavior |
| `perf` | A change that makes something faster |
| `test` | Adding or fixing tests |
| `build` | Build system or dependencies |
| `ci` | CI configuration |
| `chore` | Anything else that does not touch the product code |

## Rules

- Keep the first line under 72 characters. Use the imperative: "add", not "added".
- Do not end the first line with a period.
- Use the body for the reason, not for a list of files. Skip it when the summary is enough.
- For a breaking change, add `!` after the type and explain it in a `BREAKING CHANGE:` footer.
- Match the language and scopes the repository already uses: check `git log --oneline -15`.

## Examples

```text
fix(auth): reject expired reset links

Links stayed valid after the password was changed, so an old email
could be used to take over the account.
```

```text
feat(api)!: return prices in minor units

BREAKING CHANGE: `price` is now an integer number of cents.
```
