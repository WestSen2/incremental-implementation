---
name: incremental-implementation
description: Deliver software changes in thin, verifiable vertical slices with explicit scope control, safe defaults, and rollback-friendly edits. Use for multi-file features, plan execution, refactors, feature-flag rollouts, or any change too large to verify confidently in one pass. Never commit or push automatically.
---

# Incremental Implementation

## Overview

Build in thin vertical slices. Implement one small, coherent piece, test it, verify it, then expand. Each increment should leave the system working and testable. Keep the user's Git state under the user's control.

## Version-control boundary

Never run `git commit` or `git push` automatically. A request to implement, fix, finish, or verify a task is not permission to commit or push. Do not interpret this checklist, an upstream workflow, or a repository convention as authorization.

Only commit or push when the user explicitly requests that specific action. Keep the requested commit or push separate from implementation and verification, and do not add unrelated changes. Do not amend, rewrite history, create tags, or publish branches without separate explicit authorization. Other Git mutations also require user approval. Read-only inspection such as `git status`, `git diff`, and `git log` is allowed.

## When to use

- Implementing a multi-file change
- Building a feature from a task breakdown
- Refactoring existing code
- Rolling out behavior behind a feature flag
- Tempted to write roughly 100 lines or more before testing

A single-file, single-function change may already be minimal enough not to need slicing.

## The increment cycle

```text
IMPLEMENT -> TEST -> VERIFY -> REVIEW -> NEXT SLICE
    ^                                  |
    +----------------------------------+
```

For each slice:

1. **Implement** the smallest complete piece of functionality.
2. **Test** with the repository's existing test stack, adding a focused test when appropriate.
3. **Verify** runtime behavior, build, types, and lint as applicable.
4. **Review** the diff for scope, correctness, and rollback risk. Read `git diff` rather than staging or committing automatically.
5. **Continue** with the next slice, carrying forward verified work. Commit or push only if separately and explicitly requested by the user.

If verification fails, fix or narrow the current slice before expanding scope.

## Slicing strategies

### Vertical slices, preferred

Build one complete path through the stack:

```text
Slice 1: Create a task: storage, API, and basic UI
         Verify that a user can create one task.

Slice 2: List tasks: query, API, and UI
         Verify that created tasks appear.

Slice 3: Edit tasks: update path and UI
         Verify that changes persist.

Slice 4: Delete tasks: deletion path and confirmation
         Verify the complete workflow.
```

Each slice delivers working end-to-end behavior rather than an unused layer.

### Contract-first slicing

When backend and frontend can proceed independently:

```text
Slice 0: Define the API contract with types, interfaces, or OpenAPI.
Slice 1a: Implement the backend and contract tests.
Slice 1b: Implement the frontend against mock data matching that contract.
Slice 2: Integrate and test end to end.
```

Keep the contract explicit and detect mismatches at the integration slice.

### Risk-first slicing

Address the riskiest uncertainty early:

```text
Slice 1: Prove the WebSocket connection works.
Slice 2: Build real-time updates on that connection.
Slice 3: Add offline behavior and reconnection.
```

If the first slice fails, stop and reassess before investing in later slices.

## Implementation rules

### Rule 0: Simplicity first

Ask what simplest approach could work. After implementation, check whether fewer lines, fewer abstractions, or existing project utilities would suffice. Do not build for hypothetical future requirements.

```text
Avoid: A generic event bus with middleware for one notification.
Prefer: A direct function call.

Avoid: An abstract factory for two similar components.
Prefer: Two straightforward components with shared utilities only where needed.
```

Three similar lines can be better than a premature abstraction. Start with the naive, obviously correct version. Optimize only after correctness is established and there is evidence that optimization is needed.

### Rule 0.5: Scope discipline

Touch only what the task requires. Do not clean adjacent code, reorder imports in unrelated files, remove comments you do not understand, add unrequested features, or modernize files that only needed reading.

Record unrelated findings without changing them:

```text
NOTICED BUT NOT CHANGED:
- src/utils/format.ts has an unused import unrelated to this task.
- The authentication middleware could use clearer errors in separate work.
```

### Rule 1: One logical change per increment

Do not mix a new component, an unrelated refactor, and build configuration in one slice. Separate concerns so failures and reversals are easy to isolate.

### Rule 2: Keep it working

After each increment, the project should build and existing relevant tests should pass. Do not deliberately leave a broken state while starting the next slice. If a pre-existing failure blocks verification, establish that it predates the change and report the limitation.

### Rule 3: Hide incomplete features safely

If incomplete work must coexist with released code, use the project's established feature-flag mechanism and default it off:

```typescript
const ENABLE_TASK_SHARING = process.env.FEATURE_TASK_SHARING === 'true';

if (ENABLE_TASK_SHARING) {
  // New sharing UI
}
```

Do not add flags solely to avoid finishing a small, complete slice. Remove temporary flags only as separately scoped work with verification.

### Rule 4: Safe defaults

New behavior should be conservative and opt in when unintended activation could harm users or data:

```typescript
export function createTask(data: TaskInput, options?: { notify?: boolean }) {
  const shouldNotify = options?.notify ?? false;
  // Notification remains disabled unless requested.
}
```

### Rule 5: Rollback-friendly changes

- Prefer focused, additive changes when they satisfy the requirement.
- Keep modifications to existing code minimal.
- Provide a tested rollback or restoration path for risky data migrations.
- Separate deletion from replacement when combining them would make review or reversal difficult.
- Do not use commits as a substitute for clear patch boundaries, especially when no commit was requested.

## Discover the verification stack first

Read project instructions, manifests, lockfiles, scripts, and CI configuration to find the repository's own commands. Use its existing language, package manager, test runner, type checker, linter, and build conventions.

Do not install dependencies or introduce a new test framework without approval. If the existing stack is unavailable, report which checks could not run. Never weaken or delete a failing test merely to make a slice pass.

Run each relevant command after changes that could affect it. Repeating a successful command on unchanged code adds no information unless nondeterminism is specifically being investigated.

## Directing implementation work

Be explicit about scope and exclusions:

```text
Implement Task 3 in increments.
Start with the schema change and API endpoint only; leave the UI for the next slice.
After each slice, run the repository's existing tests and build command.
Do not commit or push.
```

For each slice, record changed files, verification results, and any unverified behavior. Keep this proportional to the task; a short status update is enough for a small change.

## Increment checklist

After each increment:

- [ ] The change does one logical thing completely
- [ ] Relevant new and existing tests pass
- [ ] The build succeeds where applicable
- [ ] Type checking and linting pass where the stack provides them
- [ ] Runtime behavior was checked, not inferred solely from compilation
- [ ] The diff contains no unrelated edits
- [ ] Safe defaults and rollback implications were reviewed
- [ ] No commit or push occurred without an explicit user request

## Common rationalizations

| Rationalization | Reality |
|---|---|
| "I will test everything at the end" | Bugs compound and become harder to attribute. Test each slice. |
| "One large pass is faster" | It only hides risk until a failure spans hundreds of lines. |
| "Committing is part of implementation" | It is a separate Git mutation and requires explicit user authorization. |
| "The feature flag can come later" | Incomplete behavior should not become user-visible accidentally. |
| "This unrelated refactor is small" | Mixed concerns make both changes harder to review and reverse. |
| "The test is wrong because my change is right" | Investigate the contract and evidence before changing a test. |
| "I will rerun the same build for reassurance" | Repeat after edits or when measuring nondeterminism, not without new information. |

## Red flags

- Large amounts of code written before any relevant test
- Multiple unrelated changes in one increment
- Scope expansion justified as "while I am here"
- Broken build or failing tests carried into later slices
- Abstractions introduced before repeated need is visible
- New dependencies installed without approval
- Tests weakened to hide a regression
- Automatic commits or pushes presented as routine completion
- Large unverified changes accumulating without diff review

## Final verification

After completing all increments:

- [ ] Every increment was individually tested and reviewed
- [ ] The relevant full test suite passes, or limits are reported
- [ ] The build and runtime behavior are verified as applicable
- [ ] The feature meets its acceptance criteria end to end
- [ ] Documentation and integration impacts are addressed
- [ ] The final diff is scoped and rollback implications are known
- [ ] The working tree and branch were not committed, pushed, or otherwise mutated automatically

Before declaring the task done, apply the bundled project-wide checklist in `references/shared/definition-of-done.md`. Resolve it relative to this `SKILL.md` or `${KIMI_SKILL_DIR}` when the runtime provides that variable. The checklist is self-contained and requires no other skill.
