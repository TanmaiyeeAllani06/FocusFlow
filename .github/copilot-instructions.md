# Copilot Instructions

This repository follows the GitHub Copilot Adoption Framework.

## Project Context

<!-- Tech stack, app domain, and target environment -->

## Coding Conventions

- Match existing code style, naming, and patterns in this repository
- Use strict typing where the language supports it
- Wrap external/async calls in error handling; never swallow errors

## Architecture

<!-- Folder structure, state management, and data flow conventions -->

## Testing

<!-- Test framework, coverage expectations, and naming conventions -->

## Prohibited Practices

- No hardcoded credentials, tokens, or secrets
- No deprecated APIs or patterns
- If a library or API is unfamiliar, ask rather than guess

## Framework Structure

- `.github/agents/` - agent definitions
- `.github/skills/` - reusable skills
- `.github/instructions/` - path-specific instructions (`applyTo`)
- `.github/workflows/` - automation workflows
