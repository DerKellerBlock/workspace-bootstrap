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

## Schritt 6: Referenzen und Instruktionen aktualisieren

Die Migration verschiebt nicht nur Dateien — sie muss auch **Referenzen**
in Konfigurations- und Agent-Dateien aktualisieren und **Instruktionen**
ergänzen, damit die Subagents mit der neuen Struktur arbeiten.

### Schritt 6a: `docs/ai/README.md` aktualisieren

1. Verweis auf `open-work.md` in der Lese-Reihenfolge ergänzen
2. Context-Loading-Rules ergänzen (falls noch nicht vorhanden)
3. Falls die README noch `docs/superpowers/`-Pfade enthält, diese
   durch `docs/issues/<task-id>/` ersetzen

### Schritt 6b: `AGENTS.md` aktualisieren

1. Alle `docs/superpowers/`-Pfade durch `docs/issues/<task-id>/` ersetzen
2. Onboarding-Sektion: `open-work.md` in Lese-Reihenfolge ergänzen
3. Falls Context-Loading-Rules fehlen: ergänzen

### Schritt 6c: `.opencode/agents/*.md` aktualisieren — Pfad-Replaces

Alle `docs/superpowers/`-Pfade in den Subagent-Prompts ersetzen:

```bash
grep -rn "docs/superpowers" .opencode/agents/
```

Typische Ersetzungen:
- `docs/superpowers/retrospectives/YYYY-MM-DD-<topic>-retro.md` →
  `docs/issues/<task-id>/retrospective.md`
- `docs/superpowers/explanations/YYYY-MM-DD-<topic>-location.md` →
  `docs/issues/<task-id>/explanation.md`
- `docs/superpowers/specs/<file>.md` → `docs/issues/<task-id>/spec.md`
- `docs/superpowers/plans/<file>.md` → `docs/issues/<task-id>/plan.md`

**Wichtig:** Ersetze nicht nur Pfade, sondern auch **Datum-Präfix-Pattern**
wie `YYYY-MM-DD-<topic>` durch `<task-id>` — die neue Struktur hat keine
Datum-Präfixe.

### Schritt 6d: `.opencode/agents/*.md` aktualisieren — Instruktionen ergänzen

**Das ist der Teil, den der Knowledge-Hub-Migration-Test aufgedeckt hat
und der beim ersten Migration-Feature-Release übersehen wurde.**

Pfad-Replaces allein reichen NICHT. Subagents, die Specs/Pläne schreiben
oder Doku aktualisieren, brauchen **explizite Instruktionen** für die neue
Struktur:

1. **Plan-Subagent** (z.B. `plan-hub-change.md`): ergänze Ausgabe-Instruktion
   „Schreibe Spec und Plan in `docs/issues/<task-id>/`:
   `spec.md` + `plan.md` + `context/`. Task-ID = `<kurzer-slug>`. Trage
   den neuen Task in `docs/ai/open-work.md` ein (Status `open`)."

2. **Update-Docs-Subagent** (z.B. `update-hub-docs.md`): ergänze
   „Bei Task-Abschluss: aktualisiere `docs/ai/open-work.md` — verschiebe
   Task-Zeile von 'Offene Tasks' nach 'Abgeschlossene Tasks', setze
   Status `done`."

3. **Read-Docs-Subagent** (z.B. `read-hub-docs.md`): ergänze `open-work.md`
   in der Lese-Priorität: „1. docs/ai/README.md, 2. docs/ai/open-work.md
   (welche Tasks offen?), 3. ..."

4. **Orchestrator** (z.B. `orchestrator-knowledge.md`): ergänze
   Onboarding-Sektion: „1. AGENTS.md, 2. docs/ai/README.md,
   3. docs/ai/open-work.md, 4. docs/ai/project-context.md, 5. Bei
   Task-Bearbeitung: NUR den `docs/issues/<task-id>/`-Ordner laden."

5. **Retrospect-Subagent** (z.B. `retrospect-iteration.md`): Pfad
   `docs/issues/<task-id>/retrospective.md` (wahrscheinlich schon durch
   6c erledigt, aber prüfen)

6. **Explain-Location-Subagent** (z.B. `explain-location.md`): Pfad
   `docs/issues/<task-id>/explanation.md` (wahrscheinlich schon durch
   6c erledigt, aber prüfen)

**Prüfung nach 6d:**
```bash
# Welche Agenten referenzieren open-work.md?
grep -l "open-work" .opencode/agents/*.md
# Welche Agenten referenzieren docs/issues/?
grep -l "docs/issues/" .opencode/agents/*.md
```

Es sollten mind. 4 Agenten `open-work.md` referenzieren (Orchestrator,
Plan, Read-Docs, Update-Docs) und mind. 5 Agenten `docs/issues/`
(diese 4 + Retrospect oder Explain-Location).

### Schritt 6e: `scripts/workspace_check.sh` aktualisieren

Falls das Skript `docs/superpowers/`-Pfade hardcoded hat:

```bash
grep -n "superpowers" scripts/workspace_check.sh
```

Ersetze:
- `docs/superpowers/specs` → `docs/issues`
- `docs/superpowers/plans` → `docs/issues`
- `docs/superpowers/explanations/.gitkeep` → `docs/ai/open-work.md` +
  `docs/issues/.gitkeep`
- `docs/superpowers/retrospectives/.gitkeep` → entfällt (in `docs/issues/`)

### Schritt 6f: `docs/README.md` aktualisieren

Falls die zentrale README `docs/superpowers/`-Referenzen hat:

```bash
grep -n "superpowers" docs/README.md
```

Ersetze durch `docs/issues/`-Referenzen.

## Schritt 7: Validierung

```bash
# 1. Neue Struktur existiert
test -d docs/issues && echo "✅ docs/issues/ exists" || echo "❌ FAIL"

# 2. Alte Struktur ist Backup
test -d docs/superpowers.bak-migration && echo "✅ backup exists" || echo "❌ FAIL"
test ! -d docs/superpowers && echo "✅ old superpowers removed" || echo "❌ FAIL"

# 3. Keine funktionalen docs/superpowers/ Referenzen mehr
grep -rn "docs/superpowers" docs/ai/ AGENTS.md .opencode/ scripts/workspace_check.sh 2>/dev/null | \
  grep -v "\.bak-migration" | grep -v "Historie" | grep -v "changelog" | grep -v "known-issues" | grep -v "fixes" && echo "❌ FAIL" || echo "✅ no functional refs"

# 4. open-work.md hat migrierte Tasks
grep -c "docs/issues/" docs/ai/open-work.md

# 5. Subagent-Instruktionen: open-work.md referenziert in mind. 4 Agenten
OPEN_WORK_REFS=$(grep -l "open-work" .opencode/agents/*.md 2>/dev/null | wc -l)
echo "open-work.md referenziert in $OPEN_WORK_REFS Agenten"
test "$OPEN_WORK_REFS" -ge 4 && echo "✅ PASS" || echo "❌ FAIL: zu wenige open-work-Referenzen"

# 6. Subagent-Instruktionen: docs/issues/ referenziert in mind. 5 Agenten
ISSUES_REFS=$(grep -l "docs/issues/" .opencode/agents/*.md 2>/dev/null | wc -l)
echo "docs/issues/ referenziert in $ISSUES_REFS Agenten"
test "$ISSUES_REFS" -ge 5 && echo "✅ PASS" || echo "❌ FAIL: zu wenige docs/issues-Referenzen"

# 7. workspace_check.sh: keine superpowers-Pfade
grep -c "superpowers" scripts/workspace_check.sh
# sollte 0 sein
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
