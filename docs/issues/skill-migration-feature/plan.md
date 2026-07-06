# Plan: Skill Migration Feature — Alt → Neu Struktur Konvertierung

> **Task-ID:** skill-migration-feature
> **Datum:** 2026-07-06
> **Spec:** docs/issues/skill-migration-feature/spec.md
> **Status:** draft (warte auf Noah-Freigabe nach Spec-Review)

## Überblick

Implementierung eines Migrations-Modus im `workspace-bootstrap`-Skill, der
bestehende Projekte von der alten `docs/superpowers/`-Struktur auf die neue
`docs/issues/<task-id>/`-Struktur umstellt. Auto-Detection, Task-ID-Mapping,
Datei-Verschiebung, `open-work.md`-Aktualisierung, Backup.

Der Plan ist in 5 Tasks gegliedert, die sequenziell abgearbeitet werden.

## Tasks

### Task 1: `references/migration-template.md` neu anlegen

- [ ] Migrations-Template erstellen mit:
  - Auto-Detection-Logik (erkennt `docs/superpowers/` mit mind. einem
    Unterordner specs/plans/explanations/retrospectives)
  - Normalisierungs-Regeln (Datum-Präfix `^\d{4}-\d{2}-\d{2}-` entfernen,
    Typ-Suffixe `-design`, `-retro`, `-location`, `-iteration-location`
    entfernen)
  - Datei-Zuordnungs-Tabelle (6 alte Ordnertypen → neue Dateinamen)
  - Kollisions-Behandlung (bei Duplicate-Task-ID: Abbruch + manuelle
    Entscheidung)
  - `open-work.md`-Aktualisierungs-Logik (anlegen falls fehlt,
    migrierte Tasks in „Abgeschlossene Tasks"-Tabelle eintragen)
  - Backup-Strategie (`docs/superpowers/` → `docs/superpowers.bak-migration/`)
  - Validierungs-Schritte (grep nach verbleibenden `docs/superpowers`-
    Referenzen, Struktur-Check)
- [ ] Template enthält Beispiel für Knowledge Hub (37 Tasks, 56 Dateien)
- **Verify:** Datei existiert, ist <200 Zeilen, enthält alle 6 alten
  Ordnertypen in der Zuordnungs-Tabelle

### Task 2: `SKILL.md` ergänzen — Migration-Modus-Sektion

- [ ] Neue Sektion „Migration-Modus: Alt → Neu Struktur" in SKILL.md
  einfügen (vor „## Critical Rules")
- [ ] Sektion enthält:
  - Auto-Detection-Beschreibung (erkennt `docs/superpowers/`-Struktur)
  - Verweis auf `references/migration-template.md` für Schritt-für-Schritt
  - Task-ID-Mapping-Logik (Datum-Präfix + Suffix entfernen)
  - Datei-Zuordnungs-Tabelle (6 alte Ordnertypen → neue Dateinamen)
  - Kollisions-Behandlung (Abbruch bei Duplicate)
  - `open-work.md`-Aktualisierung
  - Backup-Strategie (`docs/superpowers.bak-migration/`)
- [ ] Trigger-Phrasen im Frontmatter (description) ergänzen:
  „migrate to SDD", „migriere auf neue Struktur", „convert docs structure",
  „struktur migrieren"
- [ ] Critical Rules ergänzen: „Migration NUR nach Noah-Freigabe",
  „Alte Struktur nicht sofort löschen — in `.bak-migration/` umbenennen"
- **Verify:** SKILL.md enthält „Migration-Modus"-Sektion, Frontmatter
  hat Trigger-Phrasen, Critical Rules haben Migration-Regeln

### Task 3: `references/sibling-template.md` + `meta-repo-structure.md` Hinweis

- [ ] In `sibling-template.md` (Sektion „4. docs/issues/ Structure"):
  Hinweis ergänzen „Bei bestehenden Projekten mit `docs/superpowers/`:
  siehe Migrations-Modus in SKILL.md und `references/migration-template.md`"
- [ ] In `meta-repo-structure.md` (Sektion „Issues-Struktur"):
  gleicher Hinweis ergänzen
- **Verify:** Beide Dateien enthalten den Hinweis auf Migrations-Modus

### Task 4: Validierung + Commit

- [ ] Globaler grep: `grep -rn "migration" SKILL.md references/migration-template.md`
  zeigt die neuen Referenzen
- [ ] Globaler grep: `grep -rn "docs/superpowers" SKILL.md` zeigt nur
  Historie-Treffer (wie bisher) + neue Migrations-Sektion
- [ ] Skill bleibt funktionsfähig für neue Projekte (keine Regression —
  die Migrations-Sektion ist additiv, ändert keine bestehenden Templates)
- [ ] Git-Commit im Skill-Repo
- **Verify:** Commit erfolgreich, keine Regression in bestehenden Templates

### Task 5: Retrospektive + Explanation + `open-work.md`-Update

- [ ] `docs/issues/skill-migration-feature/retrospective.md` schreiben
- [ ] `docs/issues/skill-migration-feature/explanation.md` schreiben
- [ ] `docs/ai/open-work.md` aktualisieren: skill-migration-feature als
  done markieren
- [ ] Git-Commit
- **Verify:** Beide Dateien existieren, `open-work.md` hat neuen Eintrag

## Validierung

- [ ] `SKILL.md` enthält „Migration-Modus"-Sektion
- [ ] `references/migration-template.md` existiert mit Schritt-für-Schritt-
  Anleitung und allen 6 Ordnertypen
- [ ] Frontmatter (description) enthält Trigger-Phrasen
- [ ] `sibling-template.md` + `meta-repo-structure.md` haben Hinweis
- [ ] Keine Regression in bestehenden Templates (Migrations-Sektion ist
  additiv)
- [ ] Skill bleibt funktionsfähig für neue Projekte

## Open Questions für Noah

(keine — alle Design-Entscheidungen getroffen: Option a für Task-ID-Mapping,
Sektion im SKILL.md + Spec/Plan, Auto-Detection)
