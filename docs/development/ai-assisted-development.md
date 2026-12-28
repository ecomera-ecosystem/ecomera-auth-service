# AI-assisted development

## Repository instructions

[`AGENTS.md`](../../AGENTS.md) is the repository's shared instruction file for Codex and other coding agents. It records verified project context, local engineering conventions, development workflow, and Definition of Done. Keep it concise and update it when the implementation or established conventions change.

## Agent Skills

Reusable, task-specific workflows live in `.agents/skills/<skill-name>/SKILL.md`. Each Skill has YAML frontmatter with a unique `name` and a `description` that says what work should activate it. Codex can use a Skill when its description matches the task; contributors can also invoke a Skill explicitly when supported by their Codex interface.

Create a Skill only for a recurring workflow that benefits from focused instructions beyond `AGENTS.md`. Use lowercase hyphenated names, keep instructions actionable and self-contained, avoid repeating repository-wide rules, and validate new or changed Skills with the Agent Skills validator when available. Remove stale details when code conventions change.

## Working with Codex

Give Codex the outcome, relevant constraints, and acceptance criteria. For cross-layer or risky work, ask for an inspection and implementation plan before changes. Have it inspect the current code and tests, make a focused change, run relevant checks, and report the exact commands and results. Review the complete Git diff yourself before committing or opening a pull request; those actions require explicit authorization.

## Keeping guidance current

When dependencies, API behavior, test infrastructure, or deployment integration changes, verify the new state in code and build configuration before updating guidance. Distinguish code-level support from external infrastructure that has not been verified. Prefer correcting an existing instruction over adding another general rule, and periodically remove guidance that no longer matches the repository.
