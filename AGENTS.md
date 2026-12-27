# Working in this repository

## Before making changes

- Start with the [documentation index](docs/README.md). Read the sections relevant to the task, including the [glossary](docs/business/glossary.md) for domain terms.
- Read [project-specific guidance](docs/development/project.md) alongside the applicable engineering guidelines. Explicit project exceptions take precedence within their stated scope.
- Inspect existing code and tests before changing behavior. Use the agreed vocabulary consistently across documentation, code and tests.
- Do not introduce new business rules without approval. If the code and documentation disagree, describe the discrepancy and its impact. Clarify ambiguous behavior before changing it.

## Keeping documentation useful

- Record approved domain behavior, constraints, examples and rationale in `docs/business/`. Distinguish rules from examples and initial configuration.
- Keep shared guidance in `docs/development/` independent of the project, language and framework. Put local engineering decisions and exceptions in `docs/development/project.md`.
- Update affected documents in the same change. Add new terms to the glossary and link new documents from the index. Follow the language and style of each document.
- Leave implementation details in code and tests. Avoid duplicating field lists, database schemas, signatures, DTOs, queries and API contracts. Refactoring that preserves behavior does not require rewriting business documentation.

## Verification

- Check affected behavior with appropriate tests. Report what was verified and any remaining gaps.
- When editing documentation, check examples against the rules and verify relative links.
