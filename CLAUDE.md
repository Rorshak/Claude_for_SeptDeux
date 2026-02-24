# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Project**: Claude_for_SeptDeux
**Owner**: Rorshak
**Purpose**: This repository is set up for Claude-assisted development. This CLAUDE.md serves as the authoritative guide for AI assistants contributing to this project.

---

## Repository State

This repository is currently in its initial state. As the codebase grows, this file should be updated to reflect:

- The project's actual purpose and architecture
- Language/framework-specific conventions
- Test commands and build processes
- Environment setup requirements

---

## Git Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Claude-created branches: `claude/<task-description>-<session-id>`

### Commit Message Convention

Use the imperative mood and keep the subject line under 72 characters:

```
<type>: <short description>

<optional body explaining why, not what>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code restructuring without behavior change
- `test`: Adding or fixing tests
- `chore`: Build process, dependency updates, tooling

Examples:
```
feat: add user authentication endpoint
fix: correct off-by-one error in pagination
docs: update CLAUDE.md with test commands
```

### Pull Request Guidelines

- Keep PRs focused on a single concern
- Write a clear description of what changed and why
- Reference related issues in the PR body
- Ensure all checks pass before requesting review

---

## Development Conventions

### Code Style

- Prefer clarity over cleverness
- Keep functions small and single-purpose
- Avoid premature abstraction; don't create helpers for one-time use
- Remove unused code entirely rather than commenting it out

### Error Handling

- Validate at system boundaries (user input, external APIs)
- Do not add error handling for impossible scenarios
- Trust internal code and framework guarantees

### Security

- Never commit secrets, credentials, API keys, or tokens
- Use environment variables for all sensitive configuration
- Validate and sanitize all external input

---

## Working with AI Assistants

### What AI Assistants Should Do

1. **Read before modifying**: Always read existing files before making changes
2. **Stay focused**: Only change what is directly requested; avoid unrelated cleanup
3. **Be conservative**: Prefer simple, obvious solutions over clever ones
4. **Verify understanding**: Explore the codebase before proposing large changes
5. **Track progress**: Use task lists for multi-step work

### What AI Assistants Should Avoid

- Creating files unless strictly necessary
- Adding comments, docstrings, or type annotations to untouched code
- Adding backwards-compatibility shims for removed features
- Designing for hypothetical future requirements
- Using emojis unless explicitly requested
- Giving time estimates for tasks

### Making Changes

- Edit existing files rather than creating new ones whenever possible
- Keep diffs minimal and targeted
- Do not refactor surrounding code when fixing a bug
- Do not add extra logging, metrics, or validation beyond what is asked

---

## Environment Setup

As this project evolves, document setup steps here. A typical setup section looks like:

```bash
# Install dependencies
<install command>

# Copy environment variables
cp .env.example .env
# Edit .env with your values

# Run the application
<start command>
```

---

## Testing

As tests are added to this project, document how to run them here:

```bash
# Run all tests
<test command>

# Run a specific test file
<test command> <path/to/test>

# Run tests in watch mode
<watch command>
```

**Key testing conventions** (update as project evolves):
- Tests should live adjacent to the code they test, or in a dedicated `tests/` directory
- Each test should be independent and not rely on external state
- Use descriptive test names that explain the expected behavior

---

## Project Structure

Update this section as the project structure is established. A typical layout:

```
Claude_for_SeptDeux/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Human-facing project documentation
├── .env.example       # Template for environment variables
├── src/               # Source code
├── tests/             # Test files
└── docs/              # Additional documentation
```

---

## Keeping This File Current

This CLAUDE.md should be updated whenever:

- New tools, frameworks, or languages are added to the project
- Build, test, or lint commands change
- New conventions or patterns are established
- Significant architectural decisions are made

The goal is that any AI assistant (or new contributor) can read this file and have everything needed to work effectively in the codebase.
