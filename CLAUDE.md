# CLAUDE.md — OptionAdviser

> This file provides context for AI assistants (Claude, Copilot, etc.) working on the OptionAdviser repository. Keep it updated as the project evolves.

## Project Overview

**OptionAdviser** is a project for options trading analysis and advisory tooling. The repository is currently in its initial setup phase with no application code committed yet.

**Repository:** `manishsharma008/OptionAdviser`

## Repository Status

This repository is newly initialized. The sections below establish conventions and guidelines to follow as the project is built out. Update each section as code, configuration, and infrastructure are added.

## Directory Structure

```
OptionAdviser/
├── CLAUDE.md          # This file — AI assistant guidance
└── .git/              # Git repository
```

_Update this tree as directories and files are added._

## Tech Stack

_To be defined._ When choosing technologies, document them here. Example categories:

- **Language / Runtime:** (e.g., Python 3.12, Node.js 20, TypeScript 5.x)
- **Backend Framework:** (e.g., FastAPI, Express, Django)
- **Frontend Framework:** (e.g., React, Next.js, Vue)
- **Database:** (e.g., PostgreSQL, SQLite, MongoDB)
- **Data/Finance Libraries:** (e.g., pandas, NumPy, QuantLib, options pricing models)
- **Testing:** (e.g., pytest, Jest, Vitest)
- **Linting/Formatting:** (e.g., ESLint, Prettier, Ruff, Black)

## Build & Development Commands

_To be populated when build tooling is configured._ Common commands to document:

```bash
# Install dependencies
# <package-manager> install

# Run development server
# <command>

# Run tests
# <command>

# Run linter / formatter
# <command>

# Build for production
# <command>
```

## Testing

_No test framework configured yet._ When tests are added, document:

- Test framework and runner
- Test file naming convention (e.g., `*.test.ts`, `test_*.py`)
- Test directory structure
- How to run all tests vs. a single test file
- Any test fixtures or helpers

## Code Conventions

Follow these conventions when contributing code:

### General

- Write clear, self-documenting code; add comments only where logic isn't obvious
- Keep functions small and focused on a single responsibility
- Prefer explicit over implicit behavior
- Don't over-engineer — implement only what is needed now, not hypothetical future needs
- Avoid introducing security vulnerabilities (SQL injection, XSS, command injection, etc.)

### Naming

- Use descriptive, consistent names throughout the codebase
- Match the naming conventions of the chosen language/framework (e.g., `snake_case` for Python, `camelCase` for JavaScript/TypeScript)
- Name files to clearly reflect their contents

### Imports & Dependencies

- Keep dependencies minimal; justify new additions
- Group and order imports consistently (stdlib, third-party, local)
- Don't import unused modules

### Error Handling

- Handle errors at system boundaries (user input, external APIs, file I/O)
- Don't add redundant error handling for internal code paths that can't fail
- Provide meaningful error messages

## Git Workflow

### Branching

- **Main branch:** `main` (to be created with first commit)
- **Feature branches:** Use descriptive names like `feature/options-pricing`, `fix/calculation-error`
- AI assistant branches follow the pattern: `claude/<descriptor>-<session-id>`

### Commits

- Write concise, descriptive commit messages
- Use imperative mood: "Add pricing model" not "Added pricing model"
- Keep commits focused — one logical change per commit
- Don't commit secrets, credentials, or `.env` files

### Pull Requests

- Provide a clear title (under 70 characters) and summary
- Include a test plan or description of how changes were verified
- Reference related issues when applicable

## Environment & Configuration

- Store secrets and environment-specific values in `.env` files (never commit these)
- Use `.env.example` to document required environment variables
- Document any required API keys or external service dependencies here as they are added

## Architecture Decisions

_Document key architectural decisions here as they are made. Example format:_

### ADR-001: [Title]
- **Status:** Proposed / Accepted / Deprecated
- **Context:** Why was this decision needed?
- **Decision:** What was decided?
- **Consequences:** What are the trade-offs?

## Key Domain Concepts

Since this is an options trading advisory tool, common domain concepts include:

- **Options contracts** — Calls and Puts with strike prices, expiration dates, premiums
- **Greeks** — Delta, Gamma, Theta, Vega, Rho
- **Pricing models** — Black-Scholes, Binomial, Monte Carlo
- **Strategies** — Covered calls, spreads, straddles, strangles, iron condors
- **Market data** — Real-time and historical price feeds, implied volatility
- **Risk analysis** — Max loss, max profit, breakeven points, probability of profit

AI assistants should use correct financial terminology when working on this codebase.

## Updating This File

Keep CLAUDE.md current as the project evolves:

- **When adding a new technology:** Update the Tech Stack section
- **When adding build/dev commands:** Update the Build & Development Commands section
- **When establishing patterns:** Document them in Code Conventions
- **When making architecture decisions:** Add an ADR entry
- **When the directory structure changes significantly:** Update the tree diagram
