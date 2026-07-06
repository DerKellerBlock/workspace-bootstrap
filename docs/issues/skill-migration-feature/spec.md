# Spec: Skill Migration Feature — Alt → Neu Struktur Konvertierung

> **Task-ID:** skill-migration-feature
> **Datum:** 2026-07-06
> **Autor:** Noah + Orchestrator
> **Status:** draft (warte auf Noah-Freigabe)
> **Plan:** docs/issues/skill-migration-feature/plan.md

## Vision

Der `workspace-bootstrap`-Skill kann derzeit nur **neue** Projekte mit der
issue-zentrierten SDD-Struktur (`docs/issues/<task-id>/`) erzeugen. Bestehende
Projekte (Knowledge Hub, nak-hopper-game, video-blog) haben noch die alte
`docs/superpowers/`-Struktur (`specs/`, `plans/`, `explanations/`,
`retrospectives/`, `quality-reports/`, `reviews/`).

Diese Spec definiert einen **Migrations-Modus** im Skill, der bestehende
Projekte von der alten auf die neue Struktur umstellt. Der Skill erkennt
die alte Struktur per **Auto-Detection** und bietet die Migration an.

## Entdeckung (Knowledge Hub als Referenz)

Die Analyse des Knowledge Hub (größtes bestehendes Projekt) ergab:

- **56 Dateien** in 6 Ordnern (specs, plans, explanations, retrospectives,
  quality-reports, reviews)
- **37 eindeutige Task-IDs** nach Normalisierung (Datum-Präfix + Suffix entfernt)
- **Keine Kollisions-Konflikte** bei normalisierten Slugs
- **10 Specs ohne Plan**, **2 Plans ohne Spec** (nicht jede Iteration hatte
  alle 4 Dateitypen)
- **Inkonsistente Suffix-Patterns**: Specs haben `-design`-Suffix, Retrospectives
  haben `-retro`-Suffix, Explanations haben `-location` oder
  `-iteration-location`-Suffix — Pläne, Quality-Reports und Reviews haben
  keine Suffixe
- **Zusätzliche Ordnertypen**: `quality-reports/` und `reviews/` existieren
  in der alten Struktur, haben aber keine Entsprechung in der neuen Struktur
  (sie werden als `context/`-Dateien oder als zusätzliche Dateien im Task-Ordner
  migriert)

## Migrations-Logik

### Auto-Detection

Der Skill erkennt die alte Struktur, wenn im Ziel-Repo ein `docs/superpowers/`
-Verzeichnis mit mind. einem der Unterordner `specs/`, `plans/`,
`explanations/`, `retrospectives/` existiert. Er bietet dann die Migration an:

> „Ich habe eine alte `docs/superpowers/`-Struktur erkannt
> (`specs/`, `plans/`, `explanations/`, `retrospectives/`). Soll ich auf
> die neue `docs/issues/<task-id>/`-Struktur migrieren? (Backup wird
> empfohlen)"

### Task-ID-Mapping (Option a — Datum-Präfix entfernen, Slug behalten)

Jede alte Datei wird normalisiert:

1. **Datum-Präfix entfernen:** `2026-07-04-acceleration-mps-parallel-design.md`
   → `acceleration-mps-parallel-design.md`
2. **Dateiendung entfernen:** `.md` abschneiden
3. **Typ-Suffix entfernen** (nur bei Specs, Retrospectives, Explanations):
   - `-design` (Specs)
   - `-retro` (Retrospectives)
   - `-location`, `-iteration-location` (Explanations)
4. **Ergebnis = Task-ID:** z.B. `acceleration-mps-parallel`

Pläne, Quality-Reports und Reviews haben keine Typ-Suffixe und werden
direkt nach Schritt 1+2 als Task-ID verwendet.

### Datei-Zuordnung

Alle Dateien mit derselben normalisierten Task-ID werden in einen
`docs/issues/<task-id>/`-Ordner verschoben:

| Alt | Neu |
|---|---|
| `specs/<id>-design.md` | `docs/issues/<id>/spec.md` |
| `plans/<id>.md` | `docs/issues/<id>/plan.md` |
| `retrospectives/<id>-retro.md` | `docs/issues/<id>/retrospective.md` |
| `explanations/<id>-location.md` | `docs/issues/<id>/explanation.md` |
| `quality-reports/<id>.md` | `docs/issues/<id>/quality-report.md` |
| `reviews/<id>.md` | `docs/issues/<id>/review.md` |

Dateien ohne passendes Gegenstück (z.B. Spec ohne Plan) werden trotzdem
migriert — der Task-Ordner enthält dann nur die vorhandenen Dateien.

### Kollisions-Behandlung

Falls 2 alte Dateien nach Normalisierung dieselbe Task-ID ergeben
(Kollisions-Check im Skill), bricht der Skill ab und fordert eine
manuelle Entscheidung. Im Knowledge Hub wurden keine Kollisionen gefunden,
aber der Skill muss robust sein.

### `docs/ai/open-work.md` anlegen oder aktualisieren

Nach der Migration:

1. Falls `docs/ai/open-work.md` nicht existiert → aus Template
   (`references/open-work-template.md`) anlegen
2. Alle migrierten Tasks in „Abgeschlossene Tasks"-Tabelle eintragen
   (Status `done`, Abschluss-Datum = ursprüngliches Datum aus dem
   Dateinamen-Präfix, Retrospektive-Pfad = `docs/issues/<id>/retrospective.md`
   falls vorhanden)
3. Falls `docs/ai/open-work.md` bereits existiert → migrierte Tasks
   ergänzen, bestehende Einträge nicht überschreiben

### Alte Struktur entfernen

Nach erfolgreicher Migration und Noah-Freigabe:

1. `docs/superpowers/`-Verzeichnis wird in `docs/superpowers.bak-migration/`
   umbenannt (nicht sofort gelöscht — Rollback-Möglichkeit)
2. Noah kann `docs/superpowers.bak-migration/` später manuell löschen

### `docs/ai/README.md` aktualisieren

Die `docs/ai/README.md` wird aktualisiert, um die neue Struktur zu
reflektieren (Verweis auf `open-work.md` in Lese-Reihenfolge,
Context-Loading-Rules).

## Trigger

Der Skill wird durch Auto-Detection getriggert:

- Wenn der Skill in einem Verzeichnis aufgerufen wird, das
  `docs/superpowers/specs/` oder `docs/superpowers/plans/` enthält,
  erkennt er die alte Struktur und bietet die Migration an.
- Zusätzliche Trigger-Phrase: „migriere auf neue Struktur",
  „migrate to SDD", „convert docs structure", „struktur migrieren"
- Die Skill-Beschreibung im Frontmatter wird ergänzt.

## Änderungen am Skill

### 1. `SKILL.md`

- Neue Sektion „Migration-Modus: Alt → Neu Struktur" mit:
  - Auto-Detection-Beschreibung
  - Migrations-Logik (Task-ID-Mapping, Datei-Zuordnung,
    Kollisions-Behandlung)
  - `open-work.md`-Aktualisierung
  - Alte-Struktur-Entfernung (Backup, nicht sofort löschen)
- Trigger-Phrase in der Skill-Beschreibung (Frontmatter) ergänzt

### 2. `references/migration-template.md` (NEU)

- Migrations-Template mit Schritt-für-Schritt-Anleitung
- Normalisierungs-Regeln (Datum-Präfix, Suffix-Entfernung)
- Datei-Zuordnungs-Tabelle
- Kollisions-Behandlung
- `open-work.md`-Aktualisierungs-Logik
- Backup-Strategie
- Validierungs-Schritte

### 3. `references/sibling-template.md` + `meta-repo-structure.md`

- Hinweis ergänzen: „Bei bestehenden Projekten mit `docs/superpowers/`:
  siehe Migrations-Modus in `SKILL.md` und `references/migration-template.md`"

## Akzeptanzkriterien

- [ ] `SKILL.md` enthält eine „Migration-Modus"-Sektion mit Auto-Detection,
  Mappings-Logik, Kollisions-Behandlung
- [ ] `references/migration-template.md` existiert mit Schritt-für-Schritt-
  Anleitung
- [ ] Skill-Beschreibung (Frontmatter) enthält Trigger-Phrasen für Migration
- [ ] Migrations-Logik behandelt alle 6 alten Ordnertypen (specs, plans,
  explanations, retrospectives, quality-reports, reviews)
- [ ] Task-ID-Normalisierung entfernt Datum-Präfix + Typ-Suffix
  (`-design`, `-retro`, `-location`, `-iteration-location`)
- [ ] Kollisions-Behandlung bricht bei Duplicate-Task-ID ab
- [ ] `open-work.md` wird angelegt oder aktualisiert mit migrierten Tasks
- [ ] Alte Struktur wird in `docs/superpowers.bak-migration/` umbenannt
  (nicht gelöscht)
- [ ] `docs/ai/README.md` wird aktualisiert (Verweis auf `open-work.md`)
- [ ] `sibling-template.md` + `meta-repo-structure.md` haben Hinweis auf
  Migrations-Modus
- [ ] Skill bleibt funktionsfähig für neue Projekte (keine Regression)

## Betroffene Dateien im Skill

- `SKILL.md` (neue Sektion + Trigger-Phrase)
- `references/migration-template.md` (NEU)
- `references/sibling-template.md` (Hinweis)
- `references/meta-repo-structure.md` (Hinweis)

## Nicht-Ziele

- **KEINE automatische Migration ohne Freigabe** — der Skill bietet an,
  migriert aber nur nach Noahs Bestätigung
- **KEINE sofortige Löschung der alten Struktur** — Umbenennung in
  `docs/superpowers.bak-migration/` als Rollback-Möglichkeit
- **KEINE Migration von Nicht-dokumentations-Dateien** — nur
  `docs/superpowers/` wird migriert, nicht `docs/ai/` oder Code
- **KEINE In-Place-Modifikation von Spec-Inhalten** — Dateien werden
  verschoben, nicht inhaltlich angepasst (Pfade in Spec-Inhalten, die auf
  andere Specs verweisen, werden NICHT umgeschrieben — das wäre ein
  separates Follow-up)

## Risiken

1. **Pfade in Spec-Inhalten verweisen auf alte Struktur** — z.B. eine
   Spec schreibt „siehe `docs/superpowers/specs/2026-06-09-knowledge-hub-
   design.md`". Nach der Migration ist dieser Pfad ungültig. Die Migration
   verschiebt nur Dateien, sie schreibt keine Inhalte um. Folge: tote
   Links in Spec-Inhalten. Akzeptiert für diese Iteration — Follow-up
   möglich.
2. **Kollisionen bei ungewöhnlichen Dateinamen** — z.B.
   `2026-06-30-godot-005-fix.md` (Retrospective) vs
   `2026-06-30-godot-005-fix-iteration-location.md` (Explanation) →
   normalisiert zu `godot-005-fix` vs `godot-005-fix-iteration`. Keine
   Kollision, aber ungewöhnliche Namensmuster. Skill muss robust sein.
3. **`docs/ai/open-work.md` wächst** — bei 37 migrierten Tasks wird die
   Datei lang. Archiv-Sektion nötig (siehe `open-work-template.md`-Regel:
   nach 10 Einträgen ausmisten).
4. **Reviews haben keine Entsprechung in der neuen Struktur** — die alte
   `reviews/`-Ordner hatte Phase-Reviews (`phase-1-review.md` etc.), die
   keinem einzelnen Task zugeordnet sind. Diese werden als
   `docs/issues/<id>/review.md` migriert, aber `<id>` ist dann z.B.
   `phase-1-review` — ein „Task" ohne Spec/Plan. Akzeptiert.

## Open Questions für Noah

(keine — alle 3 Design-Entscheidungen sind bereits getroffen)
