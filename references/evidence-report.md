# Evidence and Report Schema

Discovery and confirmation are separate passes. A candidate becomes a finding only when a second pass reproduces it and the evidence chain is complete.

## Evidence entry (`evidence/<finding-id>.md`)

```markdown
# <finding-id> — <one-line title>

- Class: horizontal-privilege | vertical-privilege | idor | auth-session | data-exposure | flow-tampering | skipped-step | replay-race
- Target: <asset> <path>
- Roles: <identity A role> / <identity B role>
- Precondition: <state or data needed before the request>
- Reproduced: yes | no
- Confirmation pass: <time, operator>

## Requests and responses

### As <identity A>
<method> <path>
<headers that matter, secrets redacted>
<body, truncated to the minimum that proves the point>

→ <status>, <the part of the response that decides the finding>

### As <identity B>
<same shape>

→ <status>, <the corresponding part>

## Why this is a finding

<two to four sentences: which control should have stopped this, and what the difference between the two responses shows.>

## Reproduction steps

1. <step>
2. <step>

## Data minimisation

<what was collected, and why nothing more was needed.>
```

Rules:

- Both the allowed and the denied response are recorded. One side alone is not evidence.
- Secrets, session tokens and personal data are redacted in the stored copy; the redaction is noted.
- If `Reproduced: no`, this file does not become a finding — it moves to the unconfirmed list with the reason.

## Report (`report.md`)

```markdown
# <Target> assessment report

## Scope
- Assets tested: <...>
- Exclusions: <...>
- Authorization reference: <declaration version, approval time, log entry>

## Confirmed findings

### F-01 <title>
- Class / Affected path / Roles
- Conclusion: <what fails>
- Evidence: evidence/F-01.md <evidence chain reference>
- Impact: <what a holder of role A can reach that role B's data requires>

## Could not confirm
| Observation | Reason it could not be confirmed |
|---|---|

## Method
Discovery pass → independent confirmation pass. Only reproduced issues are reported.
```

## Report rules

1. Every confirmed finding cites exactly one evidence file, and that file says `Reproduced: yes`.
2. No severity is assigned to an unconfirmed observation, and none appears in the confirmed section.
3. The scope statement names what was excluded; a report that omits exclusions overstates coverage.
4. Conclusions are one line each. Detail lives in the evidence file, not in the summary.
5. If a target was withdrawn mid-run, say so in the scope statement and mark findings gathered after that point as unusable.
