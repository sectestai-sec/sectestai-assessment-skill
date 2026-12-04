# Access-Control and Business-Flow Test Plan

Build one plan per target. Every class below states the roles it needs — a plan that only ever holds one identity cannot produce access-control findings.

## Classes

### Access control

| Class | What is tested | Roles required |
|---|---|---|
| Horizontal privilege error | Whether identity A can reach objects belonging to identity B at the same privilege level | Two same-level identities with distinct object ownership |
| Vertical privilege error | Whether a lower-privilege identity can perform higher-privilege actions | One low-privilege and one high-privilege identity |
| Insecure direct object reference | Whether an identifier in a request maps to an object the caller should not see | Two identities, one object each |
| Authentication and session weakness | Session handling across login, refresh, logout and role switch | Two identities, plus an unauthenticated session |

Test method for object-level checks: hold both identities' sessions open, move the object between them deliberately, and compare what each session is allowed to see. Record both responses — the finding depends on the difference.

### Data exposure

| Class | What is tested |
|---|---|
| Predictable and enumerable identifiers | Whether IDs can be walked to reach records outside the requested set |
| Unmasked fields | Whether responses return values the interface masks |
| Over-broad query and search responses | Whether filters or search endpoints return records beyond the caller's entitlement |

Only the minimum data needed as proof is recorded. Do not bulk-collect records to show that enumeration is possible — two adjacent records are enough.

### Business-flow integrity

| Class | What is tested | Notes |
|---|---|---|
| Parameter tampering across multi-step flows | Whether values set in an earlier step are trusted in a later one | Walk the flow as a user first, then replay with mutated values |
| Skipped or reordered approval steps | Whether a step can be bypassed by calling the later step directly | Record the exact order that succeeded |
| Replayed or raced state-changing requests | Whether a state change can be replayed or run concurrently | State-changing tests run only within the approved scope; capture before/after state as evidence |

## Plan fields

For each asset, list: class, role pair, flow or endpoint, precondition, and the expected control. Anything the operator has not approved in the declaration is excluded, and the exclusion is written into the report's scope statement.

## Order of work

1. Unauthenticated surface.
2. Single-identity flows — establish the happy path and its state transitions.
3. Two-identity object-level checks.
4. Vertical checks.
5. Multi-step and state-changing flows last, since they mutate target state.

## Exclusions to state explicitly

Third-party payment providers, identity providers, email delivery, and any host the operator does not control. If a flow crosses into one of these, test only up to the boundary and record the boundary as a limitation.
