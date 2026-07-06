# Explanation: Skill Migration Feature — Wo was liegt

> **Task-ID:** skill-migration-feature
> **Datum:** 2026-07-06

## Was geändert wurde

Der `workspace-bootstrap`-Skill hat jetzt einen **Migrations-Modus**, der
bestehende Projekte von der alten `docs/superpowers/`-Struktur auf die neue
`docs/issues/<task-id>/`-Struktur umstellt. Der Modus wird durch Auto-Detection
getriggert und ist additiv (bestehende Templates nicht geändert).

## Wo was zu finden ist

### Skill-Repo

- **Migration-Modus-Sektion:** `SKILL.md` Sektion „Migration-Modus: Alt →
  Neu Struktur" (vor „## Critical Rules")
- **Migrations-Template:** `references/migration-template.md` (192 Zeilen,
  Schritt-für-Schritt-Anleitung mit Normalisierungs-Regeln, Datei-Zuordnungs-
  tabelle für 6 alte Ordnertypen, Backup-Strategie, Validierung)
- **Trigger-Phrasen:** im Frontmatter (description) von `SKILL.md`:
  „migriere auf neue Struktur", „migrate to SDD", „convert docs structure",
  „struktur migrieren"
- **Critical Rules:** 2 neue Regeln: „Migration NUR nach Noah-Freigabe",
  „Alte Struktur nicht sofort löschen"
- **Hinweise:** `references/sibling-template.md` und
  `references/meta-repo-structure.md` haben Verweis auf Migrations-Modus

### Diese Iteration (Dogfooding)

- **Spec:** `docs/issues/skill-migration-feature/spec.md`
- **Plan:** `docs/issues/skill-migration-feature/plan.md`
- **Context:** `docs/issues/skill-migration-feature/context/knowledge-hub-analysis.md`
  (echte Knowledge Hub-Analyse: 56 Dateien, 37 Tasks, Spezialfälle)
- **Retrospective:** `docs/issues/skill-migration-feature/retrospective.md`
- **Explanation:** diese Datei

## Wie der Migrations-Modus funktioniert

### Auto-Detection

1. Skill wird in einem Verzeichnis aufgerufen
2. Skill prüft: existiert `docs/superpowers/` mit mind. einem Unterordner
   (`specs/`, `plans/`, `explanations/`, `retrospectives/`)?
3. Falls ja: Skill bietet Migration an („Soll ich migrieren?")
4. Nur nach Noahs Bestätigung: Migration starten

### Migrations-Schritte

1. **Backup:** `docs/superpowers/` → `docs/superpowers.bak-migration/`
2. **`docs/issues/` anlegen**
3. **Task-IDs normalisieren:** Datum-Präfix (`^\d{4}-\d{2}-\d{2}-`)
   entfernen, Typ-Suffix (`-design`, `-retro`, `-location`,
   `-iteration-location`) entfernen → Task-ID (z.B.
   `acceleration-mps-parallel`)
4. **Dateien kopieren:** alle Dateien mit derselben Task-ID in einen
   `docs/issues/<task-id>/`-Ordner (spec.md, plan.md, retrospective.md,
   explanation.md, quality-report.md, review.md)
5. **`docs/ai/open-work.md`:** migrierte Tasks als `done` eintragen
6. **`docs/ai/README.md`:** Verweis auf `open-work.md` ergänzen
7. **Validieren:** neue Struktur existiert, alte ist Backup

### Kollisions-Behandlung

Falls 2 alte Dateien nach Normalisierung dieselbe Task-ID ergeben →
Skill bricht ab, fordert manuelle Entscheidung.

### Backup-Strategie

Alte Struktur wird **umbenannt** (nicht gelöscht) →
`docs/superpowers.bak-migration/`. Noah kann später manuell löschen.

## Task-ID-Normalisierung (Beispiele)

| Alt | Task-ID | Neu |
|---|---|---|
| `specs/2026-07-04-acceleration-mps-parallel-design.md` | `acceleration-mps-parallel` | `docs/issues/acceleration-mps-parallel/spec.md` |
| `plans/2026-06-09-retrieval-2-0.md` | `retrieval-2-0` | `docs/issues/retrieval-2-0/plan.md` |
| `retrospectives/2026-06-30-godot-005-fix.md` | `godot-005-fix` | `docs/issues/godot-005-fix/retrospective.md` |
| `explanations/2026-06-30-godot-005-fix-iteration-location.md` | `godot-005-fix-iteration` | `docs/issues/godot-005-fix-iteration/explanation.md` |
| `quality-reports/2026-06-30-godot-gap-closing-report.md` | `godot-gap-closing-report` | `docs/issues/godot-gap-closing-report/quality-report.md` |
| `reviews/2026-06-09-phase-1-review.md` | `phase-1-review` | `docs/issues/phase-1-review/review.md` |

## Verifizierte vs. [unverified] Punkte

### Verifiziert

- Alle 5 Tasks abgeschlossen, alle Verify-Schritte bestanden
- Migration-Modus-Sektion in SKILL.md (1 Treffer)
- migration-template.md existiert (192 Zeilen)
- Trigger-Phrasen im Frontmatter (1 Treffer)
- Migrations-Hinweis in sibling-template.md (1 Treffer)
- Migrations-Hinweis in meta-repo-structure.md (1 Treffer)
- Critical Rules haben 2 neue Migration-Regeln
- Keine Regression: bestehende Templates unverändert (10 docs/issues/
  Referenzen in agent-templates.md erhalten)
- Commit 3f2fe69

### [unverified]

- **Kein echter Migrations-Test durchgeführt** — wie beim Test-Bootstrap
  der SDD-Restructure wäre ein Mini-Migration-Test wertvoll (kleines
  docs/superpowers/ anlegen, migrieren, prüfen). Follow-up-Kandidat.
- **Knowledge Hub Migration noch nicht durchgeführt** — der Skill kann
  jetzt migrieren, aber der Knowledge Hub hat noch die alte Struktur.
  Noah muss die Migration starten.

## Nächste Schritte für Noah

1. **Mini-Migration-Test (empfohlen):** kleines `docs/superpowers/`
  anlegen (z.B. 1 Spec + 1 Plan + 1 Retro), migrieren lassen, prüfen.
2. **Knowledge Hub Migration (optional):** Wenn du den Knowledge Hub
   migrieren willst, starte den Skill im Knowledge-Hub-Repo. Er wird
   `docs/superpowers/` erkennen und Migration anbieten. Backup wird
   automatisch gemacht.
3. **Backup später löschen:** Nach erfolgreicher Migration kann
   `docs/superpowers.bak-migration/` manuell gelöscht werden.
