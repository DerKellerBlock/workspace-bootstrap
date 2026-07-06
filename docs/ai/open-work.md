# Open Work — workspace-bootstrap Skill

> Index der offenen Tasks. Agenten lesen diese Datei beim Onboarding,
> wählen einen Task, und laden NUR den entsprechenden `docs/issues/<task-id>/`-Ordner.
>
> Workflow: 1. open-work.md lesen → 2. Task wählen → 3. docs/issues/<task-id>/ laden
> → 4. spec.md + plan.md + context/ abarbeiten → 5. bei Abschluss:
> retrospective.md + explanation.md schreiben, Status hier auf "done" setzen.

## Offene Tasks

| Task-ID | Spec | Plan | Priorität | Status | Kurzbeschreibung |
|---|---|---|---|---|---|
| skill-migration-feature | docs/issues/skill-migration-feature/spec.md | docs/issues/skill-migration-feature/plan.md | high | open | Alt → Neu Struktur Konvertierung (Migration-Modus im Skill) |

## Abgeschlossene Tasks

| Task-ID | Abschluss | Retrospektive | Zusammenfassung |
|---|---|---|---|
| skill-sdd-restructure | 2026-07-06 | docs/issues/skill-sdd-restructure/retrospective.md | Issue-zentrierte SDD-Struktur eingeführt (docs/issues/<task-id>/ + open-work.md + Context-Loading-Rules) |
| skill-sdd-restructure-test-bootstrap | 2026-07-06 | (siehe retrospective-Erweiterung) | Test-Bootstrap + Subagent-Validierung durchgeführt, 2 übersehene superpowers-Referenzen gefunden und gefixt |

## Cleanup-Tasks

- [x] Test-Bootstrap mit neuer Struktur durchgeführt (Follow-up 1)
- [x] Subagent-Prompts syntaktisch validiert (Follow-up 2)
- [x] open-work.md als done markiert (Follow-up 3)
