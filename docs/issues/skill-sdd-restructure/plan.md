# Plan: Skill SDD Restructure — issue-zentrierte Docs-Struktur

> **Task-ID:** skill-sdd-restructure
> **Datum:** 2026-07-06
> **Spec:** docs/issues/skill-sdd-restructure/spec.md
> **Status:** draft (warte auf Noah-Freigabe nach Spec-Review)

## Überblick

Umbau des `workspace-bootstrap`-Skills von flacher `docs/superpowers/`-Struktur
auf issue-zentrierte `docs/issues/<task-id>/`-Struktur. Kompletter Bruch für
neue Projekte; alte Projekte werden nicht migriert.

Der Plan ist in 7 Tasks gegliedert, die sequenziell abgearbeitet werden.
Jeder Task hat einen Verify-Schritt, der vor dem nächsten Task bestätigt
werden muss.

## Tasks

### Task 1: Referenz-Datei `open-work-template.md` neu anlegen

- [ ] `references/open-work-template.md` erstellen mit Template für
  `docs/ai/open-work.md` (Index-Struktur mit Offene-Tasks-Tabelle,
  Abgeschlossene-Tasks-Tabelle, Cleanup-Tasks-Checkboxen)
- [ ] Template enthält Regeln: reiner Index, keine Spec-Inhalte, Pfade
  relativ, Größenbegrenzung ~30-80 Zeilen
- **Verify:** Datei existiert, ist <100 Zeilen, enthält Tabellen-Markdown

### Task 2: `references/sibling-template.md` anpassen

- [ ] Sektion „4. docs/superpowers/ Structure" (Zeile 317-328) ersetzen
  durch „4. docs/issues/ Structure" mit der neuen Ordner-Struktur
- [ ] `docs/ai/README.md`-Vorlage um Verweis auf `open-work.md` in der
  Lese-Reihenfolge ergänzen (Punkt 7)
- [ ] Neue Datei-Vorlage `docs/ai/open-work.md` ergänzen (verweist auf
  `references/open-work-template.md`)
- [ ] AGENTS.md-Vorlage: Context-Loading-Rules-Sektion ergänzen
  (Onboarding-Phase + Task-Bearbeitungs-Phase)
- [ ] Alle Pfad-Referenzen `docs/superpowers/specs/` →
  `docs/issues/<task-id>/spec.md`
- [ ] Alle Pfad-Referenzen `docs/superpowers/plans/` →
  `docs/issues/<task-id>/plan.md`
- [ ] Alle Pfad-Referenzen `docs/superpowers/explanations/` →
  `docs/issues/<task-id>/explanation.md`
- [ ] Alle Pfad-Referenzen `docs/superpowers/retrospectives/` →
  `docs/issues/<task-id>/retrospective.md`
- [ ] Hinweis ergänzen: `docs/superpowers/` wird NICHT mehr erzeugt
- **Verify:** `grep -n "docs/superpowers" references/sibling-template.md`
  gibt keine Treffer (außer in Lessons-Learned/Historie, klar markiert)

### Task 3: `references/meta-repo-structure.md` anpassen

- [ ] `docs/superpowers/`-Struktur im Meta-Repo-Template ersetzen durch
  `docs/issues/`-Struktur
- [ ] Meta-Repo bekommt ebenfalls `docs/ai/open-work.md` (für
  workspace-übergreifende Tasks)
- [ ] Alle Pfad-Referenzen wie in Task 2 anpassen
- **Verify:** `grep -n "docs/superpowers" references/meta-repo-structure.md`
  gibt keine Treffer (außer Historie)

### Task 4: `references/agent-templates.md` anpassen (alle 12 Subagents)

- [ ] `orchestrator.md`: Context-Loading-Rules in den Prompt aufnehmen
  (Onboarding liest `open-work.md`, Task-Bearbeitung lädt nur
  `docs/issues/<task-id>/`)
- [ ] `plan-change.md`: Spec/Plan werden in `docs/issues/<task-id>/`
  geschrieben; Task-ID statt Datum-Präfix
- [ ] `implement-change.md`: lädt nur den Issue-Ordner des aktiven Tasks,
  nicht alle Specs
- [ ] `update-docs.md`: bei Task-Abschluss `docs/ai/open-work.md` aktualisieren
  (Status open → done, Abschluss-Datum, Retrospektive-Pfad)
- [ ] `retrospect-iteration.md`: Retrospektive in
  `docs/issues/<task-id>/retrospective.md`
- [ ] `explain-location.md`: Explanation in
  `docs/issues/<task-id>/explanation.md`
- [ ] `review-plan-blindspots.md`: liest Spec/Plan aus Issue-Ordner
- [ ] `review-diff.md`: prüft Issue-Ordner-Struktur statt
  `docs/superpowers/`-Pfade
- [ ] `inspect-project.md`: liest `open-work.md` statt alle Specs zu scannen
- [ ] `test-feature.md` und `security-review.md`: Pfad-Referenzen anpassen
  (falls vorhanden)
- [ ] `validate-project.md`: Pfad-Referenzen anpassen
- **Verify:** `grep -n "docs/superpowers" references/agent-templates.md`
  gibt keine Treffer (außer Lessons-Learned-Sektion)

### Task 5: `references/plan-template.md` anpassen

- [ ] Template an neue `plan.md`-Struktur anpassen (Task-IDs statt
  Datum-Präfixe, Pfade zu `docs/issues/<task-id>/`)
- [ ] Spec-Referenz im Template-Header anpassen
- **Verify:** Template enthält `docs/issues/<task-id>/`-Pfade, keine
  `docs/superpowers/`-Pfade

### Task 6: `SKILL.md` anpassen

- [ ] Workflow-Sektion: Pfade anpassen (Spec/Plan/Retrospektive/Explanation
  in `docs/issues/<task-id>/`)
- [ ] Phase A: Beschreibung der neuen `docs/issues/`-Struktur statt
  `docs/superpowers/`
- [ ] Phase B: `docs/issues/`-Struktur in Sibling-Template-Referenz
- [ ] Critical Rules: neue Task-ID-Konvention dokumentieren (Format
  `<kurzer-slug>`, kein Datum-Präfix)
- [ ] Neue Sektion „Context-Loading-Rules" ergänzen (Muster 1 aus jduncan.io)
- [ ] Neue Sektion „Open-Work-Index" ergänzen (Verweis auf
  `references/open-work-template.md`)
- [ ] Lessons-Learned-Sektion: klar als „alte Struktur (Historie)" markieren,
  Pfade nicht ändern (Historie bleibt lesbar)
- **Verify:** `grep -n "docs/superpowers" SKILL.md` zeigt nur Treffer in
  Lessons-Learned-Sektion, klar markiert

### Task 7: `README.md` anpassen + Validierung

- [ ] README.md des Skills: Beschreibung der neuen Struktur, falls es
  `docs/superpowers/`-Referenzen enthält
- [ ] Globaler grep: `grep -rn "docs/superpowers" .` im Skill-Repo — darf
  nur Treffer in Lessons-Learned/Historie-Sektionen zeigen, klar markiert
- [ ] Verifikation, dass alle neuen Templates konsistent sind
  (Pfad-Schreibweise einheitlich `docs/issues/<task-id>/`)
- [ ] Git-Commit im Skill-Repo
- **Verify:** `grep -rn "docs/superpowers" .` im Skill-Repo zeigt nur
  Historie-Treffer; alle funktionalen Referenzen verwenden
  `docs/issues/<task-id>/`

## Validierung

- [ ] `grep -rn "docs/superpowers" /Users/noahk/.agents/skills/workspace-bootstrap/`
  zeigt nur Historie-Treffer in Lessons-Learned-Sektionen
- [ ] Alle 12 Subagent-Templates referenzieren `docs/issues/<task-id>/`
- [ ] `references/open-work-template.md` existiert und ist kompakt
- [ ] SKILL.md beschreibt die neue Struktur konsistent
- [ ] Skill bleibt funktionsfähig (ein mentaler Test-Bootstrap würde die
  neue Struktur erzeugen)

## Open Questions für Noah

1. **`docs/issues/` als Name OK?** Alternativ: `docs/tasks/`, `docs/work/`.
   Empfehle `docs/issues/` wegen SDD-Konvention.
2. **`open-work.md` oder `backlog.md`?** Empfehle `open-work.md`
  (sprechender, `backlog.md` ist im Repo-Root etablierter, aber wir haben
  es in `docs/ai/`).
3. **Soll die `context/`-Abschnitt-Kopie automatisch beim Plan-Schreiben
   entstehen, oder manuell?** Empfehle: manuell durch plan-change-Subagent.
4. **Soll ich den Plan jetzt schon freigeben und direkt implementieren,
   oder erst nach deiner Spec-Review?** Empfehle: erst Spec-Review durch
   Noah, dann Implementierung.
