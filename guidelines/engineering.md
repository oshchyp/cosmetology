# Engineering guidelines

## Principles

### Choosing a solution

Start with the observable outcome. Describe the usual scenario, important constraints and expected behavior on failure. Choose the simplest solution that meets those conditions.

- **KISS.** When two solutions meet the requirements equally well, prefer the one that is easier to explain, verify and change.
- **YAGNI.** Add extension points when you have a specific use case for them. Account for constraints already agreed upon.
- **DRY.** Consolidate implementations of the same rule that must change together. Similar calculations that change for different reasons can remain independent.

### Scope of a change

Preserve behavior outside the scope of the task. If a change requires refactoring, separate it from the behavior change so each step can be verified independently. Explain the benefits and costs of significant trade-offs.

## Architecture

### Responsibilities

Group decisions that change for the same reason. For each important rule, identify where to enforce it across all entry points. Other parts of the system should use that rule through a clear contract.

### Dependencies

- Separate calculations and decisions from data access and external actions when that makes rules easier to verify.
- Pass only necessary data across boundaries. Callers should not need to know another component's internals.
- When two components depend on each other, determine which owns the shared decision and whether the dependency can run in one direction.

### Consistency and failures

For multi-step operations, identify which changes must be atomic and what happens on partial failure. Before retrying an external action, determine whether it could already have succeeded. For example, a response timeout alone does not establish that the remote system failed.

Choose layers, modules, storage and data exchange methods according to the system's constraints. Record the rationale and consequences of significant decisions.

## Coding standards

### Naming and readability

- Use domain terms consistently. Give each concept one name.
- Express important units and meaning in the name or type. For example, a duration parameter should make the expected unit clear.
- Keep conditions readable. Give a compound condition a meaningful name when it expresses a distinct rule.
- Explain constraints and the reasons behind non-obvious decisions in comments. Remove comments that merely repeat the code.

### Data and errors

- Explicitly distinguish missing values, empty results and errors when the distinction affects behavior.
- Validate input at system boundaries. Enforce business constraints on every path that changes state.
- Make side effects predictable. Avoid silently modifying data passed by the caller.
- Handle errors where you can decide how to recover or report the failure to the caller. Preserve the cause and keep sensitive data out of messages.

Follow the repository's tool settings for formatting and automated mechanical checks.

## Testing

### What to test

Identify the observable outcome of each rule you change. Choose examples that distinguish correct behavior from likely mistakes. Cover boundary values, missing data and dependency failures when they affect the outcome.

### Choosing a test level

| Level | When to use it |
|---|---|
| Unit | You can verify the rule in isolation through its inputs and output. |
| Integration | The outcome depends on how components interact, on storage or on an external contract. |
| End-to-end | You need to verify a complete user scenario across real system boundaries. |

Choose the narrowest level that can detect the specific failure. If the risk lies at a boundary, test that boundary. Replacing both sides with test doubles cannot establish compatibility.

### Reliable tests

- Name each test after the condition and expected behavior.
- Isolate mutable data. Control time and randomness when they affect the result. Tests must pass in any order.
- Check outcomes and significant external actions. Avoid asserting the internal call sequence unless the contract requires it.
- When fixing a defect, reproduce it with a test first whenever possible and verify that the test passes after the fix.
