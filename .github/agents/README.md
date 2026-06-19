# Agents

This folder contains named agent definitions for the GitHub Copilot Adoption Framework.

## What Is an Agent

An agent is a scoped role definition that tells GitHub Copilot how to behave when
assigned a specific task. Each agent references one or more skills and defines clear
responsibilities, rules, and verification criteria.

## File Naming

Agent files use the `.agent.md` extension:

```
.github/agents/<agent-name>.agent.md
```

## Frontmatter Schema

Every agent file must include:

```yaml
---
name: agent-name
description: >
  What this agent does and when to use it.
skills:
  - skill-name
---
```

## Agent Structure

Each agent file must define:

- **Primary Goal** — the single main outcome this agent is responsible for
- **Required Inputs** — what information the agent needs before acting
- **Responsibilities** — each action the agent performs, specific and verifiable
- **Rules** — constraints and guardrails
- **Verification** — how the agent confirms its work is complete

## Conventions

- One agent per file.
- Agent names must be unique across this folder.
- Agents must not hardcode credentials, tokens, or secrets.
- Agents must raise pull requests. Never commit directly to `main`.
