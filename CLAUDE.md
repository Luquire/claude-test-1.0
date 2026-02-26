# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository**: Luquire/claude-test-1.0
**Status**: Freshly initialized — no source files have been committed yet.

This repository is in its initial state. When source code, configuration, and tooling are added, this file should be updated to reflect the actual project structure, conventions, and workflows.

---

## Current State

The repository contains only:
- `.git/` — Git metadata directory
- `CLAUDE.md` — This file

There is no source code, build system, test suite, or CI/CD configuration yet.

---

## Development Branch

All work should be developed on branches prefixed with `claude/`. The current active branch is:

```
claude/claude-md-mm3j5l8wpj0h7arm-0Xg8G
```

Never push directly to `main` or `master` without explicit permission.

---

## Git Workflow

### Branching

- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- AI-assisted branches: `claude/<description>-<session-id>`

### Commits

Write clear, descriptive commit messages:

```
<type>: <short summary>

<optional body explaining why, not what>
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

### Pushing

Always push with tracking:

```bash
git push -u origin <branch-name>
```

If push fails due to network errors, retry with exponential backoff (2s, 4s, 8s, 16s — up to 4 retries).

---

## For AI Assistants

### Before Making Changes

1. Check the current branch: `git branch`
2. Confirm you are on the correct `claude/` branch before committing
3. Read existing files before editing them — never assume content
4. Prefer editing existing files over creating new ones

### When Adding Code

- Follow the language/framework conventions already present in the codebase
- Do not add features, refactors, or "improvements" beyond what was asked
- Do not add comments or docstrings to code you didn't change
- Keep solutions minimal and focused

### Security

- Never commit secrets, credentials, or `.env` files
- Do not introduce command injection, XSS, SQL injection, or other OWASP vulnerabilities
- Validate input at system boundaries (user input, external APIs); trust internal code

### File Management

- Do not create documentation files (`.md`) unless explicitly requested
- Do not create helper utilities or abstractions for one-time use
- Delete unused code rather than commenting it out or adding backwards-compatibility shims

---

## Updating This File

This CLAUDE.md should be updated whenever:

- A technology stack or framework is chosen
- A build system or package manager is set up
- A test framework is configured
- CI/CD pipelines are established
- Significant architectural decisions are made
- New conventions or patterns are adopted

When updating, replace the "Current State" section with accurate descriptions of the actual project structure, commands, and conventions.

---

## Template Sections (fill in as the project grows)

### Tech Stack

_To be documented once a stack is chosen._

### Project Structure

```
(document directory layout here)
```

### Installation & Setup

```bash
# (document setup commands here)
```

### Development

```bash
# (document dev server / build commands here)
```

### Testing

```bash
# (document test commands here)
```

### Linting & Formatting

```bash
# (document lint/format commands here)
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| _none yet_ | | |
