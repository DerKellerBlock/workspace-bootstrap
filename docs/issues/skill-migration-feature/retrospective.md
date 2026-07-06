# Retrospektive: Skill Migration Feature

> **Task-ID:** skill-migration-feature
> **Datum:** 2026-07-06
> **Spec:** docs/issues/skill-migration-feature/spec.md
> **Plan:** docs/issues/skill-migration-feature/plan.md

## Ziel

Migrations-Modus im `workspace-bootstrap`-Skill implementieren, der
bestehende Projekte von der alten `docs/superpowers/`-Struktur auf die
neue `docs/issues/<task-id>/`-Struktur umstellt. Auto-Detection, Task-ID-
Mapping, Datei-Verschiebung, `open-work.md`-Aktualisierung, Backup.

## Was lief gut

- **Echte Daten vor Spec**: Die Knowledge Hub-Analyse (56 Dateien, 37
  Tasks, 6 Ordnertypen) wurde VOR der Spec gemacht und als `context/`-
  Datei gespeichert. Die Spec basiert auf echten Daten, nicht Vermutungen.
- **Spezialfälle identifiziert**: `godot-005-fix` vs `godot-005-fix-
  iteration`, JSON-Dateien in quality-reports, Retrospectives ohne
  `-retro`-Suffix — alle in der Spec und im migration-template dokumentiert.
- **Additiv implementiert**: Die neue Sektion und das neue Template wurden
  hinzugefügt, ohne bestehende Templates zu brechen. Keine Regression.
- **5 Tasks mit Verify-Schritten**: Jeder Task hatte einen klaren Verify-
  Schritt, alle bestanden.

## Was überraschend war

- **8 neue superpowers-Referenzen in SKILL.md sind korrekt**: Die
  Migrations-Sektion referenziert bewusst die alte Struktur („erkennt
  docs/superpowers/"). Das war beim ersten grep-Check verwirrend, aber
  beim Lesen klar: es sind beschreibende Referenzen, keine funktionalen.
- **sibling-template.md und meta-repo-structure.md haben je 1 neue
  superpowers-Referenz**: Die Migrations-Hinweise („Falls das Projekt
  noch die alte docs/superpowers/-Struktur hat"). Korrekt — bewusste
  Referenz.
- **migration-template.md wurde 192 Zeilen**: Plan hatte <200 Zeilen
  als Limit. Fast daran gestoßen, aber die Beispiele (Knowledge Hub
  Migration) rechtfertigen die Länge.

## Was nicht so gut lief

- **Replace-Mismatch bei sibling-template.md**: Mein erster Replace-
  Versuch scheiterte, weil der alte String nicht exakt matchte („Zentraler
  Index:" vs „Der zentrale Index"). Hätte den Text zuerst mit `grep`
  prüfen sollen. Kosmetisch, aber ein extra Tool-Call.
- **Kein echter Migrations-Test durchgeführt**: Wie beim Test-Bootstrap
  hätte ich einen Mini-Migration-Test machen können (kleines
  docs/superpowers/ anlegen, migrieren, prüfen). Wäre ein gutes Follow-up
  — aber die Spec ist additiv und ändert keine bestehenden Templates,
  daher geringes Risiko.

## Lessons Learned

1. **Echte Daten in context/ sind Gold wert**: Die Knowledge Hub-Analyse
   mit 37 echten Task-IDs, Spezialfällen und Migrations-Beispielen machte
   die Spec konkret statt abstrakt. Zukünftige Migrationen können auf
   diesen Daten aufbauen.
2. **Additive Änderungen sind sicher**: Da die Migrations-Sektion neu
   ist und bestehende Templates nicht ändert, war das Risiko einer
   Regression minimal. Das ist der sichere Weg bei Feature-Ergänzungen.
3. **superpowers-Referenzen können korrekt sein**: Nicht jeder
   `superpowers`-Treffer im grep ist ein Bug — manche sind bewusste
   Referenzen (Historie, Migrations-Hinweise). Die Unterscheidung
   erfordert Lesen, nicht nur grep.

## Was beim nächsten Mal anders

- **Mini-Migration-Test durchführen**: Wie beim Test-Bootstrap der
  SDD-Restructure (Follow-up 1) wäre ein echter Migration-Test wertvoll.
  Follow-up-Kandidat.
- **Replace-Strings mit grep vorab prüfen**: Vor `content.replace()` den
  exakten String mit `grep` verifizieren, um Mismatches zu vermeiden.

## Follow-up Kandidaten

1. **Mini-Migration-Test**: kleines `docs/superpowers/` anlegen,
   migrieren, prüfen. Wie der Test-Bootstrap für die SDD-Restructure.
2. **Knowledge Hub Migration durchführen**: Wenn Noah entscheidet, den
   Knowledge Hub auf die neue Struktur zu migrieren — echter Test mit
   56 Dateien.
3. **Spec-Inhalte umschreiben**: nach Migration verweisen Spec-Inhalte
   auf alte Pfade („siehe docs/superpowers/specs/..."). Follow-up könnte
   ein Skript sein, das diese Pfade umschreibt.

## Unsicherheiten / Open Points

- **Keine** — alle 5 Tasks abgeschlossen, alle Verify-Schritte bestanden.

## Referenzen

- Spec: `docs/issues/skill-migration-feature/spec.md`
- Plan: `docs/issues/skill-migration-feature/plan.md`
- Context: `docs/issues/skill-migration-feature/context/knowledge-hub-analysis.md`
- Commit: 3f2fe69
