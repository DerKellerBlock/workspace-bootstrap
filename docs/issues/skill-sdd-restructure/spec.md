# Spec: Skill SDD Restructure — issue-zentrierte Docs-Struktur für neue Projekte

> **Spec-ID:** skill-sdd-restructure
> **Datum:** 2026-07-06
> **Autor:** Noah + Orchestrator (Knowledge Hub)
> **Status:** Draft (warte auf Noah-Freigabe)
> **Plan:** `docs/issues/skill-sdd-restructure/plan.md`

## Vision

Der `workspace-bootstrap`-Skill erzeugt aktuell für neue Projekte eine flache
`docs/superpowers/`-Struktur (`specs/`, `plans/`, `explanations/`,
`retrospectives/`). Diese Struktur hat ein Entdeckbarkeits- und Context-Problem:

- **Keine Backlog-Entdeckung:** Agenten wissen beim Onboarding nicht, welche
  Tasks offen sind — sie müssten alle Specs scannen.
- **Context-Verschmutzung:** Beim Bearbeiten eines Tasks lädt ein Agent
  potenziell alle Specs + Pläne + alle `docs/ai/`-Dateien, auch irrelevante.
- **Kein selektives Laden:** Specs und Pläne sind global in flachen Ordnern,
  nicht task-gebündelt.

Die Lösung ist eine **issue-zentrierte Struktur** (`docs/issues/<task-id>/`),
die Spec + Plan + relevante Kontext-Abschnitte pro Task bündelt, plus eine
`docs/ai/open-work.md` als zentraler Index. Das entspricht dem
Spec-Driven-Development-Muster aus agentic-dev.org und dem `backlog.md`-Pattern
aus jduncan.io (43-Agent-System).

Diese Spec definiert den kompletten Bruch: der Skill erzeugt ab sofort NUR
noch die neue Struktur. Alte Projekte (Knowledge Hub, nak-hopper-game,
video-blog) behalten ihre alte `docs/superpowers/`-Struktur — sie werden
nicht migriert.

## Recherche-Grundlage

Die Erkenntnisse basieren auf 4 Quellen (volle Quellen im Context-Ordner):

1. **agentic-dev.org Handbook — Spec-Driven Development**: SDD ersetzt
   User-Stories durch maschinenlesbare Specs. Drei Assets pro Spec:
   Behavioral Contract, System Constitution, Actionable Task Map.
   Versioniert in Git, modular, executable.
   Quelle: `context/sdd-research-agentic-dev.md`

2. **jduncan.io — 43-Agent-System mit backlog.md**: Praxisbericht über 43
   Agenten, die versehentlich SDD gemacht haben. 5 Verbesserungen
   identifiziert, davon 2 auf uns übertragbar: `backlog.md` als Index und
   selektives Context-Loading (Muster 1).
   Quelle: `context/sdd-research-jduncan.md`

3. **GitHub Spec Kit**: Offizielles Open-Source-Toolkit für SDD. 4 Phasen:
   Specify → Plan → Tasks → Implement. Bestätigt unsere Spec+Plan-Konvention.
   Quelle: `context/sdd-research-github-spec-kit.md`

4. **flowspec / Beads / daax.dev**: Git-native Issue-Tracker für
   AI-Coding-Agents. `backlog.md` als etabliertes Pattern in der Community.

## Neue Struktur

### Alte Struktur (wird NICHT mehr erzeugt)

```
docs/superpowers/
├── specs/
│   ├── 2026-07-06-foo-design.md
│   └── 2026-07-06-bar-design.md
├── plans/
│   ├── 2026-07-06-foo.md
│   └── 2026-07-06-bar.md
├── explanations/
├── retrospectives/
├── quality-reports/
└── reviews/
```

### Neue Struktur (wird ab sofort erzeugt)

```
docs/issues/
├── <task-id>/                      # z.B. godot-017-fix, foo-feature, bar-bugfix
│   ├── spec.md                     # Behavioral Contract + System Constitution
│   ├── plan.md                     # Actionable Task Map (Schritt-für-Schritt)
│   ├── context/                    # Nur die für diesen Task relevanten Doku-Abschnitte
│   │   ├── best-practices-performance.md   # z.B. nur der Performance-Abschnitt
│   │   └── architecture-search.md          # z.B. nur die Such-Pipeline-Sektion
│   ├── retrospective.md            # Nach Abschluss: Retrospektive
│   ├── explanation.md              # Nach Abschluss: Explain-Location-Doku
│   └── quality-report.md           # Optional: Eval-Report bei Quality-Iterationen
│
docs/ai/
├── README.md                       # Onboarding-Reihenfolge (enthält Verweis auf open-work.md)
├── open-work.md                    # NEU: zentraler Index aller offenen Tasks (backlog.md)
├── project-context.md
├── architecture.md
├── best-practices.md
├── decisions.md
├── known-issues.md
├── fixes.md
├── validation.md
├── security.md
├── changelog.md
└── handoffs/
```

### Task-ID-Konvention

- Format: `<kurzer-slug>` (kein Datum-Präfix mehr, das Datum steht im Git)
- Beispiele: `godot-017-fix`, `davinci-personal-notes`, `video-blog-setup`,
  `auth-token-refresh`, `cli-export-command`
- Kleinbuchstaben, Wörter mit `-` getrennt, max 30 Zeichen
- Eindeutig pro Repo (keine Kollisionen)

### Was verschwindet

- `docs/superpowers/specs/` → wird zu `docs/issues/<task-id>/spec.md`
- `docs/superpowers/plans/` → wird zu `docs/issues/<task-id>/plan.md`
- `docs/superpowers/explanations/` → wird zu `docs/issues/<task-id>/explanation.md`
- `docs/superpowers/retrospectives/` → wird zu `docs/issues/<task-id>/retrospective.md`
- `docs/superpowers/quality-reports/` → wird zu `docs/issues/<task-id>/quality-report.md`
- `docs/superpowers/reviews/` → Reviews sind Teil der `plan.md` (Blind-Spot-Review-Ergebnisse fließen in den Plan ein)

Der komplette `docs/superpowers/`-Ordner wird NICHT mehr erzeugt.

### Was neu ist

- `docs/issues/` — pro Task ein Ordner mit spec.md + plan.md + context/
- `docs/ai/open-work.md` — zentraler Index (backlog.md-Pattern)

## `docs/ai/open-work.md` — der zentrale Index

Eine kompakte Index-Datei, die beim Agenten-Onboarding gelesen wird (nach
`docs/ai/README.md`). Enthält NUR Verweise, nie Spec-Inhalte.

### Struktur

```markdown
# Open Work — <Workspace-Name>

> Index der offenen Tasks. Agenten lesen diese Datei beim Onboarding,
> wählen einen Task, und laden NUR den entsprechenden `docs/issues/<task-id>/`-Ordner.
>
> Workflow: 1. open-work.md lesen → 2. Task wählen → 3. docs/issues/<task-id>/ laden
> → 4. Spec + Plan + context/ abarbeiten → 5. bei Abschluss: retrospective.md +
> explanation.md schreiben, Status in open-work.md auf "done" setzen.

## Offene Tasks

| Task-ID | Spec | Plan | Priorität | Status | Kurzbeschreibung |
|---|---|---|---|---|---|
| godot-017-fix | docs/issues/godot-017-fix/spec.md | docs/issues/godot-017-fix/plan.md | high | open | Performance-Regression fixen |
| foo-feature | docs/issues/foo-feature/spec.md | docs/issues/foo-feature/plan.md | medium | open | Foo-Feature implementieren |

## Abgeschlossene Tasks

| Task-ID | Abschluss | Retrospektive | Zusammenfassung |
|---|---|---|---|
| video-blog-setup | 2026-06-27 | docs/issues/video-blog-setup/retrospective.md | Workspace-Setup abgeschlossen |

## Cleanup-Tasks

- [ ] Backups löschen (nur nach Noah-Freigabe)
- [ ] Rollback godot-017 (Fallback falls godot-017-fix nicht hilft)
```

### Regeln

- **Reiner Index** — keine Spec-Inhalte, nur Pfade + 1-Zeilen-Beschreibung
- **Offene Tasks** haben Status `open` oder `in-progress`
- **Abgeschlossene Tasks** haben Status `done` mit Abschluss-Datum — werden
  nach 10 Einträgen archiviert (in eine Sektion „Archiv" unten, die
  gelegentlich ausgemistet wird)
- **Cleanup-Tasks** sind checkbox-Listen für triviale Aufgaben ohne eigenen
  Spec/Plan-Ordner
- **Pfade relativ** zum Repo-Root
- **Größenbegrenzung:** ~30-80 Zeilen, <5 KB

## Context-Loading-Rules (Muster 1 aus jduncan.io)

Beim Bearbeiten eines Tasks lädt ein Agent NUR den `docs/issues/<task-id>/`-Ordner
— nicht alle `docs/ai/`-Dateien und nicht alle anderen Issue-Ordner.

### Onboarding-Phase (jeder Agent)

1. `AGENTS.md` lesen
2. `docs/ai/README.md` lesen (Lese-Reihenfolge)
3. `docs/ai/open-work.md` lesen (welche Tasks sind offen?)
4. `docs/ai/project-context.md` lesen (Projekt-Übersicht)

Dann: entweder Task vom Nutzer vorgegeben → direkt zu Schritt 5,
oder höchst-priotisierten offenen Task wählen.

### Task-Bearbeitungs-Phase

5. `docs/issues/<task-id>/spec.md` lesen
6. `docs/issues/<task-id>/plan.md` lesen
7. `docs/issues/<task-id>/context/*.md` lesen (nur die relevanten Doku-Abschnitte)
8. Spezifische `docs/ai/<file>.md` nur bei Bedarf (z.B. `validation.md` für
   den validate-Step, `security.md` für den security-Review-Step)

### Was NICHT geladen wird

- Andere `docs/issues/<andere-task-id>/`-Ordner
- Alle Specs/Pläne gleichzeitig
- `docs/ai/architecture.md` + `domain-model.md` + `best-practices.md` +
  `known-issues.md` zusammen (außer wenn der Task sie explizit braucht)

### Dokumentation im Skill

Die Context-Loading-Rules werden in der `AGENTS.md`-Vorlage (sibling-template)
und im Orchestrator-Agent-Prompt dokumentiert. Die `docs/ai/README.md`-Vorlage
enthält einen Verweis auf `open-work.md` in der Lese-Reihenfolge.

## `spec.md` — Template

Jede `docs/issues/<task-id>/spec.md` folgt diesem Template:

```markdown
# Spec: <Task-Titel>

> **Task-ID:** <task-id>
> **Datum:** YYYY-MM-DD
> **Autor:** <Wer schreibt die Spec>
> **Status:** draft | approved | in-progress | done
> **Plan:** docs/issues/<task-id>/plan.md

## Vision

<Was soll erreicht werden, warum, in 2-3 Absätzen>

## Ursachen / Kontext

<Bei Bugfixes: Ursachen-Analyse. Bei Features: Motivation und Constraints.>

## Lösungsansatz

<Architektur, Maßnahmen, Alternativen mit Trade-offs>

## Akzeptanzkriterien

- [ ] <Testbare Bedingung 1>
- [ ] <Testbare Bedingung 2>

## Betroffene Dateien

- <file1>
- <file2>

## Referenzen

- <Links zu relevanten Doku-Abschnitten in docs/issues/<task-id>/context/>
- <Externe Quellen falls vorhanden>
```

## `plan.md` — Template

Jede `docs/issues/<task-id>/plan.md` folgt diesem Template:

```markdown
# Plan: <Task-Titel>

> **Task-ID:** <task-id>
> **Datum:** YYYY-MM-DD
> **Spec:** docs/issues/<task-id>/spec.md
> **Status:** draft | approved | in-progress | done

## Tasks

### Task 1: <Titel>
- [ ] <Schritt 1>
- [ ] <Schritt 2>
- **Verify:** <Wie wird dieser Task verifiziert?>

### Task 2: <Titel>
- [ ] <Schritt 1>
- **Verify:** <Wie wird dieser Task verifiziert?>

## Validierung

- [ ] <Validierungsschritt 1>
- [ ] <Validierungsschritt 2>

## Open Questions

- <Frage an Noah>
```

## `context/` — Relevante Doku-Abschnitte

Pro Task können relevante Abschnitte aus `docs/ai/`-Dateien als Kopien in
`docs/issues/<task-id>/context/` abgelegt werden. Das verhindert, dass ein
Agent die ganze `docs/ai/best-practices.md` laden muss, wenn er nur den
Performance-Abschnitt braucht.

### Konvention

- Dateiname: `<source-file>-<section-name>.md` (z.B.
  `best-practices-performance.md`, `architecture-search-pipeline.md`)
- Inhalt: Kopie des relevanten Abschnitts aus der Quelldatei
- Referenz: am Anfang der Datei steht „> Quelle: `docs/ai/best-practices.md`
  Sektion „Performance""

### Wann anlegen

- Wenn ein Task einen spezifischen Doku-Abschnitt braucht, der <200 Zeilen
  aus einer >500-Zeilen-Datei ist
- Wenn der Task mehrere Doku-Abschnitte aus verschiedenen Dateien braucht
- NICHT bei trivialen Tasks, die keine Doku-Referenz brauchen

## Änderungen am Skill

Diese Spec ändert den `workspace-bootstrap`-Skill wie folgt:

### 1. `SKILL.md` (386 Zeilen)

- Phase A: Ersetze `docs/superpowers/specs/` + `plans/` durch
  `docs/issues/<task-id>/`-Struktur in der Beschreibung
- Workflow-Sektion: Pfade anpassen (Spec/Plan/Retrospektive/Explanation
  liegen jetzt im Issue-Ordner)
- Critical Rules: neue Task-ID-Konvention dokumentieren
- Context-Loading-Rules als neue Sektion

### 2. `references/sibling-template.md` (582 Zeilen)

- `docs/superpowers/`-Sektion (Zeile 317-328) ersetzen durch
  `docs/issues/`-Struktur
- `docs/ai/README.md`-Vorlage: Verweis auf `open-work.md` ergänzen
- `docs/ai/open-work.md` als neue Template-Datei ergänzen
- AGENTS.md-Vorlage: Context-Loading-Rules ergänzen
- Alle Pfad-Referenzen von `docs/superpowers/specs/` → `docs/issues/<task-id>/spec.md`

### 3. `references/meta-repo-structure.md` (767 Zeilen)

- Gleiches: `docs/superpowers/` → `docs/issues/` + `open-work.md`

### 4. `references/agent-templates.md` (889 Zeilen)

- Alle Subagents, die Specs/Pläne referenzieren:
  - `orchestrator.md`: Context-Loading-Rules, Pfad-Konvention
  - `plan-change.md`: Spec/Plan in `docs/issues/<task-id>/`
  - `implement-change.md`: lädt nur Issue-Ordner, nicht alle Specs
  - `update-docs.md`: `open-work.md` aktualisieren bei Task-Abschluss
  - `retrospect-iteration.md`: Retrospektive in Issue-Ordner
  - `explain-location.md`: Explanation in Issue-Ordner
  - `review-plan-blindspots.md`: liest Spec/Plan aus Issue-Ordner
  - `review-diff.md`: prüft Issue-Ordner-Struktur

### 5. `references/plan-template.md` (180 Zeilen)

- Template an neue `plan.md`-Struktur anpassen

### 6. Neue Datei: `references/open-work-template.md`

- Template für `docs/ai/open-work.md`

## Akzeptanzkriterien

- [ ] SKILL.md beschreibt die `docs/issues/<task-id>/`-Struktur, nicht mehr
  `docs/superpowers/specs/` + `plans/`
- [ ] `sibling-template.md` erzeugt `docs/issues/` + `docs/ai/open-work.md`,
  nicht `docs/superpowers/specs/` + `plans/`
- [ ] `meta-repo-structure.md` entsprechend angepasst
- [ ] Alle 12 Subagent-Templates in `agent-templates.md` referenzieren
  `docs/issues/<task-id>/spec.md` + `plan.md`, nicht `docs/superpowers/specs/`
- [ ] `plan-template.md` folgt der neuen Struktur
- [ ] Neue Datei `references/open-work-template.md` existiert
- [ ] Context-Loading-Rules sind im Orchestrator-Prompt und in der
  AGENTS.md-Vorlage dokumentiert
- [ ] `docs/ai/README.md`-Vorlage enthält Verweis auf `open-work.md` in
  Lese-Reihenfolge
- [ ] Keine Datei im Skill referenziert noch `docs/superpowers/specs/` oder
  `docs/superpowers/plans/` (verifizierbar via grep)
- [ ] Die Lessons-Learned-Sektion des Skills bleibt erhalten (Historie)
- [ ] Skill bleibt funktionsfähig: ein Test-Bootstrap würde die neue Struktur
  erzeugen

## Betroffene Dateien im Skill

- `SKILL.md` (Haupt-Änderung)
- `references/sibling-template.md` (Struktur-Änderung + neue Templates)
- `references/meta-repo-structure.md` (Struktur-Änderung)
- `references/agent-templates.md` (alle 12 Subagent-Templates)
- `references/plan-template.md` (Template-Anpassung)
- `references/open-work-template.md` (NEU)
- `README.md` (optional: Beschreibung aktualisieren)

## Nicht-Ziele

- **KEINE Migration alter Projekte** — Knowledge Hub, nak-hopper-game,
  video-blog behalten ihre `docs/superpowers/`-Struktur. Sie werden nicht
  umgestellt.
- **KEINE Änderung am Workflow selbst** — die 8-Schritt-Feedback-Loop
  (plan → review → implement → validate → test → security → review-diff →
  update-docs → retrospect → explain) bleibt identisch. Nur die Pfade
  ändern sich.
- **KEINE Änderung an den Subagent-Rollen** — die 12 Subagents behalten
  ihre Aufgaben und Permissions. Nur ihre Pfad-Referenzen ändern sich.
- **KEINE Änderung an testing-strategy / security-templates** — diese
  Referenzdateien bleiben unangetastet (sie sind projekttyp-spezifisch,
  nicht struktur-spezifisch).
- **KEINE Änderung an `workspace_check.sh` / `workspace_status.sh`** —
  diese prüfen Repo-Struktur, nicht Docs-Struktur.

## Risiken

1. **Alte Subagent-Templates haben Pfade zu `docs/superpowers/` hardcoded** —
   muss via grep verifiziert werden, dass alle ersetzt sind
2. **Lessons-Learned-Sektion im SKILL.md** referenziert alte Pfade —
   muss als Historie erhalten bleiben, aber klar als „alte Struktur" markiert
   werden
3. **OpenCode-Konfiguration** (`opencode.json`) referenziert möglicherweise
  `docs/superpowers/` in `instructions` — muss geprüft werden
4. **README.md des Skills** beschreibt die alte Struktur — muss aktualisiert
   werden
5. **`docs/issues/` vs `docs/superpowers/` Namensgebung** — `issues` ist
   etablierter SDD-Begriff, aber möglicherweise verwirrend für jemanden, der
   GitHub Issues erwartet. Im Template dokumentieren, dass es sich um
   „lokale Issue-Ordner" handelt, nicht GitHub Issues.

## Open Questions für Noah

1. **`docs/issues/` als Name OK?** Alternativ: `docs/tasks/`, `docs/work/`,
   `docs/iterations/`. Ich empfehle `docs/issues/` wegen SDD-Konvention.
2. **Soll `open-work.md` `open-work.md` oder `backlog.md` heißen?** Ersteres
   ist sprechender, letzteres ist etablierter Community-Begriff.
3. **Soll die `context/`-Abschnitt-Kopie automatisch beim Plan-Schreiben
   entstehen, oder manuell?** Empfehlung: manuell durch den plan-change-
   Subagent, der die relevanten Abschnitte aus `docs/ai/` extrahiert.
