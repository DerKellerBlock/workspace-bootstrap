# Migration-Template (Alt → Neu Struktur)

> Schritt-für-Schritt-Anleitung für die Migration bestehender Projekte von
> der alten `docs/superpowers/`-Struktur auf die neue `docs/issues/<task-id>/`
> -Struktur. Wird vom `workspace-bootstrap`-Skill im Migrations-Modus verwendet.

## Wann Migration anbieten?

Der Skill erkennt die alte Struktur per **Auto-Detection**, wenn im
Ziel-Repo ein `docs/superpowers/`-Verzeichnis mit mind. einem der
Unterordner `specs/`, `plans/`, `explanations/`, `retrospectives/`
existiert. Er bietet dann die Migration an:

> „Ich habe eine alte `docs/superpowers/`-Struktur erkannt (`specs/`,
> `plans/`, `explanations/`, `retrospectives/`). Soll ich auf die neue
> `docs/issues/<task-id>/`-Struktur migrieren? (Backup wird empfohlen)"

**Nur nach Noahs ausdrücklicher Bestätigung** migrieren — niemals
automatisch.

## Schritt 1: Backup der alten Struktur

```bash
mv docs/superpowers docs/superpowers.bak-migration
```

Die alte Struktur wird **umbenannt**, nicht gelöscht — als
Rollback-Möglichkeit. Noah kann `docs/superpowers.bak-migration/` später
manuell löschen, wenn die Migration erfolgreich war.

## Schritt 2: `docs/issues/` anlegen

```bash
mkdir -p docs/issues
```

## Schritt 3: Task-IDs normalisieren

Für jede Datei in der alten Struktur wird eine **Task-ID** abgeleitet:

### Normalisierungs-Regeln

1. **Datum-Präfix entfernen:** `^\d{4}-\d{2}-\d{2}-` (z.B.
   `2026-07-04-acceleration-mps-parallel-design.md` →
   `acceleration-mps-parallel-design.md`)
2. **Dateiendung entfernen:** `.md` abschneiden
3. **Typ-Suffix entfernen** (nur bei Specs, Retrospectives, Explanations):
   - `-design` (Specs)
   - `-retro` (Retrospectives)
   - `-location`, `-iteration-location` (Explanations)
4. **Ergebnis = Task-ID** (Beispiel: `acceleration-mps-parallel`)

Pläne, Quality-Reports und Reviews haben keine Typ-Suffixe und werden
direkt nach Schritt 1+2 als Task-ID verwendet.

### Kollisions-Check

Falls 2 Dateien nach Normalisierung dieselbe Task-ID ergeben, bricht der
Skill ab und fordert eine manuelle Entscheidung. Beispiel-Kollision:
- `specs/2026-06-30-foo-design.md` → `foo`
- `specs/2026-06-30-foo.md` → `foo` (Kollision!)

Im Knowledge Hub wurden keine Kollisionen gefunden, aber der Skill muss
robust sein.

### Spezialfälle

- **Retrospectives ohne `-retro`-Suffix** — manche Retro-Dateien heißen
  z.B. `2026-06-30-godot-005-fix.md` (ohne `-retro`). Der Skill erkennt
  die Datei an der Ordner-Zugehörigkeit (`retrospectives/`), nicht am
  Suffix. Die Normalisierung versucht `-retro` zu entfernen, scheitert
  aber nicht, wenn es fehlt.
- **JSON-Dateien in quality-reports/** — `davinci_resolve_2026-06-30.json`
  hat ein Unterstrich-Datumsformat statt Bindestrich. Der Skill behandelt
  nur `.md`-Dateien, JSON-Dateien werden als `quality-report.md` mit
  entsprechendem Task-ID kopiert (oder übersprungen, wenn nicht `.md`).
- **Task-IDs mit ungewöhnlichen Namen** — z.B.
  `godot-005-fix` (Retrospective) vs `godot-005-fix-iteration`
  (Explanation). Das sind 2 verschiedene Task-IDs, korrekt.

## Schritt 4: Dateien zuordnen und verschieben

Alle Dateien mit derselben normalisierten Task-ID werden in einen
`docs/issues/<task-id>/`-Ordner verschoben:

| Alt (Ordner/Datei) | Neu (docs/issues/<task-id>/...) |
|---|---|
| `specs/<id>-design.md` | `spec.md` |
| `plans/<id>.md` | `plan.md` |
| `retrospectives/<id>-retro.md` oder `retrospectives/<id>.md` | `retrospective.md` |
| `explanations/<id>-location.md` oder `explanations/<id>-iteration-location.md` | `explanation.md` |
| `quality-reports/<id>.md` | `quality-report.md` |
| `reviews/<id>.md` | `review.md` |

### Vorgehen pro Task-ID

```bash
# Beispiel: Task-ID = "acceleration-mps-parallel"
mkdir -p docs/issues/acceleration-mps-parallel
cp docs/superpowers.bak-migration/specs/2026-07-04-acceleration-mps-parallel-design.md \
   docs/issues/acceleration-mps-parallel/spec.md
# (weitere Dateien kopieren, falls vorhanden)
```

**Wichtig:** Dateien werden **kopiert** (nicht verschoben), damit das
Backup in `docs/superpowers.bak-migration/` vollständig bleibt. Noah kann
das Backup später manuell löschen.

Dateien ohne passendes Gegenstück (z.B. Spec ohne Plan) werden trotzdem
migriert — der Task-Ordner enthält dann nur die vorhandenen Dateien.

## Schritt 5: `docs/ai/open-work.md` anlegen oder aktualisieren

### Falls `docs/ai/open-work.md` nicht existiert

Aus Template (`references/open-work-template.md`) anlegen.

### Migrierte Tasks eintragen

Alle migrierten Tasks werden in die „Abgeschlossene Tasks"-Tabelle
eingetragen:

| Task-ID | Abschluss | Retrospektive | Zusammenfassung |
|---|---|---|---|
| <task-id> | <Datum aus altem Dateinamen> | docs/issues/<task-id>/retrospective.md (falls vorhanden) | <1-Zeilen-Zusammenfassung aus Spec oder Dateiname> |

- **Abschluss-Datum** = das ursprüngliche Datum aus dem Dateinamen-Präfix
- **Retrospektive-Pfad** = `docs/issues/<task-id>/retrospective.md`
  (falls vorhanden, sonst leer)
- **Zusammenfassung** = kurze Beschreibung (aus Spec-Titel oder
  Dateinamen-Slug abgeleitet)

### Archiv-Regel

Falls nach der Migration >10 abgeschlossene Tasks in `open-work.md`
stehen, werden die ältesten in eine „Archiv"-Sektion unten verschoben
(siehe `references/open-work-template.md`-Regel).

## Schritt 6: `docs/ai/README.md` aktualisieren

Die `docs/ai/README.md` wird aktualisiert, um die neue Struktur zu
reflektieren:

1. Verweis auf `open-work.md` in der Lese-Reihenfolge ergänzen
2. Context-Loading-Rules ergänzen (falls noch nicht vorhanden)
3. Falls die README noch `docs/superpowers/`-Pfade enthält, diese
   durch `docs/issues/<task-id>/` ersetzen

## Schritt 7: Validierung

```bash
# 1. Neue Struktur existiert
test -d docs/issues && echo "✅ docs/issues/ exists" || echo "❌ FAIL"

# 2. Alte Struktur ist Backup
test -d docs/superpowers.bak-migration && echo "✅ backup exists" || echo "❌ FAIL"
test ! -d docs/superpowers && echo "✅ old superpowers removed" || echo "❌ FAIL"

# 3. Keine funktionalen docs/superpowers/ Referenzen mehr
grep -rn "docs/superpowers" docs/ai/ AGENTS.md .opencode/ 2>/dev/null | \
  grep -v "\.bak-migration" | grep -v "Historie" && echo "❌ FAIL" || echo "✅ no functional refs"

# 4. open-work.md hat migrierte Tasks
grep -c "docs/issues/" docs/ai/open-work.md
```

## Beispiel: Knowledge Hub Migration

Der Knowledge Hub hat 56 Dateien in 6 Ordnern, die zu 37 eindeutigen
Task-IDs normalisieren. Beispiele:

| Alt | Task-ID | Neu |
|---|---|---|
| `specs/2026-07-04-acceleration-mps-parallel-design.md` | `acceleration-mps-parallel` | `docs/issues/acceleration-mps-parallel/spec.md` |
| `plans/2026-06-09-retrieval-2-0.md` | `retrieval-2-0` | `docs/issues/retrieval-2-0/plan.md` |
| `retrospectives/2026-06-30-godot-005-fix.md` | `godot-005-fix` | `docs/issues/godot-005-fix/retrospective.md` |
| `explanations/2026-06-30-godot-005-fix-iteration-location.md` | `godot-005-fix-iteration` | `docs/issues/godot-005-fix-iteration/explanation.md` |
| `quality-reports/2026-06-30-godot-gap-closing-report.md` | `godot-gap-closing-report` | `docs/issues/godot-gap-closing-report/quality-report.md` |
| `reviews/2026-06-09-phase-1-review.md` | `phase-1-review` | `docs/issues/phase-1-review/review.md` |

Siehe `docs/issues/skill-migration-feature/context/knowledge-hub-analysis.md`
für die vollständige Analyse.

## Cleanup nach erfolgreicher Migration

Nach Noah-Freigabe:

```bash
rm -rf docs/superpowers.bak-migration
```

Nur manuell durch Noah — der Skill macht das nicht automatisch.
