---
name: workspace-bootstrap
description: Bootstrap a new multi-repo workspace with meta-repo, sibling repos, OpenCode agent config, full docs/ai trees, workspace validation scripts, and the complete learning feedback loop (plan, review, implement, validate, review-diff, update-docs, retrospect, explain-location). Use this skill whenever the user wants to set up a new project, create a new workspace, bootstrap a repo structure, scaffold a multi-repo setup, or build a project analogous to an existing one. Trigger on phrases like "neues Projekt aufsetzen", "workspace einrichten", "analog zu <projekt>", "multi-repo setup", "scaffold a new project", "create a workspace", "set up a new project like <existing>", "bootstrap a workspace", "neuen Workspace anlegen", "Projekt-Struktur erstellen", "Agent-freundliches Projekt aufsetzen", "migriere auf neue Struktur", "migrate to SDD", "convert docs structure", "struktur migrieren", or any request involving creating a structured project workspace with multiple repos or subprojects. Even if the user doesn't explicitly say "workspace" or "bootstrap", trigger when they describe wanting a new project with multiple subprojects, agent docs, or a structure analogous to an existing project.
---

# Workspace Bootstrap

## What This Skill Does

Sets up a new multi-repo workspace following a proven pattern:
- **Meta-Repo** for workspace coordination (OpenCode config, agents, workspace.yml, validation scripts, workspace-level docs)
- **Sibling-Repos** with own Git for each subproject (AGENTS.md, full docs/ai/ tree, docs/issues/ (issue-zentrierte SDD-Struktur), project-specific docs)
- **Learning Feedback Loop** as the workflow: plan -> review-blindspots -> implement -> validate -> review-diff -> update-docs -> retrospect -> explain-location
- **Context-Window small** by loading only the active subproject's AGENTS.md + docs/ai/, not all repos at once

This pattern keeps agents focused, documentation discoverable, and changes small and reviewable. It has been proven in two reference projects:
- Multi-Repo-Orchestrierung: `wecouple_projekt/wecouple/` (meta-repo + 4 sibling repos)
- Docs-Dichte + Learning Loop: `nak-hopper-game/docs/` (full docs/ai/ tree per subproject)

## When To Use

Trigger whenever the user describes wanting to create a new project/workspace with:
- Multiple subprojects/repos
- Agent-friendly documentation
- A structure analogous to an existing project
- OpenCode agent configuration
- Workspace validation scripts

Common trigger phrases (in German or English):
- "neues Projekt aufsetzen" / "workspace einrichten" / "analog zu <vorbild>"
- "set up a new project" / "create a workspace" / "bootstrap a workspace"
- "multi-repo setup" / "scaffold a new project" / "project structure"

## Interview Phase — Ask Before Building

Before creating anything, interview the user. The skill is fully flexible — it adapts to any project type, not just specific domains. Collect these answers:

### Required Questions
1. **Workspace name** — e.g. "video-blog", "podcast-blog", "my-startup"
2. **Parent directory** — where the workspace lives, e.g. `/Users/noahk/Documents/work/`
3. **Meta-Repo name** — usually same as workspace, or "meta", "workspace", "<name>"
4. **Sibling-Repos** — list of name + purpose for each subproject
5. **Vorbildprojekt(e)** — existing projects to reference for structure (if any)
6. **Tool-Stack** — what tools/tech the workspace is about (e.g. Godot, Flutter/NestJS, DaVinci/OBS, Python/Data, etc.)

### Optional Questions (ask if relevant)
7. **Lizenzen** per sibling — MIT, CC0, proprietary, etc. Default: ask if unsure.
8. **MCP-Server** to activate — ElevenLabs, Meshy, GoPeak, none. Default: none in Phase 1.
9. **Asset-Repo** with large binary files? -> Git-LFS setup needed.
10. **Naming-Collision** risk? — e.g. `scripts/` sibling vs `meta/scripts/`. Document if yes.
11. **Project type (for testing strategy)** — classify the workspace to pick the correct QA-Checkliste. Ask the user which type(s) apply. Supported types (multi-select if the workspace mixes them):
    - `game-godot` (Godot, GDScript, GUT)
    - `game-unity` (Unity, C#, NUnit)
    - `game-unreal` (Unreal, C++/Blueprint, UAT)
    - `video-content` (OBS, DaVinci Resolve, ffmpeg/ffprobe, Reels/YouTube)
    - `web-app` (React/Vue/Svelte/Next, Jest/Vitest/Playwright)
    - `mobile-app` (Flutter, React Native, Swift, Kotlin)
    - `api-backend` (NestJS/Express/FastAPI/Django/Spring, REST/gRPC/GraphQL)
    - `data-science` (Jupyter, pandas, notebooks, nbval)
    - `cli-tool` (Bash/Python/Node/Rust CLI, bats-core, oclif)
    - `docs-content` (Markdown-only, MkDocs/Docusaurus, link-checker)
    - `other` (none of the above — websearch required, see "Testing-Strategy Integration" below)

    If the answer matches a row, the skill uses the matching template from `references/testing-strategy-templates.md` to fill the Content-QA-Checkliste and the subagent test-runner config. If the answer is `other` or doesn't match, run a `websearch` for "<tool-stack> testing strategy <current-year> best practices", summarize the top-3 results, build a custom template following the `other-custom` skeleton in the reference file, and present it to the user for approval before writing `docs/ai/validation.md`.

    If different siblings have different project types (e.g. `assets/` is video-content, `scripts/` is cli-tool), capture a per-sibling project type here so each sibling's `docs/ai/validation.md` gets its own checklist in Phase B.
12. **Security-Risiken** — which risk signals apply to this workspace? This is MANDATORY (the `security-review` subagent is always booted, it is a fixed workflow step). Ask the user which signals apply (multi-select):
    - User authentication, user data, PII
    - Payments, financial data, PCI scope
    - Healthcare, HIPAA, medical data
    - Public-facing (web/mobile, anyone can sign up)
    - Multi-tenant isolation
    - Competitive games, leaderboards, anti-cheat
    - Third-party API integrations
    - Open-source distribution (license compatibility)
    - Children's apps (COPPA)
    - AI/LLM prompts (prompt-injection risk)
    - None of the above (still boot the subagent — universal baseline: gitleaks + semgrep + SCA)

    Based on the project type (from Question 11) AND the selected risk signals, the skill picks the matching security template from `references/security-review-templates.md` and adds the risk-signal-specific add-on checks. If no template matches or the user requests a custom approach: run `websearch` for "<tool-stack> security review checklist <current-year> best practices", summarize top-3 results, build a custom template following the `other-custom` skeleton in the reference file, present to user for approval before writing `docs/ai/security.md`.

13. **Project-specific standards** for the orchestrator prompt — e.g. Music/SFX sources + license-tracking, code conventions, API standards. Anything the orchestrator must enforce.
14. **Skills/MCPs** to activate now vs later (Phase 2).

### Existing-Repo Check
15. Do any siblings already exist with their own `.git/`? If yes: do NOT destroy, only extend. Note their current files (README, LICENSE, etc.) to preserve.

### Pattern Type (fully flexible)
16. **Which pattern?** The skill supports:
    - (a) **Meta-Repo + Siblings** (wecouple/video-blog style) — meta-repo for coordination, siblings with own Git
    - (b) **Monorepo with workspace docs** — single Git repo, but docs/ai/ tree per module
    - (c) **Plugin-Workspace** — meta-repo + plugin repos with shared conventions
    - (d) **Custom** — describe your pattern

    For v1, this skill fully implements pattern (a). Patterns (b)-(d) are extension points — adapt the workflow accordingly.

## Workflow — The Learning Feedback Loop

The workflow follows the same loop proven in nak-hopper-game: plan -> review-blindspots -> implement -> validate -> review-diff -> update-docs -> retrospect -> explain-location. Each step delegates to a subagent.

### Phase A: Meta-Repo Skeleton + Setup Plan

**Goal:** Create ONLY the meta-repo + write the detailed plan. No siblings yet.

1. If vorbild project(s) exist: read their structure (`.opencode/`, `AGENTS.md`, `workspace.yml`, `docs/ai/`, `scripts/`) to understand the pattern. If no vorbild projects exist, use the default pattern from this skill (Meta-Repo + Siblings with full docs/ai/ tree) as the internal reference — the templates in references/ ARE the pattern.
2. Create meta-repo skeleton — see `references/meta-repo-structure.md` for the complete file tree and content templates.
3. Git init + initial commit in meta-repo.
4. Write the setup plan to `meta/docs/issues/<workspace-name>-setup/plan.md` — see `references/plan-template.md`. Task-ID = `<workspace-name>-setup` (kein Datum-Präfix).
   - The plan must cover Phase B (each sibling), Phase C (validation), Phase D (first workflow, not yet executed)
   - The plan must list open questions for the user (from the Interview Phase that weren't answered yet)

### Testing-Strategy Integration

**Goal:** Fill the Content-QA-Checkliste (`<QA_CHECKLIST>` in `docs/ai/validation.md`) and configure the test-runner permissions for the subagents — based on the user's project-type answer (Question 11).

**When:** Phase A, after the meta-repo skeleton is created, before the plan is written. The plan must reference the chosen testing strategy.

**Procedure:**

1. Read `references/testing-strategy-templates.md` — it contains the Decision Tree, the universal test-pyramid reference, and one template per supported project type (game-godot, game-unity, game-unreal, video-content, web-app, mobile-app, api-backend, data-science, cli-tool, docs-content, other-custom).
2. Match the user's project-type answer against the Decision Tree table in that reference file.
3. If a row matches:
   - Copy the "Content-QA-Checkliste" block from the matching section into `docs/ai/validation.md` (replacing `<QA_CHECKLIST>`).
   - Copy the "Subagent instructions" block into `validate-project.md` body (see `references/agent-templates.md`).
   - Copy the "Runner commands" entries into `<PROJECT_SPECIFIC_BASH_ALLOW>` in every subagent that runs tests (`implement-change.md`, `validate-project.md`).
4. If no row matches, or the answer is `other`, or the user explicitly requests a custom approach:
   - Run `websearch` with query: `<tool-stack> testing strategy <current-year> best practices`. Use the livecrawl `fallback` mode.
   - Read the top 3 results.
   - Summarize: which test types apply, which tools are standard, which gotchas exist, which runner commands are needed.
   - Build a custom template following the `other-custom` skeleton in the reference file.
   - Cite the websearch sources in the template.
   - Present the custom template to the user for approval before writing `docs/ai/validation.md`.
5. If different siblings have different project types (per-sibling answer from Question 11):
   - The meta-repo `docs/ai/validation.md` holds the workspace-level baseline (universal checks + the dominant project type).
   - Each sibling gets its own `docs/ai/validation.md` in Phase B with its type-specific checklist.
6. Document the chosen testing strategy in the setup plan (Phase D references it — the `validate-project` subagent runs these checks after every change).

**Why websearch?** Because testing best practices evolve (e.g. Flutter `flutter_driver` was deprecated in March 2026; Pact v4 added gRPC support). A static template in this skill would go stale. The Decision Tree in the reference file covers the common cases; websearch covers the long tail and refreshes the common cases when they drift.

**Why ask the user first?** Because guessing the project type from the Tool-Stack answer is brittle. A workspace might have a Godot game (`game-godot`), a NestJS backend (`api-backend`), and a Flutter mobile app (`mobile-app`) — three different testing strategies, one per sibling. The user knows which siblings exist; the skill doesn't until Phase B.

### Security-Review Integration

**Goal:** Fill `<SECURITY_CHECKLIST>` in `docs/ai/security.md` (new file) and configure the `security-review` subagent (always booted, fixed workflow step) — based on the user's project-type (Question 11) AND risk-signal answers (Question 12).

**When:** Phase A, after the Testing-Strategy Integration, before the plan is written. The plan must reference the chosen security profile.

**Procedure:**

1. Read `references/security-review-templates.md` — it contains the Decision Tree, the universal security baseline (gitleaks + semgrep + SCA + license compliance), a risk rubric (which add-on checks apply to which risk signals), and one template per supported project type.
2. Match the user's project-type answer (from Question 11 — reused for security) against the Decision Tree table.
3. If a row matches:
   - Copy the "Security-Checkliste" block from the matching section into `docs/ai/security.md` (new file, replacing `<SECURITY_CHECKLIST>`).
   - Copy the "Subagent instructions" block into `security-review.md` body (see `references/agent-templates.md`).
   - Copy the "Runner commands" entries into `<PROJECT_SECURITY_BASH_ALLOW>` in `security-review.md`.
   - Add the risk-signal-specific add-on checks from the risk rubric based on the user's Question 12 answers (e.g. BOLA regression tests for "user data", cert pinning tests for "mobile-app + public-facing", anti-cheat checks for "competitive games").
4. If no row matches, or the answer is `other`, or the user explicitly requests a custom approach:
   - Run `websearch` with query: `<tool-stack> security review checklist <current-year> best practices`. Use the livecrawl `fallback` mode.
   - Read the top 3 results.
   - Summarize: which threat categories apply, which tools are standard, which gotchas exist, which scanner commands are needed.
   - Build a custom template following the `other-custom` skeleton in the reference file.
   - Cite the websearch sources in the template.
   - Present the custom template to the user for approval before writing `docs/ai/security.md`.
5. If different siblings have different project types: the meta-repo `docs/ai/security.md` holds the universal baseline + the dominant project type; each sibling gets its own `docs/ai/security.md` in Phase B with its type-specific checklist.
6. Document the chosen security profile in the setup plan (the `security-review` subagent runs after `validate` and before `review-diff` on every feature cycle).
7. The `security-review.md` subagent file is ALWAYS created in `.opencode/agents/` — security review is a fixed workflow step, not optional.

**Why websearch?** Because security best practices and OWASP lists evolve (e.g. OWASP Top 10 2025 added new categories; OWASP API Top 10 2023 is still current but 2026 is in draft; new tool categories like `mobilepkg` for mobile binary scanning emerge). A static template would go stale.

**Why always boot the subagent?** Because the universal baseline (gitleaks + semgrep + SCA) catches the most common, cheapest-to-fix issues for every project type. Skipping the subagent for "non-security-critical" projects means a committed API key reaches production. The project-type-specific add-ons (BOLA tests, MobSF, anti-cheat) scale the depth — the baseline always runs.

**Why a fixed workflow step (not optional)?** Because security findings discovered late in a release cycle cost 10-100x more to fix than findings caught at PR time. Running the `security-review` subagent between `validate` and `review-diff` catches regressions before they reach the diff review, so the reviewer doesn't waste cycles on security issues that the scanner already found.

### Blind-Spot Review

Delegate the plan to a `review-plan-blindspots` subagent. The reviewer checks for:
- `workspace_check.sh` behavior before Phase B (expected FAILs — must be documented as expected)
- `workspace_status.sh` path resolution (no broken paths like `/.../meta/../assets`)
- `check_sibling_only_readme_agents` skeleton-constraint (must be documented as Phase-B-only)
- Missing subagents (e.g. `read-project-docs` — is one needed?)
- Content-QA mechanism (what replaces automated tests for this project type?)
- Naming collisions (document if relevant)
- License decisions (per sibling)
- Git-LFS decisions (if asset-repo)
- Large-file handling
- MCP activation timing

Incorporate all critical/mittlere findings into the plan before presenting to the user.

**Why review before implementing?** Because blind-spot review catches issues that would otherwise surface during validation — saving rework. The 4 critical hints caught in the video-blog setup would have cost 3 extra subagent runs without pre-review.

### User Freigabe

Present the plan + all open questions to the user. Wait for answers. Update the plan with the user's decisions. Do NOT proceed to Phase B without explicit user approval.

### Phase B: Sibling-Repos

**Goal:** Create/extend all sibling repos + update meta-repo.

For each sibling (see `references/sibling-template.md`):
1. If existing: do NOT `git init`, only extend. Preserve existing files (README, LICENSE, .git).
2. If new: `git init`
3. Create `AGENTS.md` from the sibling template (with AI Agent Onboarding, Decisions hint, Naming Collision Note if applicable)
4. Create full `docs/ai/` tree (10 files: README, project-context, architecture, best-practices, decisions, known-issues, fixes, validation, changelog, handoffs/.gitkeep)
5. Create `docs/issues/` (issue-zentrierte SDD-Struktur: pro Task ein Ordner mit spec.md, plan.md, context/. Zentraler Index `docs/ai/open-work.md` siehe `references/open-work-template.md`)
6. Create `docs/decisions/.gitkeep`
7. Create project-specific docs (`docs/product/`, `docs/technical/` — depending on project type)
8. Create `README.md`, `LICENSE` (per user decision), `.gitignore`
9. If asset-repo: `.gitattributes` for Git-LFS, `license-tracking.md` if applicable
10. Git commit per sibling

Then update meta-repo:
- `workspace.yml` with `is_git_repo` check for all siblings
- `workspace_status.sh` path fix (`resolve_path()` with `cd + pwd`, not raw `../`)
- `workspace_check.sh` skeleton-constraint comment + allowed-list for sibling top-level entries
- `.opencode/opencode.json` MCP block (if user approved MCPs)
- `.opencode/agents/orchestrator.md` project-specific standards section
- `AGENTS.md` Setup-vs-Content-Plan clarification + Sibling-Template refinement
- `docs/ai/validation.md` Content-QA-Checkliste (project-specific, replaces test-godot-gut)
- `docs/ai/project-context.md` Phase B completed
- `docs/ai/changelog.md` Phase B entry
- `README.md` siblings marked as existing
- Git commit meta-repo

**Critical: Split Phase B into multiple subagent runs if 4+ siblings.** A single subagent with 120 steps cannot create 4+ repos with 20+ files each. Rule of thumb: max 2 new repos per subagent run. This was learned the hard way in the video-blog setup — two subagent runs returned empty because of context overflow.

### Validate

Run `./scripts/workspace_check.sh` from the meta-repo — must PASS (exit 0). Run `./scripts/workspace_status.sh` — all repos must show exists=yes, git=yes. Check all repos are clean (`git status --short` empty).

Also validate:
- `bash -n scripts/*.sh` — syntax
- `python3 -m json.tool .opencode/opencode.json` — JSON valid
- All repos have `git log --oneline -1` showing a commit

This step is **structure-only** — it does NOT run test-runners. Functional tests run in the next step (`Test`).

### Test

Delegate to the `test-feature` subagent (always available — fixed workflow step, always booted, symmetrical to `security-review`). The subagent reads `docs/ai/validation.md` of the active subproject, runs the universal baseline (lint + typecheck if applicable) and the project-type-specific test-runners, then reports findings.

The subagent:
- Reads `docs/ai/validation.md` and the "Content-QA-Checkliste" section first.
- Runs test-runners in the order: lint / typecheck -> unit tests -> integration tests -> E2E (only if diff is UI/routing-relevant).
- Reports each failure with: test name, file, assertion, expected vs actual. Reports `[skip: <reason>]` for runners that are not installed OR when the diff touches no code (e.g. pure docs / pure config changes) — in that case the whole step returns `[skip: diff touches no code]` without blocking.
- Does NOT fix anything — fixes return to `implement-change`. Does NOT write new tests — missing tests for new functions are reported as `[fail: no tests for new function X]` and `implement-change` is sent back to write them.

Failing tests block the workflow from advancing to `security-review`. The orchestrator must call `implement-change` again with the failure list to fix them, then re-run `test` (only the failing stage — `validate` does not need to re-run unless the fix touched the workspace structure: new files, new subprojects, changed `.opencode/`).

**Why a fixed step (not folded into `Validate`)?** Because structure-validation (`workspace_check.sh`, JSON, bash -n) and functional tests (GUT, ffprobe, Jest, ...) are two different concerns. Folding them into one step made `validate-project` do two things and made the workflow asymmetric to `security-review`. Separating them gives each concern a clear owner and a clear failure path.

**Why always boot?** Because even pure docs changes can break builds (`mkdocs build`) or link-checkers (`lychee`). The subagent decides per-diff whether to skip heavy runners — the workflow itself stays deterministic.

### Security-Review

Delegate to the `security-review` subagent (always available — fixed workflow step, always booted). The subagent reads `docs/ai/security.md` of the active subproject, runs the universal baseline (gitleaks, semgrep, SCA) and the project-type-specific checks, then reports findings.

The subagent:
- Runs scanners in the order: secrets -> SAST -> SCA -> project-type-specific -> DAST (only if diff is auth/routing/input-relevant).
- Reports each finding with: severity, file, line, tool, short description.
- Skips a check with `[skip: <reason>]` if the tool is not installed or the diff scope doesn't justify a slow scan.
- Does NOT fix anything — fixes return to `implement-change`.

Critical findings block the workflow from advancing to `review-diff`. The orchestrator must call `implement-change` again with the finding list to fix them, then re-run `security-review` (only the failing stage — `validate` and `test` do not need to re-run unless the fix changed structure or behavior).

**Why a fixed step?** Because security regressions are 10-100x cheaper to catch at PR time than at release time. The universal baseline (gitleaks + semgrep + SCA) is fast (under 3 minutes) and catches the most common issues. Project-type-specific depth (BOLA review, MobSF, anti-cheat) scales with risk.

### Review-Diff

Delegate to `review-diff` subagent. Check for:
- Missing files (changelog.md, decisions/.gitkeep, etc. — compare against docs/ai/README.md which lists them)
- Broken markdown links (../meta/..., ../../assets/... — verify targets exist)
- Inconsistencies between siblings (AGENTS.md template, docs/ai/ tree completeness)
- License consistency
- workspace_check.sh allowed-list completeness (does it cover all sibling top-level entries?)
- Skeleton-constraint documentation (is it clear this is Phase-B-only?)

Fix all mittlere/kritische findings with another `implement-change` run.

### Update-Docs

Update in meta-repo:
- `docs/ai/project-context.md` — Phase B completed, review-fixes documented
- `docs/ai/changelog.md` — Phase B entry + review-fix entry
- `docs/ai/known-issues.md` — skeleton-state, known TODOs
- `docs/ai/fixes.md` — each review-fix as a problem/fix/status entry

### Retrospect

Create `meta/docs/issues/<workspace-name>-setup/retrospective.md`:
- What was the goal?
- What went well?
- What was surprising / didn't go well?
- Lessons Learned (concrete, not generic)
- What to do differently next time
- Follow-up candidates
- Unsicherheiten / open points
- References to Plan + Explanation

**Why retrospect?** Because each workspace setup reveals project-specific learnings that make the next setup faster. The video-blog setup revealed the "max 2 repos per subagent run" rule and the "workspace_check.sh is the most valuable Phase A output" insight.

### Explain-Location

Create `meta/docs/issues/<workspace-name>-setup/explanation.md`:
- What was changed (summary)
- Workspace layout (tree diagram)
- Where to find each component (meta-repo, siblings, OpenCode config, scripts, docs)
- How to use workspace scripts (commands, expected output)
- How the Learning Feedback Loop works (the 8-step cycle)
- Content-QA-Checkliste (where, how to use)
- Project-specific standards (where documented, how enforced)
- Verifizierte vs. [unverified] Punkte (mark clearly)
- Next steps for the user

**Why explain-location?** Because the user is a beginner in the workspace pattern. They need to understand where things are and how to navigate. This is not optional — it's the closing step of the loop.

## Reference Files

Read these when you need the actual templates:

- `references/meta-repo-structure.md` — Complete meta-repo file tree with content templates for every file. Read this when creating the meta-repo skeleton in Phase A.
- `references/sibling-template.md` — Sibling AGENTS.md template, full docs/ai/ tree, docs/issues/ structure (issue-zentrierte SDD), README/LICENSE/.gitignore templates. Read this when creating sibling repos in Phase B.
- `references/workspace-scripts.md` — workspace_check.sh + workspace_status.sh templates (generic, adaptable to any workspace). Read this when creating the scripts in Phase A.
- `references/agent-templates.md` — 10 agent .md files (orchestrator + 9 subagents) with frontmatter, model assignments, permissions. Read this when creating `.opencode/agents/` in Phase A.
- `references/plan-template.md` — Setup plan structure template. Read this when writing the plan in Phase A.
- `references/open-work-template.md` — Template für `docs/ai/open-work.md` (zentraler Task-Index). Read this when creating the open-work index in Phase A/B.
- `references/testing-strategy-templates.md` — Project-type-specific QA-Checklisten, test-pyramids, tools, runner commands, subagent instructions. Read this in Phase A after the user answers the project-type question (Question 11), to fill `<QA_CHECKLIST>` in `docs/ai/validation.md` and `<PROJECT_SPECIFIC_BASH_ALLOW>` in the subagent templates. Contains a Decision Tree and one template per supported type (game-godot, game-unity, game-unreal, video-content, web-app, mobile-app, api-backend, data-science, cli-tool, docs-content, other-custom). If the project type doesn't match, follow the websearch procedure described in the "Testing-Strategy Integration" section above.
- `references/security-review-templates.md` — Project-type-specific security checklists, scanners, runner commands, subagent instructions, plus a universal baseline (gitleaks + semgrep + SCA + license compliance) and a risk rubric for add-on checks. Read this in Phase A after the user answers the security-risk question (Question 12), to fill `<SECURITY_CHECKLIST>` in `docs/ai/security.md` (new file) and `<PROJECT_SECURITY_BASH_ALLOW>` in the `security-review.md` subagent template. Contains one template per supported type (same types as testing-strategy). If the project type doesn't match or the user requests custom, follow the websearch procedure described in the "Security-Review Integration" section above.
- `references/review-log.md` — Review-Log für den Skill: datierte Einträge mit Anlass, Methode, Fundings, bestätigten Konfigurationen mit Begründung und Quelle (URLs + Zitate). Wird bei Reviews erweitert, nicht bei Feature-Arbeit. Lesen, wenn man nachvollziehen will, warum eine Konfiguration so ist wie sie ist.

## Context-Loading-Rules (Issue-zentrierte SDD-Struktur)

Neue Projekte verwenden eine **issue-zentrierte Docs-Struktur** statt der
flachen `docs/superpowers/`-Struktur. Pro Task (Issue) ein eigener Ordner:

```
docs/issues/<task-id>/
├── spec.md          # Spec (Behavioral Contract + System Constitution)
├── plan.md          # Plan (Actionable Task Map)
├── context/         # Relevante Doku-Abschnitte (Kopien aus docs/ai/)
├── retrospective.md # Nach Abschluss
└── explanation.md   # Nach Abschluss
```

Zentraler Index: `docs/ai/open-work.md` (siehe
`references/open-work-template.md`).

### Onboarding-Phase (jeder Agent)

1. `AGENTS.md` lesen
2. `docs/ai/README.md` lesen (Lese-Reihenfolge)
3. `docs/ai/open-work.md` lesen (welche Tasks sind offen?)
4. `docs/ai/project-context.md` lesen (Projekt-Übersicht)
5. Task wählen (höchste Priorität oder vom Nutzer vorgegeben)

### Task-Bearbeitungs-Phase

6. `docs/issues/<task-id>/spec.md` lesen
7. `docs/issues/<task-id>/plan.md` lesen
8. `docs/issues/<task-id>/context/*.md` lesen (nur relevante Doku-Abschnitte)
9. Spezifische `docs/ai/<file>.md` nur bei Bedarf (z.B. `validation.md`
   für den validate-Step, `security.md` für security-review)

### Was NICHT geladen wird

- Andere `docs/issues/<andere-task-id>/`-Ordner
- Alle Specs/Pläne gleichzeitig
- Alle `docs/ai/`-Dateien zusammen (außer wenn der Task sie explizit braucht)

### Task-ID-Konvention

- Format: `<kurzer-slug>` (Kleinbuchstaben, Wörter mit `-` getrennt, max 30
  Zeichen, kein Datum-Präfix — das Datum steht im Git)
- Beispiele: `godot-017-fix`, `auth-token-refresh`, `video-blog-setup`
- Eindeutig pro Repo (keine Kollisionen)

### `docs/ai/open-work.md` — der zentrale Index

Ein **reiner Index** der offenen und abgeschlossenen Tasks. Enthält NUR
Pfade + 1-Zeilen-Beschreibungen, niemals Spec-Inhalte. Agenten lesen diese
Datei beim Onboarding und wählen einen Task. Größenbegrenzung: ~30-80
Zeilen, <5 KB. Siehe `references/open-work-template.md` für das Template.

### `context/` — Relevante Doku-Abschnitte

Pro Task können relevante Abschnitte aus `docs/ai/`-Dateien als Kopien in
`docs/issues/<task-id>/context/` abgelegt werden. Das verhindert, dass ein
Agent die ganze `docs/ai/best-practices.md` laden muss, wenn er nur den
Performance-Abschnitt braucht. Dateiname: `<source-file>-<section>.md`
(z.B. `best-practices-performance.md`). Wird manuell durch den
`plan-change`-Subagent beim Plan-Schreiben angelegt.

## Migration-Modus: Alt → Neu Struktur

Der Skill kann bestehende Projekte von der alten `docs/superpowers/`-
Struktur (`specs/`, `plans/`, `explanations/`, `retrospectives/`,
`quality-reports/`, `reviews/`) auf die neue `docs/issues/<task-id>/`-
Struktur migrieren.

### Auto-Detection

Der Skill erkennt die alte Struktur, wenn im Ziel-Repo ein
`docs/superpowers/`-Verzeichnis mit mind. einem der Unterordner `specs/`,
`plans/`, `explanations/`, `retrospectives/` existiert. Er bietet dann die
Migration an:

> „Ich habe eine alte `docs/superpowers/`-Struktur erkannt. Soll ich auf
> die neue `docs/issues/<task-id>/`-Struktur migrieren? (Backup wird
> empfohlen)"

**Nur nach Noahs ausdrücklicher Bestätigung** migrieren — niemals
automatisch.

### Migrations-Logik

Siehe `references/migration-template.md` für die vollständige Schritt-für-
Schritt-Anleitung. Zusammenfassung:

1. **Backup:** `docs/superpowers/` → `docs/superpowers.bak-migration/`
2. **`docs/issues/` anlegen**
3. **Task-IDs normalisieren:** Datum-Präfix (`^\d{4}-\d{2}-\d{2}-`)
   entfernen, Typ-Suffix (`-design`, `-retro`, `-location`,
   `-iteration-location`) entfernen → Task-ID = Slug (z.B.
   `acceleration-mps-parallel`)
4. **Dateien zuordnen:** alle Dateien mit derselben Task-ID in einen
   `docs/issues/<task-id>/`-Ordner kopieren (spec.md, plan.md,
   retrospective.md, explanation.md, quality-report.md, review.md)
5. **`docs/ai/open-work.md`** anlegen oder aktualisieren (migrierte Tasks
   als `done` eintragen)
6. **`docs/ai/README.md`** aktualisieren (Verweis auf `open-work.md`,
   Context-Loading-Rules)
7. **Validieren:** neue Struktur existiert, alte Struktur ist Backup,
   keine funktionalen `docs/superpowers`-Referenzen mehr

### Kollisions-Behandlung

Falls 2 alte Dateien nach Normalisierung dieselbe Task-ID ergeben,
bricht der Skill ab und fordert eine manuelle Entscheidung.

### Backup-Strategie

Die alte Struktur wird **umbenannt** (`docs/superpowers.bak-migration/`),
nicht gelöscht. Noah kann das Backup später manuell entfernen, wenn die
Migration erfolgreich war.

## Critical Rules

- Do NOT destroy existing repos' `.git/` — only extend.
- Do NOT create code/content in siblings without an approved plan.
- Do NOT activate MCPs the user didn't approve.
- Do NOT invent project-specific standards — ask the user.
- Split Phase B into multiple subagent runs if 4+ siblings (max ~2 new repos per run).
- Always validate with `workspace_check.sh` at the end — it must PASS.
- **Task-Permission-Namen MUessen mit den echten Subagent-Dateinamen uebereinstimmen.** In `permission.task` der `orchestrator.md` (und jedes Primary-Agenten) sind allow-Regeln mit dem **vollen Subagent-Namen** (Dateiname ohne `.md`, z.B. `plan-change`) oder mit **Wildcard-Patterns** (z.B. `plan-*`) zu notieren. Abgekuerzte Namen wie `plan` matchen via OpenCode-Pattern-Matching NICHT den Subagent `plan-change` → die `*: deny`-Regel gewinnt ("last matching rule wins") → der Orchestrator kann keine Subagents aufrufen, der gesamte Workflow ist gelaehmt. Der Check `check_opencode_agent_task_permissions` in `workspace_check.sh` validiert diese Bedingung automatisch. Siehe `references/workspace-scripts.md`.
- Mark uncertain items as [unverified] in explain-location.
- Date + Topic-Slug must be identical across Plan, Retrospective, Explanation.
- Keep the Context-Window small: only load the active subproject's AGENTS.md + docs/ai/, not all repos.
- **Context-Loading-Rules einhalten:** bei Task-Bearbeitung lade NUR den `docs/issues/<task-id>/`-Ordner, nicht alle Issues oder alle `docs/ai/`-Dateien gleichzeitig.
- **Task-ID-Konvention:** `<kurzer-slug>` ohne Datum-Präfix. Das Datum steht im Git.
- **`docs/ai/open-work.md` aktuell halten:** bei Task-Abschluss (durch `update-docs`) Status auf `done` setzen, bei neuem Task Zeile ergänzen.
- **Migration NUR nach Noah-Freigabe:** der Skill bietet Migration bei Auto-Detection an, migriert aber nur nach ausdrücklicher Bestätigung.
- **Alte Struktur nicht sofort löschen:** bei Migration `docs/superpowers/` in `docs/superpowers.bak-migration/` umbenennen, nicht löschen — Rollback-Möglichkeit.
- **Testing-Strategy MUSS vor Phase B definiert sein.** Bevor Sibling-Repos angelegt werden, muss der Projekttyp (Interview-Frage 11) erfasst und die `docs/ai/validation.md` Content-QA-Checkliste aus `references/testing-strategy-templates.md` gefüllt sein (oder per `websearch` Custom-Template gebaut und vom Nutzer freigegeben). Sonst hat der `test-feature`-Subagent keine Test-Runner-Kommandos in `<PROJECT_SPECIFIC_BASH_ALLOW>` — Tests können nicht laufen, der Workflow ist test-blind. Der `test-feature`-Subagent ist ein fester Workflow-Schritt (symmetrisch zu `security-review`), immer gebootet.
- **Keine erfundenen Test-Ergebnisse.** Wenn ein projekttyp-spezifischer Test-Runner nicht verfügbar ist (Binary fehlt, Skript nicht definiert): `[skip: <reason>]` — niemals erfinden.
- **Security-Profile MUSS vor Phase B definiert sein.** Bevor Sibling-Repos angelegt werden, muss Interview-Frage 12 (Security-Risiken) erfasst und die `docs/ai/security.md` Security-Checkliste aus `references/security-review-templates.md` gefüllt sein (oder per `websearch` Custom-Template gebaut und vom Nutzer freigegeben). Der `security-review`-Subagent wird IMMER gebootet — er ist ein fester Workflow-Schritt, nicht optional.
- **Keine erfundenen Scan-Ergebnisse.** Security-Scanner-Outputs werden wörtlich zitiert (Severity, Datei, Zeile, Tool). Wenn ein Scanner nicht verfügbar ist: `[skip: <reason>]` — niemals erfinden. Kritische Findings blockieren den Workflow bis zum Fix.
- **Keine DAST-Scans gegen Production.** OWASP ZAP / Nuclei / Burp laufen nur gegen Staging — niemals gegen Production-URLs. Der `security-review`-Subagent lehnt Production-URLs als Scan-Ziel ab.

## Lessons Learned aus realen Workspace-Setups

> **Hinweis:** Diese Lessons-Learned-Sektion dokumentiert die alte
> `docs/superpowers/`-Struktur (vor der SDD-Restructure 2026-07-06). Die
> Pfade in dieser Sektion sind historisch und werden nicht mehr vom Skill
> erzeugt. Sie dienen als Referenz für ältere Projekte, die diese Struktur
> noch verwenden.

### video-blog Setup (2026-06-27): Abgekuerzte Task-Permission-Namen

**Symptom:** Nach dem Bootstrap konnte der Orchestrator keine Subagents mehr aufrufen — alle Task-Tool-Aufrufe wurden blockiert. Der Orchestrator-Agent behauptete, OpenCode haette automatisch `*:deny` hinzugefuegt (Issue #33223 / `deriveSubagentSessionPermission`) und forderte aenderungen an der globalen Config `~/.config/opencode/opencode.json`.

**Tatsaechliche Ursache:** In der erzeugten `orchestrator.md` standen abgekuerzte Task-Permission-Namen (`docs`, `inspect`, `plan`, `implement`, `review`, `validate`, `explain`) statt der vollen Subagent-Namen (`update-docs`, `inspect-project`, `plan-change`, `implement-change`, `review-diff`/`review-plan-blindspots`, `validate-project`, `explain-location`). Keine allow-Regel matchte je einen echten Subagent-Namen → `*:deny` gewann.

**These des Orchestrator-Agents:** FALSCH. Es gibt keinen OpenCode-Bug, der auto-`*:deny` hinzufuegt. Die `*:deny`-Regel stand wortwoertlich in der eigenen Agent-Datei. Die offizielle Doku (`opencode.ai/docs/agents#task-permissions`, `opencode.ai/docs/permissions`) bestaetigt: Pattern-Matching ist literal, "last matching rule wins", kein Auto-Deny-Mechanismus.

**Fix:** (a) `orchestrator.md` `task:`-Sektion mit vollen Subagent-Namen als allow-Regeln. (b) Redundante `agent.orchestrator.permission.task` in `opencode.json` entfernt (Agent-Markdown-Datei ist Quelle der Wahrheit). (c) `workspace_check.sh` um `check_opencode_agent_task_permissions()` erweitert, der diese Fehlerklasse zukuenftig automatisch abfaengt — sowohl "nicht gematchter Subagent" als auch "abgekuerzter Name als Fruehwarnung".

**Prevention im Skill:** Das Template `references/agent-templates.md` war bereits korrekt (volle Namen), aber es gab keinen validierenden Check. Der Check ist nun Teil des `workspace-scripts.md`-Templates und der Live `workspace_check.sh`. Zukuenftige Bootcasts werden diese Fehlerklasse automatisch beim `workspace_check.sh`-PASS-Test abfangen.

**Referenzen:**
- Live-Fix-Commit im video-blog: `.opencode/agents/orchestrator.md`, `.opencode/opencode.json`, `scripts/workspace_check.sh`
- OpenCode-Doku: https://opencode.ai/docs/agents#task-permissions, https://opencode.ai/docs/permissions
- Skill-Update: `references/workspace-scripts.md` (Template), `references/agent-templates.md` (Hinweis), diese Sektion.

### Testing + Security Skill-Review (2026-06-28): Best-Practice-Validierung der Subagenten-Architektur

**Anlass:** Nach dem Bau der drei neuen Subagenten (`test-feature`, `security-review`, reduzierter `validate-project`) wurde ein Review gegen externe Best-Practices durchgeführt.

**Methode:** 8 websearches zu Subagent-Design-Best-Practices und CI-Test-Runner-Best-Practices (alle Ergebnisse 2026). Top-3-Quellen pro Thema gelesen, gegen die Skill-Konfiguration abgeglichen.

**Ergebnis:** 4 Fundings (alle gefixt in Commit `dc8ebfb`). 8 Konfigurationen bestätigt als korrekt (kein Fix nötig).

**Bestätigte Konfigurationen (kein Fix nötig):**
1. `edit: deny` für alle drei Subagenten — PADISO, Philipp Schmid, Claude Code guide
2. Test-Runner-Reihenfolge `Lint → Unit → Integration → E2E` — CostOps, Codably, helpmetest, Total Shift Left, khasky
3. Security-Scanner-Reihenfolge `Secrets → SAST → SCA → projekttypspezifisch → DAST` — Protego, ZeonEdge, OneUptime, Stripe Systems
4. Skip-Logik `[skip: diff touches no code]` — khasky "CI lanes", Total Shift Left, CostOps
5. Report-only, keine Test-Schreiberei — PADISO "Read-only subagents, orchestrator-only writes"
6. Permission-Vererbung (kein Subagent hat mehr als der Orchestrator) — Solana Garden "child scopes must be a subset of the parent"
7. Workflow-Reihenfolge `Validate → Test → Security-Review → Review-Diff` — CostOps, Protego, ZeonEdge, Philipp Schmid
8. Pfadkonsistenz — alle Querverweise über alle 6 Skill-Dateien stimmen (grep-verifiziert)

**Vollständige Begründungen, Quellen-Zitate, URLs und Fundings-Tabelle:** siehe `references/review-log.md` — dort sind alle 8 Konfigurationen mit Originalzitat, Quelle (Autor + Titel + Datum + URL) und "Warum relevant für diesen Skill" dokumentiert. Enthält auch einen Quellen-Index aller 20+ abgerufenen Websearch-Ergebnisse (Subagent-Design, CI-Testing, DevSecOps, OWASP-Standards).

