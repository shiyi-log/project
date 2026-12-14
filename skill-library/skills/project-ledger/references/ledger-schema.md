# Project ledger schema

Use this schema for a new repository ledger. It is intentionally small; omit fields that have no evidence and mark unknown values as `待确认`.

```markdown
# Project ledger: <project name>

## Project identity and purpose

- **Repository:** <local path and remote, if observed>
- **Purpose:** <one or two sentences>
- **Owner:** <person/team or 待确认>
- **Status:** `planned` | `active` | `blocked` | `paused` | `complete`

## Current baseline

_As of YYYY-MM-DD HH:MM TZ._

- **Branch / commit:** `<branch>` / `<sha>`
- **Worktree:** `clean` | `has changes`
- **Remote publication:** <observed state or 待确认>
- **Entry points / stack:** <only what repository files establish; if requested, record Django + Django REST Framework as a target stack separately from observed implementation>

## Goals and milestones

| Goal or milestone | Status | Owner | Target | Evidence / notes |
|---|---|---|---|---|
| <item> | `planned` / `active` / `blocked` / `complete` | <name or 待确认> | <date or 待确认> | <link, command, or note> |

## API documentation register

| Method | Endpoint | Purpose | Auth / permissions | Request / response / serializer | Errors | Source / evidence | Status |
|---|---|---|---|---|---|---|---|
| `GET` | `/path` | <purpose> | <scheme or 待确认> | <schema or link> | <codes or 待确认> | <route, OpenAPI, or test> | `documented` / `partial` / `unknown` |

## Version and release record

| Version | Date | Commit / tag | Change summary | Source of truth | Migrations | API compatibility | CI / validation | Release state |
|---|---|---|---|---|---|---|---|---|
| `<version>` | YYYY-MM-DD | `<sha or tag>` | <summary> | <manifest or release note> | <commands / links> | `planned` / `published` / `accepted` / `unknown` |

## Decisions and assumptions

| Date | Decision or assumption | Rationale | Impact |
|---|---|---|---|
| YYYY-MM-DD | <decision> | <why> | <what changes> |

## Risks, blockers, and dependencies

| Item | Severity | State | Owner | Mitigation / next check |
|---|---|---|---|---|
| <risk> | `low` / `medium` / `high` | `open` / `mitigated` / `closed` | <name or 待确认> | <action> |

## Validation and evidence

| Date | Claim | Evidence | Result | Caveat |
|---|---|---|---|---|
| YYYY-MM-DD | <what was checked> | `<command or file>` | <observed result> | <limit or unresolved point> |

## Next actions / backlog

- [ ] <action> — owner: <name or 待确认>; due: <date or 待确认>

## Change log

| Date | Change | Evidence / reason |
|---|---|---|
| YYYY-MM-DD | <ledger update> | <source or decision> |
```

## Status rules

- `planned`: agreed work with no implementation evidence yet.
- `active`: work is underway or partially implemented.
- `blocked`: progress depends on a named unresolved condition.
- `paused`: intentionally stopped by an explicit decision.
- `complete`: the stated acceptance evidence exists; a code commit alone is not sufficient for external acceptance.

Use concrete evidence for each status. A published release does not prove CI health, and a passing local test does not prove production or independent acceptance. The same separation applies to API documentation and version records: a route existing in code does not prove that its contract is documented, and a version string does not prove that the artifact passed release acceptance. For Django projects, record migration creation and application separately, and record whether each API change is backward-compatible, intentionally breaking, or still unknown.
