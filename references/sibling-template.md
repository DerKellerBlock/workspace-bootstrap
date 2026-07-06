# Sibling-Repo Template Reference

Dieses Dokument enthält Templates für alle Sibling-Repodateien. Es wird in **Phase B** verwendet, wenn Sibling-Repos angelegt oder erweitert werden.

Platzhalter:
- `<WORKSPACE_NAME>` — Workspace-Name
- `<SIBLING_NAME>` — Name dieses Sibling-Repos
- `<WORKSTREAM_PURPOSE>` — Zweck des Siblings im Workspace
- `<PRIMARY_SKILLS>` — Hauptfähigkeiten/Schwerpunkt
- `<NEIGHBORING_WORKSTREAMS>` — Liste der Geschwister-Repos
- `<CURRENT_STATE>` — aktueller Status
- `<NEXT_CONCRETE_STEP>` — nächste konkrete Aufgabe
- `<SIBLING_ROLE>` — Rolle im Workspace
- `<TOOL_STACK>` — Tech-Stack des Siblings
- `<DOMAIN>` — Projektdomain
- `<QA_CHECKLIST>` — projektspezifische QA-Checkliste
- `<YEAR>` — Jahr für LICENSE
- `<COPYRIGHT_HOLDER>` — Copyright-Inhaber
- `<ASSET_PATTERNS>` — Git-LFS-Patterns (für Asset-Repos)

---

## 1. Sibling File Tree

```
<SIBLING_NAME>/
├── .gitignore
├── .gitattributes        # falls Asset-Repo
├── AGENTS.md
├── README.md
├── LICENSE
├── license-tracking.md   # falls Asset-Repo
├── docs/
│   ├── ai/
│   │   ├── README.md
│   │   ├── project-context.md
│   │   ├── architecture.md
│   │   ├── best-practices.md
│   │   ├── decisions.md
│   │   ├── known-issues.md
│   │   ├── fixes.md
│   │   ├── validation.md
│   │   ├── changelog.md
│   │   └── handoffs/
│   │       └── .gitkeep
│   ├── issues/
│   │   ├── .gitkeep
│   │   └── <task-id>/
│   │       ├── spec.md
│   │       ├── plan.md
│   │       ├── context/
│   │       │   └── .gitkeep
│   │       ├── retrospective.md      # nach Abschluss
│   │       └── explanation.md        # nach Abschluss
│   ├── decisions/
│   │   └── .gitkeep
│   ├── product/
│   │   └── README.md     # falls applicable
│   └── technical/
│       └── README.md     # falls applicable
```

---

## 2. AGENTS.md Template

```markdown
# AGENTS.md — <SIBLING_NAME>

Dieses Dokument fokussiert den Workstream des `<SIBLING_NAME>`-Siblings im <WORKSPACE_NAME>-Workspace. Es wird von jedem OpenCode-Agenten gelesen, der in diesem Repo arbeitet.

## Workstream-Zweck

<WORKSTREAM_PURPOSE>

## Primäre Fähigkeiten / Schwerpunkte

<PRIMARY_SKILLS>

## Nachbar-Workstreams (Geschwister-Repos)

<NEIGHBORING_WORKSTREAMS>

## Aktueller Zustand

<CURRENT_STATE>

Default (Skeleton-Phase nach Phase B):
```markdown
## Current State

Skeleton only. No code/content yet. Phase B am YYYY-MM-DD ausgefuehrt.
```

## Nächster konkreter Schritt

<NEXT_CONCRETE_STEP>

Default (Skeleton-Phase nach Phase B):
```markdown
## Next Concrete Step

Wait for approved plan in `../<META_REPO_NAME>/docs/issues/<task-id>/plan.md` before creating code/content.
```

## AI Agent Onboarding

Neue Agenten lesen zuerst:
1. `AGENTS.md` (diese Datei)
2. `docs/ai/README.md` (Lese-Reihenfolge + Context-Loading-Rules)
3. `docs/ai/open-work.md` (welche Tasks sind offen?)
4. `docs/ai/project-context.md`
5. Den ausgewählten Task-Ordner `docs/issues/<task-id>/` (spec.md + plan.md
   + context/) — nur den EINEN Task, nicht alle Issues
6. Bei Bedarf: spezifische `docs/ai/<file>.md` (z.B. `validation.md` für
   Validierung, `security.md` für Security-Review)
7. Bei Unklarheiten: `docs/ai/decisions.md` und `docs/decisions/`

## Context-Loading-Rules

- **Onboarding-Phase:** Lade `AGENTS.md` → `docs/ai/README.md` →
  `docs/ai/open-work.md` → `docs/ai/project-context.md`. Wähle dann einen
  Task aus `open-work.md` (höchste Priorität, oder vom Nutzer vorgegeben).
- **Task-Bearbeitung:** Lade NUR den `docs/issues/<task-id>/`-Ordner des
  ausgewählten Tasks (spec.md + plan.md + context/). Lade NICHT alle
  `docs/issues/`-Ordner oder alle `docs/ai/`-Dateien gleichzeitig.
- **Bei Bedarf:** Lade spezifische `docs/ai/<file>.md` nur wenn der Task
  sie benötigt (z.B. `validation.md` für den validate-Step, `security.md`
  für den security-Review-Step, `best-practices.md` für Code-Konventionen).

Erst danach dürfen Änderungen geplant oder ausgeführt werden.

## Cross-Coordination

- Cross-Sibling-Änderungen werden über den Orchestrator im Meta-Repo koordiniert.
- Es wird nicht ad-hoc in mehreren Repos gleichzeitig gearbeitet.
- Commits erfolgen pro Repo, nicht workspace-übergreifend.

## Decisions

Architektonische und konzeptionelle Entscheidungen werden als ADRs unter `docs/decisions/` gespeichert und in `docs/ai/decisions.md` verlinkt. Jede nicht-triviale Entscheidung bekommt einen Eintrag.

## Forbidden Actions

- Keine Änderungen an unrelated Files.
- Keine Code- oder Content-Erstellung ohne approved Plan.
- Keine Zerstörung existierender Files / Doku.
- Kein Commit, wenn `workspace_check.sh` FAIL zeigt.
- Keine Secrets committen.

## Naming Collision Note

(optional — nur falls relevant:)

Achtung: `<SIBLING_NAME>` kann mit `<META_REPO_NAME>/<X>` kollidieren. Konvention: Pfad-Präfixe immer auflösen. Beim Branch-Naming oder Script-Aufruf eindeutige Namen verwenden.

## Links

- Meta-Repo: `../<META_REPO_NAME>/`
- Workspace-Check: `../<META_REPO_NAME>/scripts/workspace_check.sh`
- Workspace-Plan: `../<META_REPO_NAME>/docs/issues/<task-id>/plan.md`
```

---

## 3. docs/ai/ Tree Templates

### `docs/ai/README.md`

```markdown
# AI Doku — <SIBLING_NAME>

Strukturierte Doku für AI-Agenten, die im `<SIBLING_NAME>`-Repo arbeiten.

## Dateien

- `project-context.md` — Repo-Überblick, Status, Tech-Stack
- `architecture.md` — interne Architektur, Verweis auf Meta-Architektur
- `best-practices.md` — Konventionen
- `decisions.md` — Entscheidungen (Link zu `../decisions/`)
- `known-issues.md` — Bekannte Issues
- `fixes.md` — Abgeschlossene Fixes
- `validation.md` — Verfügbare Checks + Content-QA-Checkliste
- `changelog.md` — Änderungsprotokoll
- `handoffs/` — Handoff-Doku für Folgesessions
- `open-work.md` — Index der offenen Tasks (welche Issues anstehen)
- `security.md` — Security-Checkliste + Risiken

## Lese-Reihenfolge für AI-Agenten

1. `project-context.md`
2. `open-work.md` — welche Tasks sind offen? Task wählen.
3. `architecture.md`
4. `validation.md`
5. `security.md` (bei Security-relevanten Änderungen)
6. Bei Feature-Arbeit: `docs/issues/<task-id>/`-Ordner laden (nur den
   ausgewählten Task, nicht alle Issues)

## Context-Loading-Rules

- **Onboarding:** Lade `AGENTS.md` → `docs/ai/README.md` → `docs/ai/open-work.md`
  → `docs/ai/project-context.md`. Wähle dann einen Task aus `open-work.md`.
- **Task-Bearbeitung:** Lade NUR `docs/issues/<task-id>/`-Ordner (spec.md +
  plan.md + context/). Lade NICHT alle `docs/issues/`-Ordner oder alle
  `docs/ai/`-Dateien gleichzeitig.
- **Bei Bedarf:** Lade spezifische `docs/ai/<file>.md` nur wenn der Task
  sie benötigt (z.B. `validation.md` für den validate-Step).
```

---

### `docs/ai/project-context.md`

```markdown
# Project Context — <SIBLING_NAME>

## Status

- **Phase:** Skeleton (Phase B abgeschlossen)
- **Datum:** YYYY-MM-DD

## Repo-Überblick

<SIBLING_NAME> ist das `<SIBLING_ROLE>`-Repo im <WORKSPACE_NAME>-Workspace.

## Tech-Stack

<TOOL_STACK>

## Nächste Schritte

(Nach erstem Plan ausfüllen.)
```

---

### `docs/ai/architecture.md`

```markdown
# Architecture — <SIBLING_NAME>

## Interne Architektur

(Wird nach ersten Iterationen befüllt.)

## Bezug zur Workspace-Architektur

Siehe `../../<META_REPO_NAME>/docs/ai/architecture.md` für die übergeordnete Workspace-Architektur.
```

---

### `docs/ai/best-practices.md`

```markdown
# Best Practices — <SIBLING_NAME>

Wird nach ersten Iterationen befüllt.

Bisherige Konventionen:
- Plans first (Meta-Repo `docs/issues/<task-id>/plan.md`)
- Small Diffs
- Pro-Repo-Commits
- Validation vor Commit
```

---

### `docs/ai/decisions.md`

```markdown
# Decisions — <SIBLING_NAME>

Architektonische und konzeptionelle Entscheidungen werden als ADRs unter `../decisions/` gespeichert und hier verlinkt.

(Erste Einträge nach Bedarf.)
```

---

### `docs/ai/known-issues.md`

```markdown
# Known Issues — <SIBLING_NAME>

Keine bekannten Issues im Skeleton-Status.

(TODOs und technische Schulden hier pflegen.)
```

---

### `docs/ai/fixes.md`

```markdown
# Fixes — <SIBLING_NAME>

Keine Fixes im Skeleton-Status.

(Jeder Review-Fix wird hier als Eintrag angelegt: Problem -> Fix -> Status.)
```

---

### `docs/ai/validation.md`

```markdown
# Validation — <SIBLING_NAME>

## Verfügbare Checks

- Workspace-weit: `../<META_REPO_NAME>/scripts/workspace_check.sh` (im Meta-Repo ausführen)
- Repo-lokal: siehe Content-QA-Checkliste unten

## Content-QA-Checkliste

<QA_CHECKLIST>

(Diese Checkliste steht stellvertretend für automatisierte Tests. projektspezifisch ausfüllen.)
```

---

### `docs/ai/changelog.md`

```markdown
# Changelog — <SIBLING_NAME>

Alle nicht-trivialen Änderungen werden hier protokolliert.

## YYYY-MM-DD — Skeleton angelegt (Phase B)

- Repo angelegt / erweitert
- `AGENTS.md`, `docs/ai/`-Baum, `docs/issues/`, `docs/decisions/` erstellt
- `README.md`, `LICENSE`, `.gitignore` angelegt
- Initialer Commit
```

---

### `docs/ai/handoffs/.gitkeep`

Leere Datei.

### `docs/ai/open-work.md`

> Template siehe `references/open-work-template.md`. Diese Datei ist ein
> **reiner Index** der offenen und abgeschlossenen Tasks im Repo.

```markdown
# Open Work — <SIBLING_NAME>

> Index der offenen Tasks. Agenten lesen diese Datei beim Onboarding,
> wählen einen Task, und laden NUR den entsprechenden `docs/issues/<task-id>/`-Ordner.

## Offene Tasks

| Task-ID | Spec | Plan | Priorität | Status | Kurzbeschreibung |
|---|---|---|---|---|---|

## Abgeschlossene Tasks

| Task-ID | Abschluss | Retrospektive | Zusammenfassung |
|---|---|---|---|

## Cleanup-Tasks

- [ ] (triviale Aufgaben ohne eigenen Spec/Plan-Ordner)
```

---

---

## 4. docs/issues/ Structure

Pro Task (Issue) ein eigener Ordner. Der Ordner enthält `spec.md` (Spec),
`plan.md` (Plan), `context/` (relevante Doku-Abschnitte), und nach Abschluss
`retrospective.md` und `explanation.md`. Siehe `references/open-work-template.md`
für den zentralen Index `docs/ai/open-work.md`.

```
docs/issues/
├── <task-id>/
│   ├── spec.md
│   ├── plan.md
│   ├── context/
│   │   └── .gitkeep
│   ├── retrospective.md      (nach Abschluss)
│   └── explanation.md        (nach Abschluss)
└── .gitkeep
```

**Task-ID-Konvention:** `<kurzer-slug>` (Kleinbuchstaben, Wörter mit `-`
getrennt, max 30 Zeichen, kein Datum-Präfix — das Datum steht im Git).
Beispiele: `auth-token-refresh`, `cli-export-command`, `ui-redesign`.

(Hinweis: Specs, Pläne, Explanations und Retrospectives für dieses Sibling
liegen primär im Meta-Repo. Die lokalen `docs/issues/`-Ordner sind für
sibling-interne Tasks. Der zentrale Index `docs/ai/open-work.md` listet
alle offenen Tasks.)

**Migration bestehender Projekte:** Falls das Projekt noch die alte
`docs/superpowers/`-Struktur hat, siehe Migrations-Modus in `SKILL.md` und
`references/migration-template.md`.

---

## 5. docs/decisions/.gitkeep

Leere Datei. Hält ADR-Verzeichnis in Git.

---

## 6. docs/product/ Template (falls applicable)

Für Projekte mit Produkt-/Game-Design-Doku.

### `docs/product/README.md`

```markdown
# Product Doku — <SIBLING_NAME>

Produkt- / Game-Design- / Content-Doku für `<SIBLING_NAME>`.

## Struktur

(Wird nach ersten Iterationen befüllt — z.B. `vision.md`, `mechanics.md`, `content-plan.md`, `style-guide.md`.)

## Lese-Reihenfolge

1. Vision
2. Mechanics / Feature-Liste
3. Content-Plan
4. Style-Guide
```

---

## 7. docs/technical/ Template (falls applicable)

Für Projekte mit technischer Doku (Architektur, APIs, Plattformen etc.).

### `docs/technical/README.md`

```markdown
# Technical Doku — <SIBLING_NAME>

Technische Doku für `<SIBLING_NAME>`.

## Struktur

(Wird nach ersten Iterationen befüllt — z.B. `architecture.md`, `api.md`, `platform-mobile.md`, `sync-system.md`.)

## Lese-Reihenfolge

1. Architecture
2. APIs (falls vorhanden)
3. Plattform-spezifische Doku
```

---

## 8. README.md Template

```markdown
# <SIBLING_NAME>

<SIBLING_ROLE> im <WORKSPACE_NAME>-Workspace.

<WORKSTREAM_PURPOSE>

## Workspace-Layout

```
../<META_REPO_NAME>/     # Meta-Repo
<SIBLING_NAME>/          # dieses Repo
../<NEIGHBOR>/           # Nachbar-Workstream
```

## Tech-Stack

<TOOL_STACK>

## Doku-Links

- AI-Doku: `docs/ai/`
- AI-Agent-Onboarding: `AGENTS.md`
- Workspace-Doku: `../<META_REPO_NAME>/docs/ai/`
- Workspace-Scripts: `../<META_REPO_NAME>/scripts/`

## Lizenz

Siehe `LICENSE`.
```

---

## 9. LICENSE Templates

### MIT License

```text
MIT License

Copyright (c) <YEAR> <COPYRIGHT_HOLDER>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### CC0 1.0 Universal

Hinweis: Den offiziellen Text findest du unter `https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt`. Kurzfassung für die Datei:

```text
Creative Commons Legal Code

CC0 1.0 Universal

(Copyright (c) <YEAR>, <COPYRIGHT_HOLDER>)

Die vollständige CC0 1.0-Lizenz ist unter
https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt
abrufbar. Im Zweifelsfall gilt der offizielle Wortlaut.

Der Urheber hat dieses Werk weltweit in das Gemeingut (Public Domain)
überführt. Soweit gesetzlich möglich, werden alle Urheber- und
verwandten Schutzrechte an diesem Werk ausdrücklich verzichtet.
```

(Für eine streng gültige CC0-Lizenz-Datei unbedingt den offiziellen Volltext kopieren.)

**Copy-Paste-Quelle (offizieller CC0-Volltext):**
```bash
curl -s https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt > LICENSE
```
Oder per Webfetch: https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt

---

## 10. .gitignore Template

```gitignore
# macOS
.DS_Store

# Editor
.vscode/
.idea/

# OS
Thumbs.db

# Logs
*.log

# Temp
tmp/
.cache/

# Build-Artefakte (projektspezifisch ergänzen)
# build/
# dist/
# node_modules/

# Secrets
.env
*.key
secrets.json
```

---

## 11. .gitattributes Template (für Asset-Repos mit Git-LFS)

```gitattributes
# Git LFS — große Binärdateien auslagern
<ASSET_PATTERNS>

# Beispiele (auskommentieren / anpassen):
# *.mp4 filter=lfs diff=lfs merge=lfs -text
# *.mov filter=lfs diff=lfs merge=lfs -text
# *.png filter=lfs diff=lfs merge=lfs -text
# *.psd filter=lfs diff=lfs merge=lfs -text
# *.wav filter=lfs diff=lfs merge=lfs -text
# *.blend filter=lfs diff=lfs merge=lfs -text
# *.glb filter=lfs diff=lfs merge=lfs -text
# *.fbx filter=lfs diff=lfs merge=lfs -text
# *.zip filter=lfs diff=lfs merge=lfs -text
```

Tipp: Vor dem ersten Commit `git lfs install` ausführen, dann `.gitattributes` anlegen und Patterns definieren.

---

## 12. license-tracking.md Template (für Asset-Repos)

Zentrale Lizenz-Tracking-Tabelle für externe Assets, Musik, SFX, Fonts etc.

```markdown
# License Tracking — <SIBLING_NAME>

Dieses Dokument zentral verfolgt die Herkunft und Lizenz aller externen Assets im `<SIBLING_NAME>`-Repo.

## Konvention

- Jedes externe Asset muss hier eingetragen sein.
- Lizenz pro Asset dokumentieren (Quelle, Lizenz-Typ, Erlaubnis-Nachweis).
- Bei kommerzieller Nutzung: nur Assets mit kommerziell-kompatibler Lizenz verwenden.
- Quellen-Vorliebe: öffentliche Domains (CC0), freie Lizenzen (MIT, OFL, ...), gekaufte Lizenzen.

## Tabelle

| Asset | Typ | Quelle | Lizenz | Erlaubnis-Nachweis | Notiz |
|------|-----|--------|--------|--------------------|-------|
| (Beispiel) `bg_music.mp3` | SFX/Musik | https://example.com/track | CC0 | siehe asset-link | Hintergrundmusik |
| (Beispiel) `font_main.ttf` | Font | https://fonts.google.com/... | OFL 1.1 | siehe asset-link | UI-Font |
| | | | | | |

## Kategorien

- **Musik** — `<RELEVANT_PFAD_MUSIK>`
- **SFX** — `<RELEVANT_PFAD_SFX>`
- **Fonts** — `<RELEVANT_PFAD_FONTS>`
- **Bilder / Grafiken** — `<RELEVANT_PFAD_BILDER>`
- **3D-Modelle** — `<RELEVANT_PFAD_3D>`
- **Video-Clips** — `<RELEVANT_PFAD_VIDEO>`
- **Sonstiges** — `<RELEVANT_PFAD_SONSTIGES>`

## Wartung

Dieses Dokument MUSS bei jedem neuen externen Asset aktualisiert werden. Der Orchestrator prüft beim Review-Diff, ob die Tabelle aktuell ist.

Letztes Update: YYYY-MM-DD
```

---

## Anpassungs-Hinweise

- `<CURRENT_STATE>` und `<NEXT_CONCRETE_STEP>` im AGENTS.md müssen nach Abschluss einer Iteration aktualisiert werden, damit der nächste Agent sofort weiß, wo er anknüpfen kann.
- Bei bestehenden Siblings: bestehende `README.md` / `LICENSE` / `.git/` NICHT überschreiben — nur erweitern, falls etwas fehlt.
- Bei Asset-Repos: `.gitattributes` und `license-tracking.md` sind verpflichtend, wenn die Domain binäre Assets einschließt.
- Naming-Collisions dokumentieren, falls `<SIBLING_NAME>` mit `<META_REPO_NAME>/<PFAD>` kollidieren könnte.