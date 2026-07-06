> Quelle: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/
> Abruf: 2026-07-06

# GitHub Spec Kit — offizielles SDD-Toolkit

## Kern-Prinzip

„Wir bewegen uns von 'Code is the source of truth' zu 'Intent is the source
of truth'."

## 4 Phasen

1. **Specify** — High-Level-Beschreibung (User Journeys, Was, Warum) → Agent
   generiert detaillierte Spec
2. **Plan** — Technische Planung (Stack, Architecture, Constraints) → Agent
   generiert Plan
3. **Tasks** — Spec + Plan → Agent zerlegt in kleine, reviewbare Tasks
4. **Implement** — Agent arbeitet Tasks ab, Mensch reviewed fokussierte
   Changes

## Relevanz für uns

- Bestätigt unsere 4-Phasen-Konvention: Spec → Plan → Tasks → Implement
- Unsere Feedback-Loop (plan → review → implement → validate → review →
  docs → retrospect → explain) ist eine Erweiterung davon
- Spec Kit ist toolbasiert (CLI `specify init`, `/specify`, `/plan`, `/tasks`
  Commands) — wir machen es markdown-nativ ohne Tool

## Was wir NICHT übernehmen

- Spec Kit als Tool-Dependency (unser System ist markdown-nativ, kein
  externes Tool nötig)
- VS Code Integration (nicht relevant für unseren Workflow)

## Fazit

GitHub Spec Kit validiert unseren Ansatz strukturell. Unsere
`docs/issues/<task-id>/spec.md` + `plan.md` entspricht ihrer Specify + Plan
Phase, unsere Tasks in `plan.md` entspricht ihrer Tasks-Phase.
