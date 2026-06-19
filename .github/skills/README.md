# Skills

This folder contains reusable skill definitions for the GitHub Copilot Adoption Framework.

## What Is a Skill

A skill is a packaged, step-by-step workflow that an agent can follow to complete a
specific task. Skills are self-contained: they include all steps, error handling, and
security rules needed to complete the task without relying on context outside the skill file.

## Folder Structure

Each skill lives in its own named subfolder containing a `SKILL.md`:

```
.github/skills/<skill-name>/SKILL.md
```

A skill folder may also include supporting files the skill depends on.

## Frontmatter Schema

Every `SKILL.md` must include:

```yaml
---
name: skill-name
description: >
  What this skill does and when to use it.
---
```

## Skill Structure

Each `SKILL.md` must define:

- **When to Use** — trigger phrases and conditions where this skill applies
- **Prerequisites** — what must be true before the skill can run
- **Steps** — numbered, sequential steps with commands where applicable
- **Error Handling** — a table of known failure cases and their resolutions
- **Security** — constraints specific to this skill

## Conventions

- One skill per subfolder.
- Skill names must be unique across this folder.
- Skills must not hardcode credentials, tokens, or secrets.
- Keep steps concrete and verifiable.
- Supporting files belong inside the skill's subfolder, not at the root of `skills/`.
