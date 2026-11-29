# Contributing to Open-Layer

These guidelines define the common development standards for Open-Layer projects maintained by Grupo EFE.

## Authority and scope

- Maintainers approve scope, architecture, technologies, major dependencies and licensing. Do not assume pending decisions are approved.
- Record significant decisions in Architecture Decision Records (ADRs). Supersede historical ADRs rather than rewriting them.
- Report vulnerabilities privately according to the security policy.

## Development workflow

- Follow GitHub Flow. Open an issue for significant bugs, features or technical decisions; trivial changes may proceed directly to a pull request.
- Branch from `main`. Use names such as `feat/123-description`, `fix/123-description` or `docs/description` when no issue exists.
- Keep one coherent objective per pull request. Prefer small, reviewable changes without arbitrary limits.
- Link related issues with `Closes #N` when the PR resolves them.
- Every change goes through a PR, applicable passing CI checks and human maintainer review. Use squash merge and delete merged branches.
- Do not push directly to `main` or rewrite published history.

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `ci`, `build`, `revert`. Scope is optional. Use `!` or a `BREAKING CHANGE` footer for incompatible changes. PR titles and squash commit messages must follow the same convention.

Example: `fix(api): validate request parameters`.

## Quality and security

- Test according to risk, covering critical business logic and security boundaries, including authorization, isolation, concurrency and idempotency where applicable.
- Never change tests merely to hide failures. Avoid unnecessary dependencies, duplication and dead code.
- Never include secrets or real customer, personal or financial data in source, logs or fixtures.
- Do not access production without authorization. Obtain explicit approval before destructive operations.
- Document contract, migration, security and deployment changes; plan backups, restoration and rollback where relevant.
- CI evolves with the project: formatting, lint, types, build, tests and security checks as applicable. Do not bypass required checks.

## Releases

- Follow [Semantic Versioning](https://semver.org/) and maintain a changelog following [Keep a Changelog](https://keepachangelog.com/).
- Verify artifacts before publication and obtain maintainer approval. `main` may contain unreleased changes.

## Project-specific requirements

Consult the repository's local documentation and `AGENTS.md` for architecture, commands and domain-specific constraints. Project-specific requirements may extend these standards; exceptions require explicit maintainer approval.

Public visibility does not imply a license to redistribute software. Consult each project's license.
