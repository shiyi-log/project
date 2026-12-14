---
name: fuwu-release-management
description: Build and maintain the fuwu release-storage service, its Vben Admin frontend, Heyue object-storage contract, and evidence-backed release records.
metadata:
  short-description: Maintain fuwu release publishing and updater integration
---

# Fuwu release management

Use this skill when changing the fuwu repository or its Heyue integration for release publication, immutable artifacts, latest pointers, updater compatibility, release UI, CI/CD, API documentation, or version records.

## Required invariants

- Keep the service independent of X-ray and usable by Heyue and future projects.
- Use Python 3.14 with uv, Django-compatible HTTP routes, and the existing lightweight service boundary. Keep repository and object-store adapters replaceable; SQLite/file storage is a local implementation only.
- Use the downloaded Vben Admin 5.7.0 monorepo under `frontend/`, with `apps/web-antd`, Vue 3, Ant Design Vue, Node 22.18.0, and pnpm 10.33.0. Extend the template instead of replacing it with a standalone page.
- Use three numeric version components with one decimal digit each. `0.0.9` increments to `0.1.0`; never create `0.0.10`. Store `version=0.0.1` and derive the Git tag `v0.0.1`.
- Publish only from a protected staging/job reference. Validate manifest, revision, checksums, asset size and digest before uploading immutable objects. Verify each object with HEAD before updating `latest.json`.
- Keep `latest.json` as a channel pointer to an existing immutable manifest. Rollback changes only that pointer and requires explicit confirmation plus the rollback permission.
- Never place AWS keys, bearer tokens, private staging paths, or credentials in Git, database records, audit details, frontend bundles, or logs. Updater reads are anonymous HTTPS GETs.
- Keep permissions independent: `release.storage.read`, `release.storage.publish`, and `release.storage.rollback`.

## Workflow

1. Inspect `README.md`, `PROJECT_LEDGER.md`, `docs/API.md`, `docs/VERSION_HISTORY.md`, `pyproject.toml`, active entrypoints, and the current Git status before editing.
2. Make implementation and documentation changes together. Record implementation, local tests, CI, real AWS validation, and independent Heyue acceptance as separate evidence categories.
3. For API changes, update the endpoint register and document authentication, request/response fields, permissions, stable errors, idempotency, and source files.
4. For release changes, update the version record with the numeric version, derived tag, migration impact, API compatibility, validation commands, and unresolved external conditions.
5. Run focused tests first, then `uv run --frozen python manage.py check`, migration checks, and the relevant Vben typecheck/build when Node 22.18.0 and pnpm 10.33.0 are available.
6. Inspect `git diff --check`, keep IDE state and generated artifacts out of commits, use Chinese commit messages, and report exact files, commands, outcomes, and remaining external acceptance work.

## References

- The repository's API and release contracts are maintained in `docs/API.md`, `docs/HEYUE_INTEGRATION.md`, and `docs/VERSION_HISTORY.md`.
- The durable project baseline is `PROJECT_LEDGER.md`; update it whenever implementation or validation state changes.
