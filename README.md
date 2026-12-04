# SecTestAi Assessment Skill

A Claude Code skill that encodes the assessment workflow SecTestAi runs, as a set of instructions and templates an AI coding assistant can follow: how to record an authorization declaration, how to scope an access-control and business-flow test plan, how to capture evidence per finding, and how to write a report that separates confirmed issues from ones that could not be confirmed.

It is a companion for teams running authorized Web and API assessments on the SecTestAi platform. It does not contain assessment engine code and it does not send requests to any target on its own.

## What it does

The skill turns an assessment request into four artefacts, in order:

1. **Authorization record** — target assets, the basis for testing them (owned or operated, or entrusted by a client or employer), named operator, expiry, and the approval record.
2. **Scoped test plan** — the access-control, data-exposure and business-flow classes that will be tested against each declared asset, with the roles and identities needed to test them.
3. **Evidence ledger** — one entry per candidate, holding the request/response pair, the reproduction steps, and the role pair used.
4. **Report** — findings that reproduced, each with a complete evidence chain, plus a separate section for observations that could not be confirmed.

## Prerequisites

- Claude Code, or another agent that reads `SKILL.md` files from a skills directory.
- An agreed assessment scope: target host list or paths, the authorization basis, and the identities/roles the assessment may use.
- A SecTestAi account for the operator named in the authorization record (the platform holds the approval, the audit log and the report generation).
- No credentials are stored in this repository. Anything the skill needs is supplied at run time by the operator.

## How to run

1. Install by copying this directory into your skills folder:

   ```bash
   mkdir -p ~/.claude/skills
   cp -r sectestai-assessment-skill ~/.claude/skills/
   ```

2. In Claude Code, invoke the skill:

   ```
   /webapp-assessment
   ```

3. Answer the scope questions. The skill refuses to move past step 1 while the authorization basis is unstated, the asset list is empty, or no named operator is recorded.
4. Review the generated plan before any assessment is started on the platform.

## Outputs

Written to `./assessment-output/<target-slug>/`:

| File | Contents |
|---|---|
| `authorization.md` | Target list, basis, operator, expiry, approval reference |
| `test-plan.md` | Test classes per asset, roles and identities required, order of work |
| `evidence/` | One file per candidate: request, response, reproduction steps, role pair |
| `report.md` | Confirmed findings with evidence chains, plus a "could not confirm" section |

`report.md` follows the structure in `references/evidence-report.md`: every confirmed finding cites the evidence file that supports it, and anything unconfirmed stays in its own section instead of being promoted to a finding.

## Known limitations

- Assessment and risk evaluation only. This is not a source-code audit, and the skill does not read source repositories.
- The skill produces plans, records and report structure. Actual discovery, confirmation and browser interaction happen in the SecTestAi platform, within the scope approved there.
- Authorized testing only. Out-of-scope assets are refused rather than warned about; there is no mode that tests a target without a recorded basis.
- Findings depend on the scope, roles and identities supplied. A test plan that never exercises a second identity will not produce access-control findings.

## License

MIT. See `LICENSE`.
