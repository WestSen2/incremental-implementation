# Definition of Done

A standing, project-wide bar that every change must clear before it counts as done. Acceptance criteria vary per task and answer whether the right thing was built. The Definition of Done is stable and answers whether the work meets the project's completion standard.

This bundled reference is self-contained. It does not require any other skill or repository file.

## Definition of Done versus acceptance criteria

| | Acceptance criteria | Definition of Done |
|---|---|---|
| Scope | Specific to one task or specification | Applies to every increment |
| Changes | Different for each item | Fixed and reused |
| Answers | "Did we build this thing?" | "Is it ready?" |
| Owner | Defined when planning the task | Defined for the project |
| Example | "User can reset a password through an email link" | "Tests pass, no regressions, docs updated" |

Both are required. Skipping either leaves work that only looks finished.

## Standing checklist

Apply the relevant items before declaring a change done. Record unavailable checks and environmental limitations rather than silently treating them as passes.

### Correctness

- [ ] All acceptance criteria for the task are met
- [ ] Code runs and behaves as intended, verified at runtime rather than only compiled or type-checked
- [ ] New behavior is covered by tests that fail without the change and pass with it, where the existing test stack supports this
- [ ] Existing tests still pass and no regressions were introduced
- [ ] Edge cases and error paths are handled, not only the happy path

### Quality

- [ ] Naming and structure reveal intent without comments that merely restate the code
- [ ] Business logic is not duplicated unnecessarily
- [ ] No dead code, stray debug output, or commented-out implementation remains
- [ ] Changes are scoped to the task with no unrelated refactors
- [ ] Existing linting and formatting checks pass where available

Review correctness, readability, consistency, complexity, and risk. Prefer the simplest change that satisfies the requirement. Do not reduce public behavior or reliability just to make a checklist easier to satisfy.

### Integration

- [ ] The change works with the rest of the system, not only in isolation
- [ ] Database migrations, configuration changes, and feature flags are accounted for
- [ ] Backward compatibility is considered for every public interface or API change
- [ ] Relevant cross-package or cross-service contracts are verified

### Documentation

- [ ] Public interfaces, APIs, and user-facing behavior are documented
- [ ] Architectural decisions worth preserving are recorded using the project's existing convention
- [ ] Documentation describes the current state and distinguishes verified facts from assumptions
- [ ] Commands, examples, and claims in changed documentation were checked against evidence

### Ship readiness

- [ ] Security implications are reviewed for untrusted input, authentication, authorization, and data handling
- [ ] Observability is addressed for new critical paths where the project uses logs, metrics, or traces
- [ ] A rollback or restoration path exists for risky changes
- [ ] A human has reviewed and approved before merge, deployment, or release when required
- [ ] No merge, deployment, release, commit, or push is performed automatically by this workflow

## How to apply

- **Per task:** confirm Correctness and Quality before checking the task off.
- **Per feature:** confirm Integration and Documentation before considering the feature complete.
- **Per release:** use the full checklist as the floor, then add the project's release-specific gates.

Tailor the standing checklist to the project deliberately, then reuse it consistently. Do not lower the bar because of deadline pressure. A task may carry additional acceptance criteria, but those criteria do not replace the standing quality floor.

Version control is not a completion shortcut. Work can be verified and ready for review while remaining uncommitted. Commit and push only when the user explicitly requests those actions.

## Red flags

- "It is done, I just have not run it yet": unverified work is not done
- "Tests pass" used as a synonym for done while runtime behavior, regressions, or documentation are ignored
- A different quality bar applied because of deadline pressure
- Acceptance criteria treated as the whole completion standard
- Done declared before required human review
- A commit or push treated as mandatory without explicit user authorization
