# Review-Log — workspace-bootstrap Skill

Dieses Dokument hält Reviews des workspace-bootstrap-Skills gegen externe Best-Practices fest: Anlass, Methode, Fundings, bestätigte Konfigurationen mit Begründung und Quelle. Jeder Eintrag ist datiert und verweist auf den zugehörigen Fix-Commit.


### Testing + Security Skill-Review (2026-06-28): Best-Practice-Validierung der Subagenten-Architektur

**Anlass:** Nach dem Bau der drei neuen Subagenten (`test-feature`, `security-review`, neu reduzierter `validate-project`) wurde ein Review gegen externe Best-Practices durchgeführt. Ziel: sicherstellen, dass die Subagenten-Designs, Workflow-Reihenfolge, Permission-Scopes und Skip-Logik dem aktuellen Stand der Agent-Design- und CI-Testing-Literatur entsprechen.

**Methode:** 8 websearches zu Subagent-Design-Best-Practices und CI-Test-Runner-Best-Practices (alle Ergebnisse 2026). Top-3-Quellen pro Thema gelesen, gegen die Skill-Konfiguration abgeglichen.

**Ergebnis:** 4 Fundings (alle gefixt — siehe Commit `dc8ebfb`). 8 Konfigurationen bestätigt als korrekt (kein Fix nötig). Die 8 bestätigten Konfigurationen sind unten mit Begründung und Quelle dokumentiert.

#### Bestätigte Konfigurationen (kein Fix nötig)

**1. `edit: deny` für alle drei Subagenten (`validate-project`, `test-feature`, `security-review`)**
- **Entscheidung:** Alle drei Subagenten dürfen nur reporten, nicht editieren. Fixes gehen zurück an `implement-change`.
- **Bestätigt durch:** PADISO Blog "Subagent Permission Boundaries: Read-Only vs Write Splits for Safety" (2026-05-08) — "Read-only subagents, orchestrator-only writes. Subagents generate insights and recommendations; the orchestrator enforces governance and executes mutations." Philipp Schmid "How Agents Manage Other Agents: Four Subagents Patterns in 2026" (2026-05-05). Claude Code Subagents Guide (hidekazu-konishi.com, 2026-06-07) — "A research agent with `tools: Read, Grep, Glob` has no Write tool to be denied, so it never silently fails on one. The constraint becomes a non-issue precisely when you have designed for it."
- **URLs:** https://www.padiso.co/blog/subagent-permission-boundaries-read-only-write-splits-safety/ · https://www.philschmid.de/subagent-patterns-2026 · https://hidekazu-konishi.com/entry/claude_code_subagents_and_orchestration_guide.html
- **Warum relevant:** Bestätigt die Trennung zwischen "Reporter"-Subagenten (validate/test/security) und "Writer"-Subagent (implement-change). Keine Rolle überschneidet sich.

**2. Test-Runner-Reihenfolge `Lint → Unit → Integration → E2E` im `test-feature`-Body**
- **Entscheidung:** Die Test-Stages laufen in dieser Reihenfolge, mit Fail-Fast (seit Fix F4 explizit).
- **Bestätigt durch:** CostOps "Fail Fast: Run Cheap CI Checks First" (2026-01-30) — "Order your pipeline by cost-to-failure. The cheapest checks should run first and gate everything downstream." Codably "How to Build a CI/CD Pipeline That Actually Works" (2026-03-08) — "Order your pipeline stages so that the cheapest, fastest checks run first. If the code does not compile, there is no point running the test suite." helpmetest.com "CI/CD Pipeline Testing Guide" (2026-03-12) — Pipeline-Diagramm: Stage 1 Lint+TypeCheck (~30s), Stage 2 Unit Tests (~1m), Stage 4 E2E (~8m). Total Shift Left "Continuous Testing Pipeline" (2026-06-15) — Zeit-Budgets: Unit ≤5min, Integration ≤15min, E2E ≤30min. khasky testing-strategy-playbook-2026 (GitHub, 2026-04-10) — "CI lanes split into fast PR checks and slower merge/nightly checks."
- **URLs:** https://costops.dev/guides/slow-failures-expensive-before-cheap · https://codably.dev/devops/how-to-build-a-ci-cd-pipeline-that-actually-works · https://helpmetest.com/blog/cicd-testing-guide/ · https://totalshiftleft.com/blog/continuous-testing-pipeline-enterprise-guide · https://github.com/khasky/testing-strategy-playbook-2026
- **Warum relevant:** Bestätigt die Reihenfolge und das Fail-Fast-Prinzip im `test-feature`-Body.

**3. Security-Scanner-Reihenfolge `Secrets → SAST → SCA → projekttypspezifisch → DAST` im `security-review`-Body**
- **Entscheidung:** Scanner laufen in dieser Reihenfolge. DAST (teuer, 10–30 min) nur bei auth/routing/input-relevantem Diff.
- **Bestätigt durch:** Protego "DevSecOps: Integrate Security into CI/CD Pipelines 2026" (2026-04-15) — Pipeline-Reihenfolge Gitleaks → Semgrep → Snyk → ZAP. ZeonEdge "CI/CD Pipeline Security Guide" (2026-01-17) — Pipeline-Tabelle: Stage 1 Secrets Scan (30s), Stage 2 SAST (3-10 min), Stage 4 DAST (10-30 min). OneUptime "How to Create Security Testing Integration" (2026-01-30) — "Start with secret scanning and SAST at the PR stage — these have the best effort-to-value ratio. Add SCA and container scanning once the first two are stable. DAST and runtime scanning are the final layers." Stripe Systems "Shifting Security Left in CI/CD" (2026-03-10) — "pre-commit and PR checks must be fast. Move heavyweight scans (full DAST, comprehensive container scanning) to merge gates."
- **URLs:** https://protego.me/blog/devsecops-integrating-security-into-cicd-pipelines-2026 · https://zeonedge.com/blog/cicd-pipeline-security-sast-dast-secrets-scanning-dependency-audit · https://oneuptime.com/blog/post/2026-01-30-security-testing-integration/view · https://www.stripesys.com/blog/shifting-security-left-cicd
- **Warum relevant:** Bestätigt die Scanner-Reihenfolge und die DAST-Skip-Logik (nur bei relevantem Diff).

**4. Skip-Logik `[skip: diff touches no code]` bzw. `[skip: diff not UI-relevant]`**
- **Entscheidung:** `test-feature` läuft immer, entscheidet aber selbst ob Test-Runner laufen oder `[skip]` zurückgibt. E2E-Tests nur bei UI/Routing/Input-Diff.
- **Bestätigt durch:** khasky testing-strategy-playbook-2026 (GitHub, 2026-04-10) — "CI lanes: Fast lane on PR = linting, type checks, unit tests, fastest integration tests, security basics where cheap. Confidence lane on merge = broader integration suite, contract verification, selected E2E tests. Deep lane nightly = full E2E matrix, performance baselines." Total Shift Left (2026-06-15) — "E2E suite should cover no more than 20-30 critical user journeys. Everything else should be validated at lower levels of the pyramid." CostOps (2026-01-30) — "Run all unit tests and critical integration tests on every push. Heavy end-to-end tests and performance tests can run on a scheduled basis or only on merge to the main branch."
- **URLs:** https://github.com/khasky/testing-strategy-playbook-2026 · https://totalshiftleft.com/blog/continuous-testing-pipeline-enterprise-guide · https://costops.dev/guides/slow-failures-expensive-before-cheap
- **Warum relevant:** Bestätigt, dass nicht jeder Test-Typ auf jedem PR/Change läuft. Der Subagent entscheidet per Diff, welche Stages laufen — analog zu CI-Lanes.

**5. Report-only, keine Test-Schreiberei im `test-feature`**
- **Entscheidung:** `test-feature` schreibt keine Tests. Fehlende Tests werden als `[fail: no tests for X]` reportet; `implement-change` muss sie schreiben.
- **Bestätigt durch:** PADISO Blog (2026-05-08) — "Subagents generate insights and recommendations; the orchestrator enforces governance and executes mutations. This creates a clear accountability boundary, caps blast radius, and makes audit readiness straightforward." Philipp Schmid (2026-05-05) — Rollen-Separation in Subagent-Patterns.
- **URLs:** https://www.padiso.co/blog/subagent-permission-boundaries-read-only-write-splits-safety/ · https://www.philschmid.de/subagent-patterns-2026
- **Warum relevant:** Bestätigt die Rollen-Trennung zwischen Tester (reportet) und Implementer (schreibt Code + Tests). Verhindert, dass der Tester seine eigenen Tests schreibt und damit seinen eigenen Qualitäts-Check verwässert.

**6. Permission-Vererbung — kein Subagent hat mehr Permissions als der Orchestrator**
- **Entscheidung:** Jeder Subagent hat nur seine eigenen `<PROJECT_SPECIFIC_BASH_ALLOW>`- bzw. `<PROJECT_SECURITY_BASH_ALLOW>`-Befehle, nie die volle Liste.
- **Bestätigt durch:** Solana Garden "LLM Agent Subagent Delegation Explained" (2026-06-12) — "When subagents spawn, child scopes must be a subset of the parent; a research subagent should not inherit `delete_namespace` because the parent had it for a different phase." Solana Garden "LLM Agent Permission Scoping and Tool Approval Gates Explained" (2026-06-12) — "Shrink subagent scopes relative to parent; never widen silently." nhimg.org "Why do parent agent permissions not safely extend to subagents?" (2026-06-24) — "Treat each subagent as a separate execution principal, not as a continuation of the parent identity."
- **URLs:** https://solana.garden/guides/llm-agent-subagent-delegation-explained/ · https://solana.garden/guides/llm-agent-permission-scoping-tool-approval-gates-explained/ · https://nhimg.org/faq/why-do-parent-agent-permissions-not-safely-extend-to-subagents/
- **Warum relevant:** Bestätigt, dass `test-feature` nur `<PROJECT_SPECIFIC_BASH_ALLOW>` hat, `security-review` nur `<PROJECT_SECURITY_BASH_ALLOW>`, und `validate-project` nur die Struktur-Check-Befehle (`bash -n`, `python3 -m json.tool`, `workspace_check.sh`). Kein Subagent erbt die volle Orchestrator-Liste.

**7. Workflow-Reihenfolge `Validate → Test → Security-Review → Review-Diff`**
- **Entscheidung:** Struktur-Validation zuerst, dann funktionale Tests, dann Security, dann Diff-Review.
- **Bestätigt durch:** CostOps (2026-01-30) — "If the code doesn't even compile, don't waste time running a 20-minute test suite." (Struktur vor Funktion) Protego (2026-04-15) — "Start with secret scanning and SAST at the PR stage — these have the best effort-to-value ratio." (Schnelle Security vor teurer DAST) ZeonEdge "CI/CD Pipeline Design Patterns in 2026" (2026-03-06) — Pipeline-Reihenfolge Build → Lint+Unit → Security-Scan → Integration → E2E. (Review kommt nach Tests) Philipp Schmid (2026-05-05) — Subagent-Pattern 1 (delegation) für Review-only-Subagenten; Review soll erst nach Implementation + Tests laufen.
- **URLs:** https://costops.dev/guides/slow-failures-expensive-before-cheap · https://protego.me/blog/devsecops-integrating-security-into-cicd-pipelines-2026 · https://zeonedge.com/lt/blog/cicd-pipeline-design-patterns-2026-advanced-deployment-strategies · https://www.philschmid.de/subagent-patterns-2026
- **Warum relevant:** Bestätigt, dass `Validate` (Struktur) Vorbedingung für `Test` (funktionierender Code muss syntaktisch ok sein), `Test` Vorbedingung für `Security-Review` (funktionierender Code vor DAST), und `Security-Review` Vorbedingung für `Review-Diff` (Reviewer soll keine Security-Issues finden, die der Scanner schon hat).

**8. Pfadkonsistenz — alle Querverweise auf `test-feature.md`, `security-review.md`, `docs/ai/validation.md`, `docs/ai/security.md` stimmen**
- **Entscheidung:** Kein Fix nötig — alle Querverweise über alle 6 Skill-Dateien (SKILL.md, README.md, references/agent-templates.md, references/meta-repo-structure.md, references/plan-template.md, references/testing-strategy-templates.md, references/security-review-templates.md) sind konsistent.
- **Überprüft durch:** `grep -rln "test-feature" .` und `grep -rln "security-review-templates" .` und `grep -rln "docs/ai/security.md" .` — alle erwarteten Dateien enthalten die Querverweise, keine fehlt, keine verwaist.
- **Warum relevant:** Verhindert, dass der Skill beim Bootstrap eine Datei referenziert, die nicht existiert, oder eine existierende Datei nicht referenziert.

#### Fundings (alle gefixt in Commit `dc8ebfb`)

| ID | Schwere | Finding | Fix |
|---|---|---|---|
| F1 | 🔴 Kritisch | Orchestrator-Body Subagent-Liste kannte `test-feature` und `security-review` nicht (nur im YAML-Frontmatter) | Body-Liste ergänzt |
| F2 | 🟡 Mittel | `validate-project`-description-Feld erwähnte noch "projektspezifische QA-Checks" (veraltet) | Description auf "NUR Struktur-Checks" aktualisiert |
| F3 | 🟡 Mittel | Re-Run-Reihenfolge in SKILL.md war suboptimal ("re-run validate + test" bei Test-Fail) | Korrigiert auf "re-run nur die fehlschlagende Stage" |
| F4 | 🟡 Mittel | `test-feature`-Body Fail-Fast war nicht explizit (Lint-Fail → Unit-Tests trotzdem?) | Pro-Stage "Bei FAIL: stoppe hier" ergänzt |

Siehe Commit `dc8ebfb` für die Diff-Details.

#### Quellen-Index (alle 2026, alle abgerufen am 2026-06-28)

**Subagent-Design-Best-Practices:**
- PADISO Blog — "Subagent Permission Boundaries: Read-Only vs Write Splits for Safety" — https://www.padiso.co/blog/subagent-permission-boundaries-read-only-write-splits-safety/ (2026-05-08)
- Philipp Schmid — "How Agents Manage Other Agents: Four Subagents Patterns in 2026" — https://www.philschmid.de/subagent-patterns-2026 (2026-05-05)
- Claude Code Subagents Guide (hidekazu-konishi.com) — https://hidekazu-konishi.com/entry/claude_code_subagents_and_orchestration_guide.html (2026-06-07)
- Solana Garden — "LLM Agent Subagent Delegation Explained" — https://solana.garden/guides/llm-agent-subagent-delegation-explained/ (2026-06-12)
- Solana Garden — "LLM Agent Permission Scoping and Tool Approval Gates Explained" — https://solana.garden/guides/llm-agent-permission-scoping-tool-approval-gates-explained/ (2026-06-12)
- Auth0 — "Why AI Agents Need Their Own Permission Model" — https://auth0.com/blog/why-ai-agents-need-their-own-permission-model/ (2026-06-01)
- Agent Patterns Catalog — "Delegated Agent Authorization" — https://www.agentpatternscatalog.org/patterns/delegated-agent-authorization/ (2026-05-26)
- nhimg.org — "Why do parent agent permissions not safely extend to subagents?" — https://nhimg.org/faq/why-do-parent-agent-permissions-not-safely-extend-to-subagents/ (2026-06-24)

**CI-Test-Runner-Best-Practices:**
- CostOps — "Fail Fast: Run Cheap CI Checks First" — https://costops.dev/guides/slow-failures-expensive-before-cheap (2026-01-30)
- Codably — "How to Build a CI/CD Pipeline That Actually Works" — https://codably.dev/devops/how-to-build-a-ci-cd-pipeline-that-actually-works (2026-03-08)
- helpmetest.com — "CI/CD Pipeline Testing Guide: Continuous Testing & Quality Gates" — https://helpmetest.com/blog/cicd-testing-guide/ (2026-03-12)
- QASkills.sh — "CI/CD Testing Pipeline with GitHub Actions" — https://qaskills.sh/blog/cicd-testing-pipeline-github-actions (2026-02-17)
- Total Shift Left — "Continuous Testing Pipeline: CI/CD Integration Guide for Enterprises" — https://totalshiftleft.com/blog/continuous-testing-pipeline-enterprise-guide (2026-06-15)
- ZeonEdge — "CI/CD Pipeline Design Patterns in 2026" — https://zeonedge.com/lt/blog/cicd-pipeline-design-patterns-2026-advanced-deployment-strategies (2026-03-06)
- khasky — "testing-strategy-playbook-2026" (GitHub) — https://github.com/khasky/testing-strategy-playbook-2026 (2026-04-10)
- Assrt — "E2E Testing in CI/CD Pipelines: Integration Guide for 2026" — https://assrt.ai/t/e2e-testing-ci-cd-pipelines (2026-04-03)

**DevSecOps / Security-Scanner-Best-Practices:**
- Protego — "DevSecOps: Integrate Security into CI/CD Pipelines 2026" — https://protego.me/blog/devsecops-integrating-security-into-cicd-pipelines-2026 (2026-04-15)
- ZeonEdge — "CI/CD Pipeline Security: SAST, DAST, Secrets Scanning, and Dependency Auditing" — https://zeonedge.com/blog/cicd-pipeline-security-sast-dast-secrets-scanning-dependency-audit (2026-03-25)
- OneUptime — "How to Create Security Testing Integration" — https://oneuptime.com/blog/post/2026-01-30-security-testing-integration/view (2026-01-30)
- Stripe Systems — "Shifting Security Left in CI/CD" — https://www.stripesys.com/blog/shifting-security-left-cicd (2026-03-10)

**OWASP / Security-Standards (in security-review-templates.md referenziert):**
- OWASP Top 10 2025 — https://owasp.org/Top10/2025/0x00%5F2025-Introduction/
- OWASP ASVS 5.0 — https://github.com/owasp/asvs (May 2025)
- OWASP API Security Top 10 2023 — https://owasp.org/www-project-api-security/
- OWASP MASVS 2.1 / MASTG — https://mas.owasp.org/
- OWASP WSTG — https://owasp.org/www-project-web-security-testing-guide/stable/

**Referenzen im Skill selbst:**
- Fix-Commit: `dc8ebfb` — `fix(skill): review findings — orchestrator body, validate desc, re-run order, fail-fast`
- Review-Quellen im Detail: siehe `references/testing-strategy-templates.md` und `references/security-review-templates.md` (jede Projekttyp-Sektion hat ihre eigene "Sources"-Subsektion mit Jahreszahlen)
