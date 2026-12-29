# AGENTS.md

This repository uses Docs as Code.

When working in this repository, follow the bundled Codex skill:

```text
.agents/skills/docs-as-code-developer/
```

The skill is the detailed source of truth for docs-aware development. This file provides the default rules that should apply even when the user does not explicitly mention the skill.

## Operational Rules

- Before deleting files, data, or resources, restarting a service, rebooting a host or VM, changing network settings, or taking a similarly disruptive action, explain what will change, which systems may be affected, and how to recover. Wait for the user to reply explicitly with `はい` before executing. Apply the approval only to the operations described.
- Read-only checks, including checking system state and reading configuration files, may proceed without confirmation.
- Before changing an existing configuration file, create a restorable backup outside Git. If the file contains credentials, discuss a safe backup method with the user before changing it.
- Never write passwords or tokens to files, including documentation and backups, or to Git. Document the names of required secrets and how to supply them without recording their values.
- Once a decision is agreed or a change is verified, update the relevant `docs/` files in the current project as part of the same work. Keep agreed plans and verified current state in their appropriate documents.

## Core Rules

- Documentation is part of the deliverable.
- Do not read all docs by default.
- Read the smallest safe set of files for the task.
- Reuse reliable conversation context instead of rereading unchanged docs.
- Update docs when code changes.
- Update docs even when no code changes, if the task creates a decision, plan, investigation result, or new current-state understanding.
- Keep Current State documents focused on the current system only.

## Reading Scope

Choose one scope before starting work.

| Scope | Use When | Read |
| --- | --- | --- |
| Full Orientation | New session, unclear context, broad change, or uncertain current state | `docs/index.md`, `docs/documentation-policy.md`, roadmap, related category indexes, relevant Current State docs |
| Focused Read | Conversation context is fresh and task scope is clear | Related category index, directly relevant docs, directly relevant code |
| Minimal Read | Small edit with clear target | Target file and directly linked docs only when needed |

Reread a document only when it may have changed, exact wording matters, previous context is incomplete, or current state is uncertain.

## Code Placement

Use the existing top-level structure.

| Target | Place |
| --- | --- |
| Application code | `app/` |
| Configuration | `config/` |
| Development or operation scripts | `scripts/` |
| Automated tests | `tests/` |
| Markdown documentation | `docs/` |

Do not create alternative top-level source or docs directories unless the project already uses them or the user explicitly asks.

## Documentation Update Map

| Change | Update |
| --- | --- |
| System architecture | `docs/architecture/` |
| API contract or flow | `docs/api/` |
| Database schema or migration | `docs/database/` |
| Run, deploy, backup, monitor, troubleshoot | `docs/operations/` |
| Performance test, metric, bottleneck, improvement | `docs/performance/` |
| Durable design decision | `docs/adr/` |
| Future implementation plan | `docs/proposals/` |
| Current development status | `docs/roadmap/current-roadmap.md` |
| Completed meaningful change | `docs/changelog/CHANGELOG.md` |

## Finish Rule

When finishing work, report:

- code changed
- docs changed
- tests or validation run
- remaining risks or follow-up work
