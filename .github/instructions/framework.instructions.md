---
applyTo: ".github/**"
---

# Framework Instructions

These instructions apply to all files under `.github/` in this repository.

## Agents

Files in `.github/agents/` define named Copilot agents.

- Use the `.agent.md` extension for all agent definition files.
- Required frontmatter: `name`, `description`, `skills`.
- Each agent must define: Primary Goal, Required Inputs, Responsibilities, Rules, Verification.
- Agents must not commit directly to `main`.
- Agents must not hardcode credentials, tokens, or secrets.

## Skills

Files in `.github/skills/` define reusable skill packages.

- Each skill lives in its own named subfolder: `.github/skills/<skill-name>/SKILL.md`.
- Required frontmatter: `name`, `description`.
- Each skill must define: When to Use, Prerequisites, Steps, Error Handling, Security.
- Supporting files belong inside the skill's subfolder, not at the root of `skills/`.

## Instructions

Files in `.github/instructions/` define path-specific Copilot guidance.

- Required frontmatter: `applyTo` targeting one or more file glob patterns.
- Instructions apply only when Copilot is working with files matching the `applyTo` pattern.
- Keep instructions concise. Avoid duplicating content already in `copilot-instructions.md`.

## Workflows

Files in `.github/workflows/` are GitHub Actions workflows.

- Do not modify `validate-copilot-agent.yml` unless the upstream framework is updated.
- All workflow changes go through pull requests against `main`.

## General Conventions

- All `.github/` changes go through pull requests. No direct commits to `main`.
- No hardcoded credentials, tokens, or secrets in any file.
- Avoid redundancy across agents, skills, instructions, and `copilot-instructions.md`.
