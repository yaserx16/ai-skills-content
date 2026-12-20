# AI Skills content

Skills and agents published on AI Skills. This repository is the source of truth for the files; the website only stores metadata and explanations.

## Structure

```text
skills/<skill-name>/SKILL.md          A skill, with optional scripts/ next to it
agents/claude/<name>.md               The same agent in each tool's format
agents/antigravity/<name>.md
agents/vscode/<name>.agent.md
```

## Rules

- Names use lowercase letters, digits and single hyphens, up to 64 characters. A skill's folder name and its `name` field must match.
- `description` is what makes a tool pick the skill. Say what it does **and when to use it**, in 80 to 1024 characters.
- Every agent needs all three files, each with `name` and `description`.
- Never commit secrets. This repository is public.

## Install a skill

Copy the command from the skill's page on the website. It needs Node.js 22.20 or later, and Git.

## License

[MIT](LICENSE)
