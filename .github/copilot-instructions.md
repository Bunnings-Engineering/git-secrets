# Copilot Instructions

## Project Overview

**git-secrets** is a Bunnings-Engineering tool designed to prevent developers from committing secrets and credentials into git repositories.

- **Organisation:** Bunnings-Engineering
- **Purpose:** Pre-commit/pre-push git hook tooling to detect and block accidental secret leaks
- **Status:** Early-stage / bootstrapping — the repository currently contains only a `README.md`

## Conventions

- Keep tooling shell-agnostic where possible (support Bash and PowerShell for cross-platform use in a retail/enterprise Windows + Linux environment)
- Follow the principle of least surprise: failing closed (block commits) is preferred over failing open
- Document all configurable patterns and their rationale

## Key Patterns to Detect

When implementing secret-scanning rules, cover at minimum:
- AWS access keys and secret keys
- Azure connection strings and SAS tokens
- API keys, tokens, and bearer credentials
- Private keys (PEM blocks)
- `.env` file contents with sensitive variable names

## Testing

- Unit-test each regex pattern against both matching (true positive) and non-matching (false positive) cases
- Integration tests should use throwaway git repositories

## Contributing

- Branch from `main`
- PR descriptions must include what patterns/rules were added or changed and why
- Do not commit real secrets even as test fixtures — use clearly synthetic placeholders (e.g., `AKIAIOSFODNN7EXAMPLE`)