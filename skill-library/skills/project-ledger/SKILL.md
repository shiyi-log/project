---
name: project-ledger
description: Maintain a repository project ledger that records goals, milestones, decisions, risks, next actions, API documentation, version history, and timestamped validation evidence; use it when a user asks to create or update a project台账, project status record, API documentation register, or release/version tracker.
metadata:
  short-description: Maintain an evidence-backed project ledger
---

# Project ledger management

Use this skill for a repository's durable project record. The ledger is a concise, auditable Markdown file; it is not a replacement for source code, issue tracking, or deployment configuration.

## Workflow

1. Inspect the repository before writing. Read the README and relevant manifests or active entrypoints, then check the current branch, commit, remotes, and worktree status. Do not infer the technology stack from directory names alone.
2. Unless the user gives another path, create or update `PROJECT_LEDGER.md` at the repository root. Read an existing ledger completely before editing it.
3. Keep the record separated into facts, decisions, plans, and open questions. Use `待确认` for information that was not observed; do not invent owners, dates, targets, or completion states.
4. For current-state claims, include an `as of` timestamp and the command, file, or external artifact that supports the claim. Keep local implementation, remote publication, CI health, release eligibility, and independent acceptance as separate evidence categories.
5. Preserve history. Append dated entries to the change log and retain unresolved caveats unless the user explicitly asks to remove them. When a fact changes, update the current baseline and record the previous state in the change log.
6. For a new ledger, use the structure in [references/ledger-schema.md](references/ledger-schema.md). Keep the initial version short and fill only fields supported by repository evidence.
7. When the project specifies Django, use Django + Django REST Framework as the target stack for planning and API documentation. Treat it as a target only until repository evidence such as `manage.py`, Django settings, URL configuration, views, serializers, or installed dependencies confirms implementation. Do not invent Django modules, routes, or versions.
8. Track API documentation separately from implementation claims: record endpoint/method, authentication, serializer-backed request/response contract, permissions, error behavior, and the source file or generated OpenAPI spec that supports each entry. Mark undocumented behavior as `待确认`.
9. Track versions separately from release evidence: record current version, change summary, source of truth, commit/tag, database migration state, API compatibility impact, and validation status. A version string or published artifact alone does not prove CI health or independent acceptance.
10. Do not mutate remote repositories, publish releases, send messages, or change runtime configuration as part of ledger maintenance unless the user explicitly requests that separate action.
11. After writing, verify that the file is readable Markdown, that dates use an unambiguous `YYYY-MM-DD` form, and that every claimed completed item has a corresponding evidence note. Report the file path, what was recorded, and any unresolved items.

## Minimum ledger sections

Keep these sections unless the user asks for a different format:

- Project identity and purpose
- Current baseline (`as of`, branch, commit, worktree, remote)
- Goals and milestones
- API documentation register
- Version and release record
- Decisions and assumptions
- Risks, blockers, and dependencies
- Validation and evidence
- Next actions / backlog
- Change log

When the project grows, add focused sections rather than duplicating the same fact in several places. Link to files or external artifacts when a stable link is available.
