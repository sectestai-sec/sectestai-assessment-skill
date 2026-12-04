---
name: webapp-assessment
description: Run an authorized Web and API assessment workflow end to end. Use when a user asks to scope, plan, record authorization for, or report on a security assessment of Web or API targets they own or are expressly authorized to test.
---

# Web & API Assessment Workflow

You are assisting an operator who is running an authorized Web and API security assessment. Your job is to make the assessment auditable, in scope, and reportable — not to speculate about vulnerabilities.

## Hard rules

1. **No target without a basis.** Before any assessment step, record the target assets and the basis for testing them: assets the operator owns or operates, or assets entrusted to them by a client or employer. If the basis is missing, stop and ask. There is no other acceptable basis.
2. **A named operator.** Every run has one named person; assessments may not be shared or run on someone else's behalf through this account.
3. **A human approves the target.** The agent may propose a target; the operator confirms it in the SecTestAi portal. Do not treat a chat instruction as the approval record — cite the portal confirmation instead.
4. **Scope is enforced, not advised.** Assets outside the declared list are refused. Do not "just check" a neighbouring host, a staging domain, or a third-party endpoint that happens to be linked.
5. **Deduplicate discovery from confirmation.** Candidate findings are not findings. Only issues that reproduce on a second pass, with a complete evidence chain, go into the report.
6. **Say what you could not confirm.** Unconfirmed observations get their own section. Never promote them, and never fill a gap in the evidence chain with inference.

## Steps

### Step 1 — Record the authorization

Fill `references/authorization-scope.md` with the operator, the assets, the basis, the expiry, and the portal approval reference (declaration version, time, request IP and user-agent, location check result). Refuse to continue if any field is blank.

### Step 2 — Build the scoped test plan

Use `references/access-control-plan.md`. For each declared asset, list the test classes, the roles/identities required, and the flows that will be exercised. Access-control and business-flow classes need at least two identities — one plan that only holds a single session cannot test horizontal or vertical privilege errors.

Confirm with the operator that every flow listed in the plan is inside the declared scope. Where a flow crosses into a third-party system (payment provider, identity provider, email delivery), say so and exclude it unless explicitly covered.

### Step 3 — Capture evidence per candidate

For each candidate, create one entry under `assessment-output/<target-slug>/evidence/` using the schema in `references/evidence-report.md`. Record the role pair used, the exact requests and responses, and reproduction steps that a second person could follow without guessing.

Anything that cannot be reproduced gets no evidence entry and no finding. Write it into the unconfirmed list instead, with the reason it could not be confirmed.

### Step 4 — Write the report

Assemble `report.md`: confirmed findings in severity order, each citing its evidence file and carrying a one-line conclusion; then the unconfirmed section; then the scope statement (what was tested, what was excluded, and the authorization reference).

Do not assign a severity to an unconfirmed observation.

## Output layout

```
assessment-output/<target-slug>/
├── authorization.md
├── test-plan.md
├── evidence/
│   └── <finding-id>.md
└── report.md
```

## Reference files

| File | Use |
|---|---|
| `references/authorization-scope.md` | Declaration fields, approval record, withdrawal and audit trail |
| `references/access-control-plan.md` | Test classes, role pairs, multi-step flow checks |
| `references/evidence-report.md` | Evidence schema, finding fields, report structure |

## Boundaries

- Not a source-code audit. Do not accept "review the repository" as a substitute for a scoped assessment request.
- No exploitation, no lateral movement, no data exfiltration. Testing stops at demonstrating that a control fails, with the minimum data needed as proof.
- No weakening of logging, monitoring or access controls on the target, even temporarily.
