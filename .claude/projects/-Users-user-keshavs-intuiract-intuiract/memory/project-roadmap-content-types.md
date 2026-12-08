---
name: project-roadmap-content-types
description: Planned content type build order for the multi-output documentation pipeline
metadata:
  type: project
---

Planned progression for expanding the documentation intelligence framework beyond release notes:

**Phase 1 — Easier (render new content from evidence):**
- Features page

**Phase 2 — Harder (surgical updates to existing long-form docs):**
- Deployment Guide — infra/ops audience, config/infra change signals
- Upgrade Runbook — procedural, ordering-sensitive, rollback-aware
- SDK Guide — developer audience, API method signatures, code examples, migration notes

**Why:** The Phase 2 docs require a "locate existing section → diff → patch" pattern, not just generation from scratch. This is a separate maintenance capability; it is not the User Guide content type.

**User Guide direction:** The former remediation-based User Guide approach has
been retired. Incubate a flexible, UI-grounded Markdown page; one page may
combine explanation, tasks, reference details,
and troubleshooting. Do not impose DITA topic types, a YAML guide map, or a
formal schema now. See docs/plan/jun-04-2026-1358-future-path-2.md.
