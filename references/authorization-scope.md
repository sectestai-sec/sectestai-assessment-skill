# Authorization and Scope Record

Every assessment starts here. If a field is unknown, the run does not start.

## Declaration fields

| Field | What it records | Notes |
|---|---|---|
| Target assets | Hosts, base URLs, or paths in scope | Exact strings; no wildcards that reach beyond the authorized estate |
| Basis | Assets owned or operated by the operator, or entrusted by a client or employer | No other basis is accepted |
| Client / employer (if entrusted) | Who entrusted the assets, and the reference for that instruction | Keep the reference, not just the name |
| Named operator | The single person who runs this assessment | Runs may not be resold, sublicensed, or operated by another party |
| Expiry | When the authorization stops being valid | Withdrawal is possible at any point before expiry |
| Portal approval | Declaration version, approval time, request IP, user-agent, location check result | Cite this in every downstream artefact |
| Exclusions | Flows or systems deliberately out of scope | Third-party payment, identity, or email providers usually belong here |

## Confirmation is a human action

The agent may propose a target. The target becomes testable only after a human confirms it inside the operator's account, and that confirmation is recorded with the declaration version in force, the time, and the request's IP and user-agent.

Do not substitute a chat message, an email, or an internal ticket for the portal record. If the portal record is missing, stop and ask the operator to complete the confirmation step.

## Withdrawal

A declaration or an active authorization can be refused or withdrawn at any point. When that happens:

1. Stop work on that target immediately.
2. Record the withdrawal time and the reference in `authorization.md`.
3. Mark every finding gathered after the withdrawal time as unusable, and say why in the report.
4. Keep the evidence already collected — the audit trail is append-only.

## Audit trail

Authorization, confirmation and assessment events are written to an append-only, hash-chained log. Treat the chain as the source of truth for what happened and when: cite log entries rather than restating timelines from memory. If a chain entry cannot be recomputed, escalate before reporting on that target.

## Refusal cases

Refuse to continue, and say which rule was hit, when:

- the basis is unstated or is something other than ownership/operation or client entrustment;
- the asset list is empty, wildcarded beyond the estate, or includes a domain the operator does not control;
- no named operator is recorded;
- the portal approval is missing, or refers to an older declaration version than the current one;
- the authorization has expired or was withdrawn;
- the target falls into a category the Acceptable Use Policy excludes.
