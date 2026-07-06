# Meta-Repo Structure Reference

Dieses Dokument enthält den kompletten Dateibaum des Meta-Repos sowie Content-Templates für jede Datei. Es wird in **Phase A** verwendet, um das Meta-Repo-Skeleton zu erstellen.

Platzhalter:
- `<WORKSPACE_NAME>` — Workspace-Name (z.B. `video-blog`)
- `<PARENT_DIR>` — Parent-Verzeichnis (z.B. `/Users/noahk/Documents/work/`)
- `<META_REPO_NAME>` — Meta-Repo-Name (oft gleich wie Workspace)
- `<TOOL_STACK>` — Tool-Stack-Beschreibung
- `<DOMAIN>` — Projektdomain (z.B. `godot`, `video`, `flutter`, `data`)
- `<DOMAIN_RULES>` — projektspezifische Rules (analog `godot-rules.md`)
- `<SIBLING_LIST>` — Komma-getrennte Sibling-Namen
- `<PROJECT_STANDARDS>` — projektspezifische Standards für den Orchestrator
- `<QA_CHECKLIST>` — Content-QA-Checkliste
- `<VORBILD_PROJEKTE>` — Referenzprojekte
- `<MCP_BLOCK>` — MCP-Server-Block (optional)
- `<YEAR>` — Jahr für LICENSE

---

## 1. File Tree

```
<META_REPO_NAME>/
├── .gitignore
├── .opencode/
│   ├── opencode.json
│   └── agents/
│       ├── orchestrator.md
│       ├── inspect-project.md
│       ├── plan-change.md
│       ├── review-plan-blindspots.md
│       ├── implement-change.md
│       ├── validate-project.md
│       ├── test-feature.md
│       ├── security-review.md
│       ├── review-diff.md
│       ├── update-docs.md
│       ├── retrospect-iteration.md
│       └── explain-location.md
│   └── commands/
│       └── workspace-check.md
├── AGENTS.md
├── README.md
├── workspace.yml
├── docs/
│   ├── README.md
│   ├── ai-rules.md
│   ├── <DOMAIN>-rules.md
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
│   │   └── <workspace-name>-setup/
│   │       ├── spec.md              (optional beim Setup)
│   │       ├── plan.md
│   │       └── context/
│   │           └── .gitkeep
│   └── decisions/
│       └── .gitkeep
└── scripts/
    ├── workspace_check.sh
    └── workspace_status.sh
```

---

## 2. File Contents

### `.gitignore`

Standard Meta-Repo gitignore. Wichtig: keine Build-Artefakte im Meta-Repo.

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
```

---

### `.opencode/opencode.json`

Zentrale OpenCode-Konfiguration. Definiert Instructions, Permissions, Model, Subagents und ggf. MCPs.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "AGENTS.md",
    "docs/ai-rules.md",
    "docs/<DOMAIN>-rules.md"
  ],
  "model": "openai/gpt-5.5",
  "permission": {
    "edit": "deny",
    "bash": {
      "allow": [],
      "deny": []
    },
    "externalDirectory": [
      "<PARENT_DIR>/<WORKSPACE_NAME>"
    ]
  },
  "task": {
    "subagents": [
      "inspect-project",
      "plan-change",
      "review-plan-blindspots",
      "implement-change",
      "validate-project",
      "test-feature",
      "security-review",
      "review-diff",
      "update-docs",
      "retrospect-iteration",
      "explain-location"
    ]
  },
  "mcp": <MCP_BLOCK>
}
```

`<MCP_BLOCK>` — Beispiel leer:
```json
{}
```

`<MCP_BLOCK>` — Beispiel mit Servern:
```json
{
  "elevenlabs": {
    "type": "local",
    "command": ["npx", "-y", "@elevenlabs/elevenlabs-mcp"],
    "enabled": false,
    "environment": { "ELEVENLABS_API_KEY": "${ELEVENLABS_API_KEY}" }
  }
}
```

---

### `.opencode/agents/orchestrator.md`

Primärer Orchestrator-Agent. Siehe `agent-templates.md` für das vollständige Template. Wichtig: `mode: primary`, `model: openai/gpt-5.5`, `steps: 120`, `edit: deny`, task-Permissions für alle 9 Subagents.

Der Body enthält die Koordinations-Logik und projektspezifische Standards (`<PROJECT_STANDARDS>` Platzhalter).

---

### `.opencode/agents/*.md` (9 Subagents)

Siehe `references/agent-templates.md` für alle 10 Agent-Templates mit Frontmatter, Modell-Zuordnung und Body.

---

### `.opencode/commands/workspace-check.md`

OpenCode Slash-Command zum schnellen Workspace-Check.

```markdown
---
description: Run workspace validation (workspace_check.sh + workspace_status.sh)
---

Führe `./scripts/workspace_check.sh` aus dem Meta-Repo aus und gib das Ergebnis zurück. Wenn das Skript fehlschlägt, liste alle FAIL-Items auf. Führe danach `./scripts/workspace_status.sh` aus und zeige die Repo-Tabelle.
```

---

### `AGENTS.md`

Workspace-Koordinations-Datei. Wird von allen Agenten im Meta-Repo gelesen. Enthält Workstream-Tabelle, Cross-Coordination, Forbidden Actions, Sibling-Template und AI Agent Onboarding.

```markdown
# AGENTS.md — <WORKSPACE_NAME> Workspace

Dieses Dokument koordiniert die Arbeit im <WORKSPACE_NAME>-Workspace. Es wird von allen OpenCode-Agenten gelesen, die im Meta-Repo arbeiten.

## Workspace-Layout

| Repo | Rolle | Status |
|------|-------|--------|
| `<META_REPO_NAME>` | Meta-Repo — OpenCode-Config, Agents, Scripts, Workspace-Docs | exists |
| `<SIBLING_1>` | <ROLLE_SIBLING_1> | exists / planned |
| `<SIBLING_2>` | <ROLLE_SIBLING_2> | exists / planned |
... 

## Workstreams

<WORKSTREAM_PURPOSE_TABLE>

Beispiel-Tabelle (anpassen an Workspace):

| Workstream | Repository | Primary Focus | Key Docs |
|------------|-----------|---------------|----------|
| Meta / Docs | `<META_REPO_NAME>/` | Workspace rules, documentation, plans, validation, OpenCode config | `docs/README.md`, `docs/ai-rules.md` |
| `<SIBLING_1>` | `<SIBLING_1>/` | `<SIBLING_1_PURPOSE>` | `<SIBLING_1>/AGENTS.md` |
| `<SIBLING_2>` | `<SIBLING_2>/` | `<SIBLING_2_PURPOSE>` | `<SIBLING_2>/AGENTS.md` |
| ... | ... | ... | ... |

## Cross-Coordination

- Jedes Sibling-Repo hat ein eigenes `AGENTS.md` mit seinem Workstream-Fokus.
- Der Orchestrator im Meta-Repo delegiert an Subagents, die jeweils in einem Sibling arbeiten.
- **Context-Window klein halten:** Nur das aktive Sibling's AGENTS.md + docs/ai/ laden, nicht alle Repos gleichzeitig.
- Cross-Sibling-Änderungen: im Meta-Repo koordinieren, nicht ad-hoc in beiden Repos gleichzeitig.

## Forbidden Actions

- Keine Code-/Content-Erstellung in Siblings ohne approved Plan (`docs/issues/<task-id>/plan.md`).
- Keine Zerstörung existierender `.git/`-Verzeichnisse in Siblings.
- Keine MCP-Aktivierung ohne User-Freigabe.
- Keine Änderungen an `.opencode/`-Struktur ohne Meta-Repo-Commit.
- Keine Commits in Siblings, deren `workspace_check.sh` FAIL zeigt.

## Sibling-Template

Neue Sibling-Repos folgen dem Template in `references/sibling-template.md` (des workspace-bootstrap Skills) bzw. dem etablierten Muster existierender Siblings. Mindestbestandteile:

- `AGENTS.md` mit AI Agent Onboarding, Workstream-Fokus, Decisions-Hinweis
- `docs/ai/` Baum (10 Dateien: README, project-context, architecture, best-practices, decisions, known-issues, fixes, validation, changelog, handoffs/)
- `docs/issues/` (pro Task ein Ordner mit spec.md, plan.md, context/, retrospective.md, explanation.md)
- `docs/decisions/`
- `README.md`, `LICENSE` (per User-Entscheidung), `.gitignore`
- Bei Asset-Repos: `.gitattributes` für Git-LFS, `license-tracking.md`

## Issues-Struktur (Spec-Driven Development)

Specs und Plaene liegen im Meta-Repo unter `docs/issues/<task-id>/`. Pro
Task ein Ordner mit `spec.md` (Spec), `plan.md` (Plan), `context/`
(relevante Doku-Abschnitte), `retrospective.md` (nach Abschluss) und
`explanation.md` (nach Abschluss).

Der zentrale Index `docs/ai/open-work.md` listet alle offenen Tasks (siehe
`references/open-work-template.md`).

**Task-ID-Konvention:** `<kurzer-slug>` (Kleinbuchstaben, Wörter mit `-`
getrennt, max 30 Zeichen, kein Datum-Präfix — das Datum steht im Git).
Beispiele: `video-blog-setup`, `auth-token-refresh`, `ui-redesign`.

**Context-Loading-Rules:** Agenten laden beim Onboarding `open-work.md`,
wählen einen Task, und laden NUR den `docs/issues/<task-id>/`-Ordner — nicht
alle Issues oder alle `docs/ai/`-Dateien gleichzeitig.

**Migration bestehender Projekte:** Falls das Projekt noch die alte
`docs/superpowers/`-Struktur hat, siehe Migrations-Modus in `SKILL.md` und
`references/migration-template.md`.

## AI Agent Onboarding

Neue Agenten im Workspace lesen zuerst:
1. `AGENTS.md` (diese Datei)
2. `docs/ai-rules.md`
3. `docs/<DOMAIN>-rules.md`
4. `docs/ai/open-work.md` (welche Tasks sind offen? Task wählen)
5. `docs/ai/project-context.md`
6. Das `AGENTS.md` des aktiven Siblings (bei Sibling-Arbeit)
7. Den ausgewählten Task-Ordner `docs/issues/<task-id>/` (nur diesen,
   nicht alle Issues)

Erst danach darf der Agent Änderungen planen oder ausführen.

## Setup-vs-Content-Plan Clarification

- **Setup-Pläne** (wie der Workspace-Setup-Plan) legen Struktur an — sie erstellen Repos, Doku-Bäume, Scripts, Config.
- **Content-Pläne** (für eigentliche Features/Epics) entstehen erst NACH Setup. Sie folgen dem gleichen Plan-Template, aber ihr Scope ist das jeweilige Sibling.
- Während des Setups gilt: `check_sibling_only_readme_agents` constraint — Siblings dürfen nur README/AGENTS/docs enthalten, noch keinen echten Content.
```

---

### `README.md`

Workspace-Root-README. Gibt Überblick über Layout und Tech-Stack.

```markdown
# <WORKSPACE_NAME>

<WORKSPACE_DESCRIPTION>

## Workspace-Layout

```
<PARENT_DIR>/<WORKSPACE_NAME>/
├── <META_REPO_NAME>/     # Meta-Repo — OpenCode, Agents, Scripts, Workspace-Docs
├── <SIBLING_1>/          # <ROLLE_SIBLING_1>
├── <SIBLING_2>/          # <ROLLE_SIBLING_2>
...
```

## Tech-Stack

<TOOL_STACK>

## Doku-Links

- Meta-Repo-Doku: `<META_REPO_NAME>/docs/ai/`
- AI-Regeln: `<META_REPO_NAME>/docs/ai-rules.md`
- Projektspezifische Regeln: `<META_REPO_NAME>/docs/<DOMAIN>-rules.md`
- Sibling-spezifische Doku: jeweiliges `<SIBLING>/docs/ai/`

## Workspace-Scripts

- `./scripts/workspace_check.sh` — Validierung des Workspace-Zustands
- `./scripts/workspace_status.sh` — Status-Tabelle aller Repos

## Lizenzen

Siehe jeweiliges `<SIBLING>/LICENSE`.

## Setup

Siehe `<META_REPO_NAME>/docs/issues/<workspace-name>-setup/plan.md`.
```

---

### `workspace.yml`

Manifest aller Repos. Wird von `workspace_check.sh` und `workspace_status.sh` geparst.

```yaml
# workspace.yml — Manifest aller Repos im <WORKSPACE_NAME>-Workspace
# Wird von scripts/workspace_check.sh und workspace_status.sh geparst.

workspace:
  name: <WORKSPACE_NAME>
  version: "0.1.0-skeleton"
  parent_dir: ".."

repos:
  - name: <META_REPO_NAME>
    path: "../<META_REPO_NAME>"
    role: meta
    description: "Workspace-Meta-Repo: Doku, Agentenregeln, OpenCode-Config, Workspace-Manifest, Scripts"
    checks:
      - path_exists
      - is_git_repo
      - has_readme
      - has_workspace_yml

  - name: <SIBLING_1>
    path: "../<SIBLING_1>"
    role: <SIBLING_1_ROLE>
    description: "<SIBLING_1_DESCRIPTION>"
    checks:
      - path_exists
      - is_git_repo
      - has_readme
      - has_agents_md

  - name: <SIBLING_2>
    path: "../<SIBLING_2>"
    role: <SIBLING_2_ROLE>
    description: "<SIBLING_2_DESCRIPTION>"
    checks:
      - path_exists
      - is_git_repo
      - has_readme
      - has_agents_md

  # ... weitere Siblings nach dem gleichen Muster
```

**Checks-Legende:**
- `path_exists` — der Pfad existiert
- `is_git_repo` — Verzeichnis ist ein Git-Repo (`<PATH>/.git/` vorhanden)
- `has_readme` — `<PATH>/README.md` vorhanden
- `has_agents_md` — `<PATH>/AGENTS.md` vorhanden
- `has_workspace_yml` — `<PATH>/workspace.yml` vorhanden (nur Meta-Repo)

---

### `docs/ai-rules.md`

Generelle AI-Regeln, projektunabhängig. Inhalt: Scope Guards, Superpowers Rules, File-Change Rules, Documentation Rules, Validation Rules, Prohibited Actions.

```markdown
# AI Rules — <WORKSPACE_NAME> Workspace

## Scope Guards

- Dieser Workspace besteht aus mehreren Repos. Jeder Agent lädt nur die Doku des Repos, in dem er arbeitet.
- Der Meta-Repo-Orchestrator koordiniert. Subagents arbeiten in genau einem Sibling.
- Cross-Sibling-Änderungen: über den Orchestrator planen, nicht ad-hoc verteilen.

## Superpowers Rules

- **Plans first:** Keine Code- oder Content-Erstellung ohne approved Plan unter `docs/issues/<task-id>/plan.md`.
- **Blind-Spot Review:** Jeder Plan wird vor Umsetzung von `review-plan-blindspots` geprüft.
- **Small Diffs:** Subagents halten Diffs klein und reviewable.
- **Retrospect:** Nach jeder Iteration wird retro-spektiert unter `docs/issues/<task-id>/retrospective.md`.
- **Explain-Location:** Am Ende einer Iteration wird eine Explanation-Datei geschrieben.

## File-Change Rules

- Keine `.git/`-Zerstörung in existierenden Repos.
- Keine Änderungen an unrelated Files.
- Existierende Node-Names, Signale, Properties, Ressourcen-Wege bleiben erhalten (projektspezifisch).
- Commits erfolgen pro Repo, nicht workspace-übergreifend in einem Commit.

## Documentation Rules

- Jede nicht-triviale Änderung aktualisiert `docs/ai/changelog.md` im jeweiligen Repo.
- Entscheidungen werden in `docs/decisions/` (ADR-style) dokumentiert und in `docs/ai/decisions.md` verlinkt.
- Review-Fixes werden in `docs/ai/fixes.md` eingetragen.
- Known-Issues werden in `docs/ai/known-issues.md` gepflegt.

## Validation Rules

- Nach jeder Änderung läuft `workspace_check.sh` (Meta-Repo) — muss PASS (Struktur-Validierung, `validate-project`-Subagent).
- Projektspezifische QA-Checks siehe `docs/ai/validation.md` (funktionale Tests, `test-feature`-Subagent — läuft nach `validate`, vor `security-review`).
- Projektspezifische Security-Checks siehe `docs/ai/security.md` (`security-review`-Subagent).
- Kein Commit, wenn Validation FAIL.
- Kein Workflow-Übergang zu `security-review`, solange `test-feature` FAIL hat.
- Kein Workflow-Übergang zu `review-diff`, solange `security-review` kritische Findings hat.

## Prohibited Actions

- Keine erfundenen Testergebnisse.
- Keine erfundenen Security-Scan-Ergebnisse.
- Keine DAST-Scans gegen Production-URLs (nur Staging).
- Keine Aktivierung ungeprüfter MCPs.
- Keine Änderungen an `.opencode/` ohne Meta-Repo-Commit.
- Keine Groß-Refactors ohne Plan.
- Keine Secrets committen.
```

---

### `docs/<DOMAIN>-rules.md`

Projektspezifische Regeln, analog `godot-rules.md` im nak-hopper-game. Domain-spezifisch ausfüllen.

```markdown
# <DOMAIN> Rules — <WORKSPACE_NAME>

<DOMAIN_RULES>

Diese Datei ist projektspezifisch und wird zu Setup-Zeiten mit dem Nutzer abgestimmt. Der Orchestrator referenziert sie in seinen Standards.
```

---

### `docs/README.md`

Workspace-Level-Doku-Index. Lese-Reihenfolge für AI-Agenten und Menschen.

```markdown
# <WORKSPACE_NAME> Doku

## Übersicht

Dieses Verzeichnis enthält die Workspace-Level-Doku des Meta-Repos. Sibling-spezifische Doku liegt im jeweiligem Repo unter `docs/ai/`.

## Struktur

- `ai-rules.md` — Generelle AI-Regeln
- `<DOMAIN>-rules.md` — Projektspezifische Regeln
- `ai/` — AI-Doku (project-context, architecture, decisions, ...)
- `issues/` — Issue-zentrierte SDD-Struktur (pro Task ein Ordner mit spec.md, plan.md, context/)
- `decisions/` — ADRs (Architectural Decision Records)

## Subprojekte

| Repo | Rolle | Pfad | Doku |
|------|-------|------|------|
| `<META_REPO_NAME>` | Meta | `.` | `docs/ai/` |
| `<SIBLING_1>` | <ROLLE> | `../<SIBLING_1>` | `../<SIBLING_1>/docs/ai/` |
... 

## Lese-Reihenfolge für AI-Agenten

1. `ai-rules.md` — generelle Regeln
2. `<DOMAIN>-rules.md` — projektspezifische Regeln
3. `ai/project-context.md`, `ai/architecture.md`, `ai/validation.md` — aktueller Stand
4. Bei Feature-Arbeit: relevante `docs/issues/<task-id>/plan.md` bzw. `docs/issues/<task-id>/spec.md`
5. Bei unklarem Kontext: `ai/decisions.md` und `decisions/`-ADRs
```

---

### `docs/ai/README.md`

AI-Doku-Übersicht im Meta-Repo.

```markdown
# AI Doku — <WORKSPACE_NAME> Meta-Repo

Strukturierte Doku für AI-Agenten, die im Meta-Repo arbeiten.

## Dateien

- `project-context.md` — Workspace-Überblick, Status, Tech-Stack
- `architecture.md` — Workspace-Architektur
- `best-practices.md` — Konventionen
- `decisions.md` — Entscheidungen (Link zu `../decisions/`)
- `known-issues.md` — Bekannte Issues
- `fixes.md` — Abgeschlossene Fixes
- `validation.md` — Verfügbare Checks
- `changelog.md` — Änderungsprotokoll
- `handoffs/` — Handoff-Doku für Folgesessions

## Lese-Reihenfolge

1. `project-context.md`
2. `architecture.md`
3. `validation.md`
4. Bei Feature-Arbeit: relevante Spec / Plan unter `docs/issues/<task-id>/`
```

---

### `docs/ai/project-context.md`

```markdown
# Project Context — <WORKSPACE_NAME>

## Status

- **Phase:** Skeleton (nach Phase A) / Phase B abgeschlossen (nach Sibling-Setup)
- **Datum:** YYYY-MM-DD

## Workspace-Überblick

<WORKSPACE_NAME> ist ein Workspace mit folgenden Repos:
- Meta-Repo: `<META_REPO_NAME>` — OpenCode-Config, Agents, Scripts, Workspace-Docs
- Sibling-Repos: <SIBLING_LIST>

## Setup-Analog

Dieser Workspace folgt dem Muster von:
<VORBILD_PROJEKTE>

## Nächste Schritte

1. Phase B: Sibling-Repos anlegen/erweitern
2. Phase C: Validation finalisieren
3. Phase D: Erster echter Feature-Workflow

## Tech-Stack

<TOOL_STACK>
```

---

### `docs/ai/architecture.md`

```markdown
# Architecture — <WORKSPACE_NAME>

## Workspace-Architektur

- **Meta-Repo** (`<META_REPO_NAME>`): OpenCode-Config (`.opencode/`), Agents, Workspace-Scripts, Workspace-Level-Docs.
- **Sibling-Repos**: jeweils eigenes Git, eigene `AGENTS.md`, voller `docs/ai/`-Baum, `docs/issues/`, projektspezifische Doku.
- **Koordination**: Orchestrator im Meta-Repo delegiert an Subagents. Jeder Subagent arbeitet in genau einem Sibling.
- **Context-Window-Management**: nur aktives Sibling's `AGENTS.md` + `docs/ai/` laden.

## Tech-Stack

<TOOL_STACK>

## Scripts

- `scripts/workspace_check.sh` — Workspace-Validierung (Parse `workspace.yml`, prüfe Repos, JSON-Validierung, bash-Syntax-Check)
- `scripts/workspace_status.sh` — Status-Tabelle aller Repos (NAME, ROLE, PATH, EXISTS, GIT, BRANCH, DIRTY)
```

---

### `docs/ai/best-practices.md`

```markdown
# Best Practices — <WORKSPACE_NAME>

Wird nach ersten Iterationen befüllt.

Bisherige Konventionen:
- Plans first (`docs/issues/<task-id>/plan.md`)
- Small Diffs
- Pro-Repo-Commits
- Validation vor Commit
```

---

### `docs/ai/decisions.md`

```markdown
# Decisions — <WORKSPACE_NAME>

Entscheidungen werden als ADRs unter `docs/decisions/` gespeichert und hier verlinkt.

## Erste Entscheidung

- **ADR-001**: Workspace-Pattern gewählt — Meta-Repo + Sibling-Repos (analog wecouple/video-blog). Begründung: kleine Context-Window pro Agent, saubere Trennung, reviewbare Diffs.
```

---

### `docs/ai/known-issues.md`

```markdown
# Known Issues — <WORKSPACE_NAME>

Keine bekannten Issues im Skeleton-Status.

(TODOs und technische Schulden hier pflegen.)
```

---

### `docs/ai/fixes.md`

```markdown
# Fixes — <WORKSPACE_NAME>

Keine Fixes im Skeleton-Status.

(Jeder Review-Fix wird hier als Eintrag angelegt: Problem -> Fix -> Status.)
```

---

### `docs/ai/validation.md`

```markdown
# Validation — <WORKSPACE_NAME>

## Verfügbare Checks

- `./scripts/workspace_check.sh` (Meta-Repo) — Workspace-Zustand-Validierung (exit 0 = PASS)
- `./scripts/workspace_status.sh` (Meta-Repo) — Status-Tabelle
- `bash -n scripts/*.sh` — Syntax-Check der Scripts
- `python3 -m json.tool .opencode/opencode.json` — JSON-Validierung
- `git status --short` pro Repo — Clean-State-Check

## Content-QA-Checkliste

<QA_CHECKLIST>

(Diese Checkliste wird in Phase A aus `references/testing-strategy-templates.md` des workspace-bootstrap-Skills gefüllt — basierend auf dem Projekttyp, den der Nutzer in Interview-Frage 11 gewählt hat. Wenn der Projekttyp nicht in der Decision Tree dort steht: wird per `websearch` ein Custom-Template gebaut und vom Nutzer freigegeben. Siehe "Testing-Strategy Integration" in `SKILL.md`.)

## Projekttyp

<PROJECT_TYPE>

(Ein Wert aus: `game-godot`, `game-unity`, `game-unreal`, `video-content`, `web-app`, `mobile-app`, `api-backend`, `data-science`, `cli-tool`, `docs-content`, `other-custom`. Bei gemischten Siblings: hier steht der workspace-level Baseline-Typ; jedes Sibling hat seinen eigenen Typ im eigenen `docs/ai/validation.md`.)

## Test-Runner-Kommandos (für Subagents)

Die `<PROJECT_SPECIFIC_BASH_ALLOW>`-Regeln in den Subagent-Dateien (`implement-change.md`, `validate-project.md`) werden mit den "Runner commands" aus dem passenden Projekttyp-Template in `references/testing-strategy-templates.md` gefüllt.
```

---

### `docs/ai/security.md`

Security-Checkliste für den Workspace — wird in Phase A aus `references/security-review-templates.md` des workspace-bootstrap-Skills gefüllt, basierend auf dem Projekttyp (Interview-Frage 11) UND den Security-Risiko-Signalen (Interview-Frage 12). Der `security-review`-Subagent wird IMMER gebootet (fester Workflow-Schritt).

```markdown
# Security — <WORKSPACE_NAME>

## Universal Baseline (immer aktiv, ungeachtet des Projekttyps)

- [ ] `gitleaks detect` — keine committed Secrets (AWS/Stripe/API tokens/private keys).
- [ ] `semgrep ci --config p/owasp-top-ten --config p/security-audit --error` — SAST clean.
- [ ] `snyk test --severity-threshold=high --fail-on=upgradable` ODER `trivy fs --severity HIGH,CRITICAL .` — SCA clean auf fixable high/critical CVEs.
- [ ] Lizenz-Compliance: alle Dependencies nutzen freigegebene Lizenzen.

## Projekttyp

<PROJECT_TYPE>

(Siehe `docs/ai/validation.md` für denselben Wert — Security-Profile und Testing-Strategy nutzen die gleiche Projekttyp-Klassifikation.)

## Risiko-Signale (aus Interview-Frage 12)

<RISK_SIGNALS>

(Mögliche Werte: user-data, payments, healthcare, public-facing, multi-tenant, competitive-games, third-party-apis, open-source, childrens-apps, ai-llm-prompts, none-of-above. Jedes Signal aktiviert Zusatz-Checks aus der Risk-Rubric in `references/security-review-templates.md`.)

## Security-Checkliste

<SECURITY_CHECKLIST>

(Diese Checkliste wird aus `references/security-review-templates.md` gefüllt — basierend auf dem Projekttyp + Risiko-Signalen. Bei `other` oder Custom: per `websearch` Custom-Template gebaut und vom Nutzer freigegeben. Siehe "Security-Review Integration" in `SKILL.md`.)

## Scanner-Kommandos (für den `security-review`-Subagent)

Die `<PROJECT_SECURITY_BASH_ALLOW>`-Regeln in `security-review.md` werden mit den "Runner commands" aus dem passenden Projekttyp-Template in `references/security-review-templates.md` gefüllt.
```

---

### `docs/ai/changelog.md`

```markdown
# Changelog — <WORKSPACE_NAME>

Alle nicht-trivialen Änderungen im Meta-Repo werden hier protokolliert.

## YYYY-MM-DD — Phase A: Meta-Repo Skeleton

- Meta-Repo angelegt (`<META_REPO_NAME>/`)
- OpenCode-Config (`.opencode/opencode.json`, `.opencode/agents/`)
- Workspace-Scripts (`scripts/workspace_check.sh`, `workspace_status.sh`)
- Doku-Bäume (`docs/ai/`, `docs/issues/`, `docs/decisions/`)
- Setup-Plan geschrieben (`docs/issues/<workspace-name>-setup/plan.md`)
- Initialer Commit im Meta-Repo
```

---

### `docs/ai/handoffs/.gitkeep`

Leere Datei, hält das Verzeichnis in Git.

---

### `docs/issues/.gitkeep` und `docs/issues/<workspace-name>-setup/`

Pro Task ein Ordner: `docs/issues/<task-id>/` mit `spec.md`, `plan.md`,
`context/`, und nach Abschluss `retrospective.md` + `explanation.md`.
Erster Task beim Setup: `<workspace-name>-setup` mit `plan.md` (siehe
`references/plan-template.md`).

```
docs/issues/
├── .gitkeep
└── <workspace-name>-setup/
    ├── spec.md              (optional beim Setup)
    ├── plan.md              (siehe references/plan-template.md)
    └── context/
        └── .gitkeep
```

Zentraler Index: `docs/ai/open-work.md` (siehe
`references/open-work-template.md`).

---

### `docs/decisions/.gitkeep`

Leere Datei.

---

### `scripts/workspace_check.sh`

Siehe `references/workspace-scripts.md`.

---

### `scripts/workspace_status.sh`

Siehe `references/workspace-scripts.md`.