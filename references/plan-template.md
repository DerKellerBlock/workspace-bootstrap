# Setup Plan Template Reference

Struktur-Template für den Workspace-Setup-Plan. Wird in **Phase A** erstellt und liegt im Meta-Repo unter `docs/superpowers/plans/YYYY-MM-DD-<WORKSPACE_NAME>-setup-plan.md`.

Platzhalter:
- `<WORKSPACE_NAME>` — Workspace-Name
- `<VORBILD_PROJEKTE>` — Referenzprojekte
- `<META_REPO_NAME>` — Meta-Repo-Name
- `<SIBLING_X>` — Sibling-Repo-Namen
- `<USER>` — Nutzer/Entscheider

---

## Template

```markdown
# Plan: <WORKSPACE_NAME> Workspace Setup

- **Datum:** YYYY-MM-DD
- **Status:** draft
- **Vorbilder:** <VORBILD_PROJEKTE>
- **Topic-Slug:** YYYY-MM-DD-<WORKSPACE_NAME>-setup
- **Phasen:** A (Meta-Repo) — B (Siblings) — C (Validation) — D (erster Workflow, später)

## 1. Ziel

<Kurze Zielbeschreibung: Was wird aufgesetzt, welche Domain, welche Muster.>

Bezug zu Vorbildern: <VORBILD_PROJEKTE> — welches Muster wird übernommen, was wird angepasst.

## 2. Phase A (bereits durchgeführt) — Meta-Repo Skeleton

<Was wurde in Phase A erstellt:>
- Meta-Repo `<META_REPO_NAME>` angelegt unter `<PARENT_DIR>/<WORKSPACE_NAME>/`
- OpenCode-Config (`.opencode/opencode.json`, `.opencode/agents/*`)
- Workspace-Scripts (`scripts/workspace_check.sh`, `scripts/workspace_status.sh`)
- Doku-Bäume (`docs/ai/`, `docs/superpowers/`, `docs/decisions/`)
- `AGENTS.md`, `README.md`, `workspace.yml`, `.gitignore`
- Initialer Commit im Meta-Repo
- Dieser Plan wurde in Phase A geschrieben

## 3. Phase B — Sibling-Repos einrichten

Für jedes Sibling: Repo anlegen (falls neu) oder erweitern (falls bestehend, `.git/` nicht zerstören), dann `AGENTS.md`, `docs/ai/`-Baum (10 Dateien), `docs/superpowers/`, `docs/decisions/`, ggf. `docs/product/`, `docs/technical/`, `README.md`, `LICENSE` (per User-Entscheid), `.gitignore`, ggf. `.gitattributes` und `license-tracking.md` (Asset-Repo). Pro Repo ein Commit. Danach Meta-Repo-Updates (workspace.yml, Scripts, opencode.json MCP, Orchestrator-Standards, validation.md QA-Checkliste, project-context.md, changelog.md, README.md).

### 3.1 <SIBLING_1> (bestehend erweitern / neu anlegen)

- **Rolle:** <ROLLE_SIBLING_1>
- **Bestehend?:** ja/nein — falls ja: aktuelle Files nicht überschreiben, nur ergänzen.
- **Lizenz:** <LIZENZ_SIBLING_1>
- **Asset-Repo?:** ja/nein — falls ja: `.gitattributes` + `license-tracking.md`.
- **Zu erstellende Dateien:**
  - `AGENTS.md` (Workstream-Fokus, AI Onboarding, Naming-Collision falls relevant)
  - `docs/ai/` (10 Dateien — siehe sibling-template.md)
  - `docs/superpowers/` (specs/, plans/, explanations/, retrospectives/ je .gitkeep)
  - `docs/decisions/.gitkeep`
  - `docs/product/README.md` (falls applicable)
  - `docs/technical/README.md` (falls applicable)
  - `README.md`, `LICENSE`, `.gitignore`
  - ggf. `.gitattributes`, `license-tracking.md`
- **Commit-Message:** `skeleton: <SIBLING_1> setup (Phase B)`

### 3.2 <SIBLING_2> (neu anlegen)

(analog 3.1)

### 3.N ...

### 3.X Meta-Repo-Updates nach Sibling-Erstellung

- `workspace.yml` — `is_git_repo`-Checks für alle Siblings
- `scripts/workspace_status.sh` — `resolve_path()` mit `cd + pwd` (keine rohen `../`-Pfade)
- `scripts/workspace_check.sh` — Skeleton-Constraint-Kommentar, allowed-Liste für alle Sibling-Top-Level-Einträge
- `.opencode/opencode.json` — MCP-Block (falls vom User freigegeben)
- `.opencode/agents/orchestrator.md` — projektspezifische Standards Section
- `AGENTS.md` — Setup-vs-Content-Plan Clarification, Sibling-Template-Verfeinerung
- `docs/ai/validation.md` — Content-QA-Checkliste (projektspezifisch)
- `docs/ai/security.md` — Security-Checkliste + Risiko-Signale (projektspezifisch, neu in Phase A)
- `docs/ai/project-context.md` — Phase B completed
- `docs/ai/changelog.md` — Phase B Eintrag
- `README.md` — Siblings als "exists" markieren
- Commit im Meta-Repo

## 4. Phase C — workspace.yml finalisieren und Scripts

- `workspace_check.sh` muss PASS (exit 0) zeigen
- `workspace_status.sh` zeigt alle Repos mit EXISTS=yes, GIT=yes
- `bash -n scripts/*.sh` OK
- `python3 -m json.tool .opencode/opencode.json` OK
- Skeleton-Constraint `check_sibling_only_readme_agents` als Known-Issue dokumentieren (Phase-B-only)

## 5. Phase D — Erster Workflow (später, nicht in diesem Setup)

Phase D beschreibt den ersten echten Feature-Workflow im Workspace — plan, review-blindspots, implement, validate, review-diff, update-docs, retrospect, explain-location. Phase D wird in einem separaten Plan aufgesetzt, sobald erste Anforderungen konkret sind.

## 6. Risiken und Edge Cases

- **Context-Overflow bei Phase B:** Wenn 4+ Siblings, dann max 2 neue Repos pro Subagent-Durchlauf.
- **Path-Resolution:** Raw `../`-Pfade in `workspace_status.sh` vermeiden — `resolve_path()` nutzen.
- **Skeleton-Constraint:** `check_sibling_only_readme_agents` ist Phase-B-only — muss gelockert werden, sobald Siblings echte Content-Files erhalten.
- **Naming-Collision:** <falls relevant — z.B. `scripts/` Sibling vs. `meta/scripts/`.>
- **Git-LFS:** <falls Asset-Repo — vor erstem Commit `git lfs install`, `.gitattributes` definieren.>
- **Bestehende Siblings:** `.git/` NICHT zerstören, nur erweitern.
- **Licenses:** pro Sibling explizit entscheiden.
- **Phase-A-FAILs:** `workspace_check.sh` zeigt FAIL, solange Siblings noch nicht existieren — das ist in Phase A ERWARTET. In Phase C müssen diese FAILs verschwinden.

## 7. Validierung

- `./scripts/workspace_check.sh` — exit 0 (PASS)
- `./scripts/workspace_status.sh` — alle Repos EXISTS=yes, GIT=yes, DIRTY=no
- `bash -n scripts/*.sh` — OK
- `python3 -m json.tool .opencode/opencode.json` — OK
- `git status --short` pro Repo — leer
- `git log --oneline -1` pro Repo — zeigt Commit

## 8. Dokumentationsbedarf

- `docs/ai/changelog.md` im Meta-Repo: Phase-A-Eintrag, dann Phase-B-Eintrag
- `docs/ai/known-issues.md` im Meta-Repo: Skeleton-Constraint als Known-Issue
- Pro Sibling `docs/ai/changelog.md`: Skeleton-Eintrag
- `docs/ai/project-context.md`: Phase A Status, dann Phase B Status
- Retrospektive unter `docs/superpowers/retrospectives/YYYY-MM-DD-<WORKSPACE_NAME>-setup-retro.md`
- Explanation unter `docs/superpowers/explanations/YYYY-MM-DD-<WORKSPACE_NAME>-setup-location.md`

## 9. Entscheide (beantwortet) / Offene Fragen an <User>

### Bereits beantwortet

- Workspace-Pattern: Meta-Repo + Siblings (analog <VORBILD_PROJEKTE>)
- … <weitere beantwortete Fragen aus Interview-Phase>

### Offene Fragen

- [ ] Sibling-Lizenzen: <SIBLING_1> = ? / <SIBLING_2> = ?
- [ ] MCP-Server aktivieren? (ja/nein — welche?)
- [ ] **Projekttyp** (Interview-Frage 11): Welcher der unterstützten Typen (`game-godot`, `game-unity`, `game-unreal`, `video-content`, `web-app`, `mobile-app`, `api-backend`, `data-science`, `cli-tool`, `docs-content`, `other`) trifft zu? Bei gemischten Siblings: welcher Typ pro Sibling?
- [ ] **Content-QA-Checkliste**: Wurde aus `references/testing-strategy-templates.md` gefüllt (Matching über Decision Tree dort) — oder per `websearch` als Custom-Template gebaut und vom Nutzer freigegeben?
- [ ] **Security-Risiko-Signale** (Interview-Frage 12): Welche Signale treffen zu (user-data, payments, healthcare, public-facing, multi-tenant, competitive-games, third-party-apis, open-source, childrens-apps, ai-llm-prompts, none-of-above)?
- [ ] **Security-Checkliste**: Wurde aus `references/security-review-templates.md` gefüllt (Matching über Projekttyp + Risiko-Signale) — oder per `websearch` als Custom-Template gebaut und vom Nutzer freigegeben?
- [ ] Projektspezifische Standards für Orchestrator (Music/SFX/Quellen, Code-Konventionen, …)?
- [ ] Asset-Repo mit Git-LFS? (falls binäre Assets relevant)
- [ ] Naming-Collision zu beachten? (z.B. `scripts/` vs `meta/scripts/`)
- [ ] Bestehende Siblings, die erhalten bleiben müssen?
- [ ] Skills/MCPs in Phase 2 aktivieren?

## 10. Reihenfolge der Ausführung

1. Phase A abgeschlossen (Meta-Repo + Plan erstellt) — STATUS: erledigt
2. Blind-Spot-Review dieses Plans (Subagent `review-plan-blindspots`) — STATUS: erledigt, Befunde eingearbeitet
3. User-Freigabe einholen (alle offenen Fragen beantworten)
4. Phase B: Siblings anlegen/erweitern — ggf. in mehreren Subagent-Durchläufen (max 2 neue Repos pro Lauf)
5. Meta-Repo-Updates nach Phase B
6. Phase C: Validation (`workspace_check.sh` PASS)
7. Review-Diff (Subagent `review-diff`)
8. Update-Docs (Subagent `update-docs`)
9. Retrospect (Subagent `retrospect-iteration`)
10. Explain-Location (Subagent `explain-location`)

## 11. Blind-Spot-Review-Ergebnisse (eingearbeitet)

<Dokumentation, was der Blind-Spot-Reviewer gefunden hat und wie ins Plan eingearbeitet wurde — z.B.:>

- **kritisch:** `workspace_check.sh` zeigt FAIL in Phase A (fehlende Siblings). Eingearbeitet als Known-Issue (Phase-A-FAILs sind erwartet) — siehe Abschnitt 6.
- **kritisch:** `workspace_status.sh` darf keine rohen `../`-Pfade ausgeben. Eingearbeitet als Constraint in Phase B (3.X) — `resolve_path()` mit `cd + pwd`.
- **mittlere:** `check_sibling_only_readme_agents` Constraint ist Phase-B-only. Eingearbeitet in Abschnitt 6 (Risiken) und Abschnitt 4 (Phase C) — als Known-Issue dokumentieren.
- **mittlere:** Content-QA-Mechanismus muss projektspezifisch definiert sein. Eingearbeitet als offene Frage an <User> in Abschnitt 9 (Projekttyp + websearch-Pflicht bei `other`) + Meta-Repo-Update in Phase B (3.X: `docs/ai/validation.md` wird aus `references/testing-strategy-templates.md` gefüllt, `<PROJECT_SPECIFIC_BASH_ALLOW>` in Subagenten aus der 'Runner commands'-Liste desselben Templates).
- **mittlere:** Security-Profile muss projektspezifisch definiert sein (Interview-Frage 12 + Risiko-Signale). Der `security-review`-Subagent wird IMMER gebootet (fester Workflow-Schritt). `docs/ai/security.md` wird aus `references/security-review-templates.md` gefüllt, `<PROJECT_SECURITY_BASH_ALLOW>` in `security-review.md` aus der 'Runner commands'-Liste desselben Templates. Bei `other` oder Custom: websearch-Pflicht, Nutzer-Freigabe vor Phase B.
- **mittlere:** Maximale Repos pro Subagent-Durchlauf. Eingearbeitet in Abschnitt 6 (Context-Overflow) und Abschnitt 10 (Reihenfolge — ggf. mehrere Durchläufe).
- **minor:** Lizenz-Entscheidungen pro Sibling. Eingearbeitet in Abschnitt 9 (offene Fragen).
```

---

## Hinweise zur Nutzung

- Das Datum in Zeile 1 MUSS identisch mit dem Datum in der späterigen Retrospektive und Explanation sein.
- Der Topic-Slug MUSS identisch sein zwischen Plan, Retrospektive (`YYYY-MM-DD-<WORKSPACE_NAME>-setup-retro.md`) und Explanation (`YYYY-MM-DD-<WORKSPACE_NAME>-setup-location.md`).
- Offene Fragen müssen EXPLIZIT formuliert sein — der User muss sie einzeln beantworten können.
- Nach Blind-Spot-Review: alle `kritisch` / `mittlere` Befunde in Abschnitt 11 dokumentieren, mit Verweis darauf, wo im Plan sie eingearbeitet wurden.
- Nach User-Freigabe: Status von `draft` -> `approved` ändern und Datum der Freigabe notieren.
- Phase D wird in diesem Plan NICHT ausgeführt — dafür wird später ein eigener Plan geschrieben.