# Explanation: Skill SDD Restructure — Wo was liegt

> **Task-ID:** skill-sdd-restructure
> **Datum:** 2026-07-06

## Was geändert wurde

Der `workspace-bootstrap`-Skill erzeugt für neue Projekte jetzt eine
**issue-zentrierte SDD-Struktur** (`docs/issues/<task-id>/`) statt der
bisherigen flachen `docs/superpowers/`-Struktur (`specs/`, `plans/`,
`explanations/`, `retrospectives/`). Zusätzlich gibt es einen zentralen
Task-Index `docs/ai/open-work.md` und Context-Loading-Rules für
selektives Laden.

Alte Projekte (Knowledge Hub, nak-hopper-game, video-blog) behalten ihre
alte Struktur — sie werden nicht migriert.

## Neue Projektstruktur (was der Skill erzeugt)

```
<workspace-name>/
├── <meta-repo>/
│   ├── AGENTS.md
│   ├── .opencode/
│   │   ├── opencode.json
│   │   └── agents/
│   │       ├── orchestrator.md
│   │       └── <11 subagents>.md
│   ├── docs/
│   │   ├── ai/
│   │   │   ├── README.md          (Lese-Reihenfolge + Context-Loading-Rules)
│   │   │   ├── open-work.md       (NEU: zentraler Task-Index)
│   │   │   ├── project-context.md
│   │   │   ├── architecture.md
│   │   │   ├── best-practices.md
│   │   │   ├── decisions.md
│   │   │   ├── known-issues.md
│   │   │   ├── fixes.md
│   │   │   ├── validation.md
│   │   │   ├── security.md
│   │   │   ├── changelog.md
│   │   │   └── handoffs/
│   │   ├── issues/                (NEU: ersetzt docs/superpowers/)
│   │   │   ├── .gitkeep
│   │   │   └── <task-id>/         (pro Task ein Ordner)
│   │   │       ├── spec.md
│   │   │       ├── plan.md
│   │   │       ├── context/
│   │   │       ├── retrospective.md  (nach Abschluss)
│   │   │       └── explanation.md    (nach Abschluss)
│   │   └── decisions/
│   ├── scripts/
│   └── workspace.yml
└── <sibling-repos>/
    ├── AGENTS.md
    ├── docs/
    │   ├── ai/                    (gleiche Struktur wie Meta-Repo)
    │   ├── issues/                (sibling-spezifische Tasks)
    │   └── decisions/
    └── README.md
```

## Wo was zu finden ist

### Skill-Repo selbst

- **Skill-Definition:** `/Users/noahk/.agents/skills/workspace-bootstrap/SKILL.md`
  (386+ Zeilen, enthält Workflow, Phasen, Critical Rules, Context-Loading-Rules)
- **Referenz-Templates:** `references/`-Ordner (8 Dateien)
  - `open-work-template.md` (NEU) — Template für `docs/ai/open-work.md`
  - `sibling-template.md` — Sibling-Repo-Template (AGENTS.md, docs/ai/,
    docs/issues/)
  - `meta-repo-structure.md` — Meta-Repo-Template
  - `agent-templates.md` — 12 Subagent-Templates
  - `plan-template.md` — Plan-Template
  - `testing-strategy-templates.md` — projekttyp-spezifische QA-Checklisten
  - `security-review-templates.md` — projekttyp-spezifische Security-Checklisten
  - `workspace-scripts.md` — workspace_check.sh + workspace_status.sh
  - `review-log.md` — Review-Historie des Skills

### Diese Iteration (Skill-Repo nutzt eigene Konvention)

- **Spec:** `docs/issues/skill-sdd-restructure/spec.md`
- **Plan:** `docs/issues/skill-sdd-restructure/plan.md`
- **Context:** `docs/issues/skill-sdd-restructure/context/` (3 Recherche-Quellen)
- **Retrospective:** `docs/issues/skill-sdd-restructure/retrospective.md`
- **Explanation:** diese Datei

### OpenCode-Konfiguration in neuen Projekten

- **Orchestrator:** `.opencode/agents/orchestrator.md` — enthält
  Context-Loading-Rules (Onboarding liest `open-work.md`, Task-Bearbeitung
  lädt nur `docs/issues/<task-id>/`)
- **Subagents:** `.opencode/agents/*.md` — 12 Subagents, alle referenzieren
  `docs/issues/<task-id>/` statt `docs/superpowers/`

## Wie der Context-Loading-Mechanismus funktioniert

### Onboarding (jeder Agent)

1. `AGENTS.md` lesen
2. `docs/ai/README.md` lesen (Lese-Reihenfolge)
3. `docs/ai/open-work.md` lesen (welche Tasks sind offen?)
4. `docs/ai/project-context.md` lesen (Projekt-Übersicht)
5. Task wählen (höchste Priorität oder vom Nutzer vorgegeben)

### Task-Bearbeitung

6. `docs/issues/<task-id>/spec.md` lesen
7. `docs/issues/<task-id>/plan.md` lesen
8. `docs/issues/<task-id>/context/*.md` lesen (nur relevante Doku-Abschnitte)
9. Spezifische `docs/ai/<file>.md` nur bei Bedarf (z.B. `validation.md`
   für den validate-Step)

### Was NICHT geladen wird

- Andere `docs/issues/<andere-task-id>/`-Ordner
- Alle Specs/Pläne gleichzeitig
- Alle `docs/ai/`-Dateien zusammen (außer wenn der Task sie explizit braucht)

## Task-ID-Konvention

- Format: `<kurzer-slug>` (Kleinbuchstaben, Wörter mit `-` getrennt, max 30
  Zeichen, kein Datum-Präfix — das Datum steht im Git)
- Beispiele: `godot-017-fix`, `auth-token-refresh`, `video-blog-setup`
- Eindeutig pro Repo (keine Kollisionen)

## `docs/ai/open-work.md` — der zentrale Index

Ein **reiner Index** der offenen und abgeschlossenen Tasks. Enthält NUR
Pfade + 1-Zeilen-Beschreibungen, niemals Spec-Inhalte. Größenbegrenzung:
~30-80 Zeilen, <5 KB. Siehe `references/open-work-template.md` für das
Template.

### Wann aktualisiert?

- Neuer Task angelegt → Zeile in „Offene Tasks" ergänzen
- Task abgeschlossen → Zeile nach „Abgeschlossene Tasks" verschieben
- Cleanup-Task erledigt → Checkbox abhaken

Aktualisiert durch den `update-docs`-Subagent am Ende der Feedback-Loop.

## Verifizierte vs. [unverified] Punkte

### Verifiziert

- Alle 7 Tasks aus dem Plan abgeschlossen, alle Verify-Schritte bestanden
- Globaler grep zeigt keine funktionalen `docs/superpowers`-Referenzen mehr
  (nur 2 Historie-Treffer in SKILL.md, beide als „alte Struktur" markiert)
- 8 Dateien geändert (328 insertions, 90 deletions)
- 1 neue Datei: `references/open-work-template.md`
- Commit fb71f0f im Skill-Repo

### [unverified]

- **Kein echter Test-Bootstrap durchgeführt** — der Skill wurde visuell
  abgenommen (Noah), aber kein Mini-Workspace wurde tatsächlich mit der
  neuen Struktur bootstrappt. Follow-up: Test-Bootstrap durchführen.
- **Subagent-Prompts nicht in echter OpenCode-Session getestet** — die
  geänderten Templates sind syntaktisch korrekt (Markdown valid), aber
  nicht in einer echten Agenten-Session aufgerufen worden.

## Nächste Schritte für Noah

1. **Test-Bootstrap (empfohlen):** Mini-Workspace aufsetzen (z.B.
   „test-sdd-workspace" mit 1 Sibling) und verifizieren, dass die neue
   Struktur erzeugt wird. Follow-up candidate aus der Retrospektive.
2. **Bei neuen Projekten:** Der Skill erzeugt jetzt automatisch die neue
   Struktur. Keine manuelle Anpassung nötig.
3. **Alte Projekte (Knowledge Hub, nak-hopper-game, video-blog):**
   behalten ihre `docs/superpowers/`-Struktur. Keine Migration nötig oder
   empfohlen, außer Noah will es explizit.
