> Quelle: Analyse des Knowledge Hub-Repo am 2026-07-06
> `/Users/noahk/Documents/work/knowledge-hub/docs/superpowers/`

# Knowledge Hub: docs/superpowers/ Analyse

## Statistik

- **56 Dateien** in 6 Ordnern
- **37 eindeutige Task-IDs** nach Normalisierung
- **Keine Kollisions-Konflikte** bei normalisierten Slugs
- **10 Specs ohne Plan** (nicht jede Spec hatte einen Plan)
- **2 Plans ohne Spec** (Plans, die ohne vorangehende Spec geschrieben wurden)

## Ordner-Statistik

| Ordner | Dateien | Typ-Suffix | Beispiel |
|---|---|---|---|
| specs/ | 14 | `-design` | `2026-07-04-acceleration-mps-parallel-design.md` |
| plans/ | 6 | (kein) | `2026-06-09-retrieval-2-0.md` |
| explanations/ | 14 | `-location`, `-iteration-location` | `2026-06-30-godot-005-fix-iteration-location.md` |
| retrospectives/ | 14 | `-retro` (manche ohne) | `2026-06-30-godot-005-fix.md` |
| quality-reports/ | 7 | (kein, teils JSON) | `2026-06-30-godot-gap-closing-report.md` |
| reviews/ | 3 | (kein) | `2026-06-09-phase-1-review.md` |

## Normalisierungs-Regeln (erprobt)

1. Datum-Präfix `^\d{4}-\d{2}-\d{2}-` entfernen
2. Dateiendung `.md` entfernen
3. Typ-Suffix entfernen: `-design` (Specs), `-retro` (Retrospectives),
   `-location` / `-iteration-location` (Explanations)
4. Ergebnis = Task-ID (Beispiel: `2026-07-04-acceleration-mps-parallel-design`
   → `acceleration-mps-parallel`)

## Task-ID-Verteilung (37 Tasks)

Jeder Task hat unterschiedlich viele Dateitypen:

- **Nur Spec** (1 Datei): 5 Tasks — z.B. `knowledge-hub`,
  `improvement-roadmap-phase1-low-hanging-fruit`
- **Spec + Plan** (2 Dateien): 4 Tasks — z.B. `retrieval-2-0`,
  `knowledge-hub-test-suite`
- **Spec + Retro + Explanation** (3 Dateien): 1 Task —
  `phase-3-1-contextual-retrieval`
- **Spec + Plan + Retro + Explanation** (4 Dateien): 2 Tasks —
  `answer-synthesis`, `knowledge-hub-opencode-standard-migration`
- **Nur Retro + Explanation** (2 Dateien): 8 Tasks — z.B. `jina-reranker-test`,
  `phase-3-2-contextual-bm25`
- **Nur Plan** (1 Datei): 2 Tasks — `quality-evaluation-followups`,
  `godot-rst-parser`
- **Nur Quality-Report** (1 Datei): 4 Tasks — z.B. `davinci-resolve-real-world-eval`
- **Nur Review** (1 Datei): 3 Tasks — `phase-1-review`, `phase-2-final-review`,
  `phase-3-review`
- **Weitere Kombinationen**: restliche Tasks

## Spezialfälle

1. **`godot-005-fix` vs `godot-005-fix-iteration`** — Retrospective heißt
   `godot-005-fix`, Explanation heißt `godot-005-fix-iteration-location`.
   Normalisierung ergibt `godot-005-fix` vs `godot-005-fix-iteration` —
   2 verschiedene Task-IDs. Korrekt, aber ungewöhnlich.

2. **JSON-Dateien in quality-reports/** — `davinci_resolve_2026-06-30.json`
   und `godot_2026-06-30.json` haben kein Datum-Präfix im
   Standard-Format (Unterstrich statt Bindestrich). Normalisierung muss
   robust sein.

3. **Retrospectives ohne `-retro`-Suffix** — manche Retro-Dateien heißen
   z.B. `2026-06-30-godot-005-fix.md` (ohne `-retro`). Der Skill darf nicht
   strikt nach Suffix filtern, sondern nach Ordner-Zugehörigkeit.

## Migrations-Tabelle (Beispiele)

| Alt | Task-ID | Neu |
|---|---|---|
| `specs/2026-07-04-acceleration-mps-parallel-design.md` | `acceleration-mps-parallel` | `docs/issues/acceleration-mps-parallel/spec.md` |
| `plans/2026-06-09-retrieval-2-0.md` | `retrieval-2-0` | `docs/issues/retrieval-2-0/plan.md` |
| `retrospectives/2026-06-30-godot-005-fix.md` | `godot-005-fix` | `docs/issues/godot-005-fix/retrospective.md` |
| `explanations/2026-06-30-godot-005-fix-iteration-location.md` | `godot-005-fix-iteration` | `docs/issues/godot-005-fix-iteration/explanation.md` |
| `quality-reports/2026-06-30-godot-gap-closing-report.md` | `godot-gap-closing-report` | `docs/issues/godot-gap-closing-report/quality-report.md` |
| `reviews/2026-06-09-phase-1-review.md` | `phase-1-review` | `docs/issues/phase-1-review/review.md` |
