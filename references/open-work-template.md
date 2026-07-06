# Open-Work-Template (docs/ai/open-work.md)

> Template für den zentralen Task-Index. Wird vom `workspace-bootstrap`-Skill
> in jedes Sibling-Repo und das Meta-Repo als `docs/ai/open-work.md` gelegt.

## Zweck

`open-work.md` ist ein **reiner Index** der offenen und abgeschlossenen Tasks
im Repo. Agenten lesen diese Datei beim Onboarding (nach `docs/ai/README.md`),
wählen einen Task, und laden NUR den entsprechenden `docs/issues/<task-id>/`-Ordner.

**Wichtig:** Diese Datei enthält NIEMALS Spec-Inhalte. Sie enthält nur Pfade
und 1-Zeilen-Beschreibungen. Specs liegen in `docs/issues/<task-id>/spec.md`.

## Template

```markdown
# Open Work — <REPO_NAME>

> Index der offenen Tasks. Agenten lesen diese Datei beim Onboarding,
> wählen einen Task, und laden NUR den entsprechenden `docs/issues/<task-id>/`-Ordner.
>
> Workflow: 1. open-work.md lesen → 2. Task wählen → 3. docs/issues/<task-id>/ laden
> → 4. spec.md + plan.md + context/ abarbeiten → 5. bei Abschluss:
> retrospective.md + explanation.md schreiben, Status hier auf "done" setzen.

## Offene Tasks

| Task-ID | Spec | Plan | Priorität | Status | Kurzbeschreibung |
|---|---|---|---|---|---|
| <task-id> | docs/issues/<task-id>/spec.md | docs/issues/<task-id>/plan.md | high | open | <1-Zeilen-Beschreibung> |
| <task-id> | docs/issues/<task-id>/spec.md | docs/issues/<task-id>/plan.md | medium | in-progress | <1-Zeilen-Beschreibung> |

## Abgeschlossene Tasks

| Task-ID | Abschluss | Retrospektive | Zusammenfassung |
|---|---|---|---|
| <task-id> | YYYY-MM-DD | docs/issues/<task-id>/retrospective.md | <1-Zeilen-Zusammenfassung> |

## Cleanup-Tasks

- [ ] <triviale Aufgabe ohne eigenen Spec/Plan-Ordner>
- [ ] <triviale Aufgabe>
```

## Regeln

- **Reiner Index** — keine Spec-Inhalte, nur Pfade + 1-Zeilen-Beschreibung
- **Offene Tasks** haben Status `open` oder `in-progress`
- **Abgeschlossene Tasks** haben Status `done` mit Abschluss-Datum — werden
  nach 10 Einträgen in eine Sektion „Archiv" unten verschoben, die
  gelegentlich ausgemistet wird
- **Cleanup-Tasks** sind checkbox-Listen für triviale Aufgaben ohne eigenen
  Spec/Plan-Ordner (z.B. „Backups löschen", „Rollback-Entscheidung")
- **Pfade relativ** zum Repo-Root
- **Größenbegrenzung:** ~30-80 Zeilen, <5 KB

## Wann aktualisieren?

- **Neuer Task angelegt:** Zeile in „Offene Tasks" ergänzen
- **Task abgeschlossen:** Zeile von „Offene Tasks" nach „Abgeschlossene Tasks"
  verschieben, Status auf `done`, Abschluss-Datum setzen
- **Task archiviert:** bei >10 abgeschlossenen Tasks die ältesten in
  „Archiv"-Sektion verschieben
- **Cleanup-Task erledigt:** Checkbox abhaken `[x]`

Aktualisiert wird durch den `update-docs`-Subagent am Ende der Feedback-Loop.
