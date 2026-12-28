# Working in this repository

## Before making changes

- Start with the [business documentation index](docs/README.md). Read the relevant sections and consult the [glossary](docs/glossary.md) for domain terms.
- Follow the [development workflow](guidelines/workflow.md) for discussion, execution, review and delivery.
- Read the [project guidelines](guidelines/project.md) alongside the applicable [engineering guidelines](guidelines/engineering.md). Explicit project exceptions take precedence within their stated scope.
- Inspect existing code and tests before changing behavior. Use the agreed vocabulary consistently across documentation, code and tests. Use English names for domain concepts in code.
- If the code and documentation disagree, describe the discrepancy and its impact. Clarify ambiguous behavior before changing it.

## Maintaining rules

Agents may propose changes to rules, but only the developer can authorize them.

- Look for reusable decisions, gaps, conflicts and outdated rules. Distinguish one-off solutions from lasting conventions.
- When proposing an addition, revision or removal, explain why, suggest the wording or identify the text to remove, and recommend a target file. The developer may change the wording, scope or file.
- Obtain explicit developer authorization before adding, changing or removing any rule, including business rules and these instructions. Approval to implement a solution does not authorize recording it as a rule.
- Check for conflicts and duplication. Apply only the authorized change in the agreed file and keep it within the approved scope.

## Maintaining documentation

- Keep business documentation and engineering guidelines independent. Keep references between the two here.
- Write business documentation in Ukrainian in `docs/`. Record approved behavior, constraints, examples and rationale. Distinguish rules from examples and initial configuration.
- For each domain, discuss the business rules, how administrators manage it and how customers interact with it. These topics can be agreed on separately.
- Describe each feature in full in the root of `docs/`, including business rules, customer workflows and public-facing behavior. Reserve `docs/admin/` for administrator-specific actions, settings and constraints. Define each rule once and link to it from related scenarios.
- Write this file and `guidelines/` in English. Keep shared guidance independent of the project, programming language and framework. Put local engineering decisions and exceptions in [project guidelines](guidelines/project.md).
- Include approved documentation updates in the same change. Add new domain terms to the glossary and link new business documents from the index. Follow each document's style.
- Leave implementation details in code and tests. Avoid duplicating field lists, database schemas, signatures, DTOs, queries and API contracts. Refactoring that preserves behavior does not require rewriting business documentation.
- When editing documentation, check examples against the rules and verify relative links.
