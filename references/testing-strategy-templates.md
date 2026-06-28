# Testing-Strategy-Templates (project-type-specific)

This reference holds the default QA-checklists, test-pyramids, tools and subagent-instructions per project type. The bootstrap-skill uses this to fill `<QA_CHECKLIST>` in `docs/ai/validation.md` and to configure the `validate-project` and `implement-change` subagents.

**Read this file in Phase A** (after the user answers the project-type question) to:
1. Pick the matching template (or websearch for a new one if no match).
2. Fill `docs/ai/validation.md` Content-QA-Checkliste with the template.
3. Fill `<PROJECT_SPECIFIC_BASH_ALLOW>` in `agent-templates.md` with the listed test-runner commands.

## Decision Tree — which project type?

Read the user's Tool-Stack answer (Question 6) and match against the table. If multiple apply, pick the dominant one (the one with the most subprojects) and note the others as "secondary types" — combine their checklists.

| Project type | Signals in Tool-Stack answer | Template section |
|---|---|---|
| `game-godot` | Godot, GDScript, GUT, .tscn, scene tree | [#game-godot](#game-godot) |
| `game-unity` | Unity, C#, NUnit, PlayMode, EditMode | [#game-unity](#game-unity) |
| `game-unreal` | Unreal, C++, Blueprint, Automation Tool | [#game-unreal](#game-unreal) |
| `video-content` | OBS, DaVinci Resolve, ffmpeg, ffprobe, Reels, YouTube | [#video-content](#video-content) |
| `web-app` | React/Vue/Svelte/Next/Nuxt, Jest/Vitest/Playwright, frontend+backend | [#web-app](#web-app) |
| `mobile-app` | Flutter, React Native, Swift, Kotlin, integration_test | [#mobile-app](#mobile-app) |
| `api-backend` | NestJS/Express/FastAPI/Django/Spring, REST/gRPC/GraphQL, microservices | [#api-backend](#api-backend) |
| `data-science` | Jupyter, pandas, notebooks, matplotlib, nbval | [#data-science](#data-science) |
| `cli-tool` | Bash/Python/Node CLI, argparse, oclif, yargs, bats-core | [#cli-tool](#cli-tool) |
| `docs-content` | Markdown-only, MkDocs/Docusaurus, link-checker, no code | [#docs-content](#docs-content) |
| `other` | none of the above | [#other-custom](#other-custom) |

If no row matches: do NOT guess. Run a `websearch` for "<tool-stack> testing strategy 2026 best practices" (current year), summarize the top-3 results, and build a custom template following the [#other-custom](#other-custom) skeleton. Present the custom template to the user for approval before filling `docs/ai/validation.md`.

## Test-Pyramid reference (universal)

Every project type below follows a layered pyramid. Use this as the shared vocabulary:

| Layer | Goal | Speed | Coverage target |
|---|---|---|---|
| Static | Lint, typecheck, schema validation, secret scan | <1s | all files |
| Unit | Pure logic, edge cases, invariants | <100ms | 60-80% of suite |
| Integration | Real deps (DB, HTTP, scene, fs), boundaries | 100ms-2s | 10-30% |
| E2E / System | Critical user journeys, full stack | 5-60s | 1-10% |
| Manual | Playtest, usability, accessibility audit | human-time | risk-based |

Universal baseline (every project, regardless of type): **smoke + functional + regression**. Everything else is risk-based add-on.

---

## game-godot

**Test pyramid (weights):** 50% unit (pure GDScript logic) / 30% integration (scene-tree + signals) / 10% smoke (launch+main menu) / 10% manual playtest.

**Tools:**
- GUT (Godot Unit Test) — `addons/gut/gut_cmdln.gd` (unit + integration)
- GoDotTest (Chickensoft) — alternative, BDD-style
- gdUnit4 (Mike Schulze) — alternative
- `godot --headless` for CI (no display required in Godot 4)
- GDSnap for screenshot regression (optional)

**Runner commands (for `<PROJECT_SPECIFIC_BASH_ALLOW>`):**
```
"godot --headless*": allow
"godot -s addons/gut/*": allow
"godot --headless -s addons/gut/gut_cmdln.gd*": allow
"godot --import*": allow
```

**GUT invocation (CI-ready, non-zero exit on failure):**
```bash
godot --headless --import --quit-after 3 2>/dev/null || true   # flaky import step
godot --headless -s addons/gut/gut_cmdln.gd \
  -gdir=res://test/unit -gdir=res://test/integration \
  -gprefix=test_ -gsuffix=.gd -glog=2 -gexit_on_complete
```

**Content-QA-Checkliste (fill into `docs/ai/validation.md`):**
```markdown
## Godot-Specific Checks

- [ ] `godot --headless --import` exits cleanly (no broken .import references).
- [ ] GUT test suite passes: `godot --headless -s addons/gut/gut_cmdln.gd -gexit_on_complete` (exit 0).
- [ ] Unit tests under `res://test/unit/` cover core gameplay logic (movement, combat, inventory, save/load).
- [ ] Integration tests under `res://test/integration/` use `add_child_autofree()` for scene-tree tests.
- [ ] Signal tests use `watch_signals(obj)` before `assert_signal_emitted(obj, "signal_name")`.
- [ ] No `sleep()` in tests — use `await wait_frames(2)` or `await wait_for_signal(...)`.
- [ ] No scene-dependent tests that break in `--headless` (Viewport/Window rendering assertions) without a `[skip: headless]` marker.
- [ ] `assert_no_new_orphans()` passes — no memory leaks from non-autofree objects.
- [ ] Smoke test: project launches headlessly without runtime errors in stdout.
- [ ] Manual playtest checklist (per feature plan): launch → main menu → core gameplay loop → save → quit → reload.
- [ ] No new GDScript parse errors / warnings in `godot --headless --check-only`.
- [ ] Regression tests added for every fixed bug (filed under `res://test/regression/test_bug_<id>.gd`).
```

**Subagent instructions (add to `validate-project.md` body):**
```markdown
## Godot-Specific Validation (if project type == game-godot)
- Run GUT: `godot --headless -s addons/gut/gut_cmdln.gd -gexit_on_complete` from the project root.
- Treat non-zero exit as FAIL. Parse the GUT summary for failing test names.
- If `godot` binary not found: `[skip: godot not in PATH]`.
- If GUT addon not installed: report as `[skip: GUT addon missing — install via AssetLib]`.
- Run `godot --headless --check-only` for parse errors across the whole project.
- Do NOT attempt to launch a GUI / play the game — that is manual playtest territory.
```

**Gotchas (mention in plan-template open questions):**
- `_ready()` does not fire on Node subclasses unless added to the scene tree — tests must use `add_child_autofree()`.
- `--import` step in CI is flaky (exits non-zero even on success) — wrap with `|| true` and cache `.godot/`.
- Headless mode silently returns empty for `Viewport.get_texture()` — skip rendering-dependent tests.
- AI-generated GDScript often "looks right" but is "runtime wrong" — favor integration tests over pure-function tests.

**Sources:** GUT docs (gut.readthedocs.io), GodotCon 2025 talk (Butch Wesley), Nokorpo QA-for-indies (2026), helpmetest.com Godot CI guide (2026).

---

## game-unity

**Test pyramid:** 50% EditMode unit / 30% PlayMode integration / 10% build smoke / 10% manual playtest.

**Tools:**
- Unity Test Framework (built-in) — EditMode + PlayMode tests
- `game-ci/unity-test-runner` GitHub Action
- Unity Automation / Recordings for visual regression (optional)

**Runner commands:**
```
"unity -runTests*": allow
"unity -batchmode*": allow
"Unity.*": ask
```

**Content-QA-Checkliste:**
```markdown
## Unity-Specific Checks
- [ ] EditMode tests pass: `unity -batchmode -runTests -testPlatform editmode -testResults results.xml -quit`.
- [ ] PlayMode tests pass: `unity -batchmode -runTests -testPlatform playmode -testResults results.xml -quit`.
- [ ] Test assemblies reference `UnityEngine.TestRunner` and `UnityEditor.TestRunner`.
- [ ] Build succeeds for all target platforms listed in the plan.
- [ ] No new `Debug.LogError` in test run output.
- [ ] Scene smoke test: each scene loads without `MissingReferenceException`.
- [ ] Regression tests added for every fixed bug under `Assets/Tests/Regression/`.
```

**Subagent instructions:**
```markdown
## Unity-Specific Validation (if project type == game-unity)
- Run EditMode + PlayMode tests via `unity -batchmode -runTests`. Parse `results.xml` (NUnit XML) for pass/fail counts.
- If `unity` binary not in PATH: `[skip: unity not installed]`.
- Do NOT attempt a full build — that is release-candidate territory, not per-change validation.
```

**Gotchas:**
- PlayMode tests run in a real player loop — slower than EditMode, keep count low.
- Unity license activation in CI requires a serial number — use `game-ci/unity-test-runner` action which handles it.
- `UnitySetup` in CI can take 20+ minutes; cache the Editor install.

**Sources:** Unity Test Framework docs, game-ci/unity-test-runner GitHub Action.

---

## game-unreal

**Test pyramid:** 50% unit (C++ `AutomationTest`) / 30% Blueprint functional tests / 10% build smoke / 10% manual.

**Tools:**
- Unreal Automation Tool (UAT) — `UnrealEditor-Cmd.exe` with `-ExecCmds=Automation RunTests`
- Gauntlet (integration / acceptance)
- Blueprint functional tests (in-editor)

**Runner commands:**
```
"UnrealEditor-Cmd*": allow
"RunUAT*": allow
"./UnrealEditor*": ask
```

**Content-QA-Checkliste:**
```markdown
## Unreal-Specific Checks
- [ ] Unit tests pass: `UnrealEditor-Cmd.exe <Project.uproject> -ExecCmds="Automation RunTests <Filter>; Quit" -Unattended -NoPause -TestExitOnAppCrash`.
- [ ] No `ensure` / `check` failures in test output.
- [ ] Build compiles for the target platform (Development config minimum).
- [ ] Blueprint functional tests pass under `Content/FunctionalTests/`.
- [ ] Gauntlet acceptance tests pass for critical gameplay flows.
- [ ] Regression tests added for every fixed bug.
```

**Subagent instructions:**
```markdown
## Unreal-Specific Validation (if project type == game-unreal)
- Run automation tests via `UnrealEditor-Cmd -ExecCmds="Automation RunTests; Quit"`.
- If Unreal not in PATH: `[skip: Unreal toolchain not installed]`.
- Parse stdout for `[PASS]` / `[FAIL]` markers per test.
- Do NOT attempt a full package build — release-candidate territory.
```

**Gotchas:**
- Build times are very long (10+ minutes even for smoke) — keep per-change validation to unit + functional only.
- Gauntlet requires a built binary — only feasible in nightly CI, not per-PR.

**Sources:** Unreal Automation Tool docs, Gauntlet GitHub.

---

## video-content

**Test pyramid:** N/A (no traditional unit tests). QA is artifact-validation + manual review.

**Tools:**
- `ffprobe` — container/codec/resolution/fps/duration metadata (JSON output)
- `ffmpeg` — loudness (`-af loudnorm=I=-16:TP=-1.5:LRA=11`), black-frame detect (`blackdetect`), freeze-frame detect (`freezedetect`), silence detect (`silencedetect`)
- `audio-qc` (Eyevinn) — EBU R128 compliance check for audio loudness
- `rendiff-probe` — 121-parameter QC (overkill for small projects, listed for reference)
- MediaInfo — human-readable metadata cross-check
- DaVinci Resolve — manual timeline review (no headless runner)

**Runner commands:**
```
"ffprobe*": allow
"ffmpeg -i*": allow
"ffmpeg -af*": allow
"audio-qc*": allow
"mediainfo*": allow
```

**Content-QA-Checkliste:**
```markdown
## Video-Content-Specific Checks

### ffprobe metadata (every exported asset)
- [ ] Container matches target spec (MP4 / MOV / WebM / MKV): `ffprobe -v error -show_entries format=format_name -of default=noprint_wrappers=1:nokey=1 <file>` returns expected container.
- [ ] Video codec matches target (h264 / hevc / av1 / vp9): `ffprobe -v error -select_streams v:0 -show_entries stream=codec_name -of default=noprint_wrappers=1:nokey=1 <file>`.
- [ ] Resolution matches target (e.g. 1080x1920 for Reels): `ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=s=x:p=0 <file>`.
- [ ] Frame rate matches target (30/1, 60/1, 25/1): check both `r_frame_rate` (declared) and `avg_frame_rate` (actual) — VFR content diverges.
- [ ] Pixel format is yuv420p (broad compatibility): `ffprobe -v error -select_streams v:0 -show_entries stream=pix_fmt -of default=noprint_wrappers=1:nokey=1 <file>`.
- [ ] Duration matches plan-spec (±1s tolerance): `ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 <file>`.

### Audio / loudness (EBU R128)
- [ ] Audio codec matches target (AAC / Opus / MP3).
- [ ] Sample rate is 44100 or 48000 Hz.
- [ ] Channels: stereo (2) for standard content.
- [ ] Integrated loudness within target range:
      - Broadcast: -23 LUFS ±1 (target -24 to -22 LUFS)
      - Music/content: -16 LUFS (target -18 to -14 LUFS)
      - Instagram Reels / YouTube: -14 to -16 LUFS recommended
- [ ] True peak ≤ -1 dBTP (broadcast) or ≤ -1 dBTP (music/content).
- [ ] Loudness range (LRA) within target (broadcast: ≤ 7 LU; content: ≤ 20 LU).
- [ ] Run `ffmpeg -hide_banner -i <file> -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=summary -f null -` and parse `Integrated loudness`, `True Peak`, `Loudness range`.

### Content integrity
- [ ] No black frames: `ffmpeg -hide_banner -i <file> -vf blackdetect=d=0.1:pix_th=0.05 -f null - 2>&1 | grep blackdetect` returns empty (or only expected black segments).
- [ ] No frozen frames: `ffmpeg -hide_banner -i <file> -vf freezedetect=d=0.3:noise=0.05 -f null - 2>&1 | grep freezedetect` returns empty.
- [ ] No unexpected silence: `ffmpeg -hide_banner -i <file> -af silencedetect=d=0.5:noise=-60dB -f null - 2>&1 | grep silencedetect` — only at expected silence points.

### License / asset tracking
- [ ] Every asset (music, SFX, footage, branding) is listed in `assets/docs/technical/license-tracking.md` BEFORE use.
- [ ] License permits the intended use (commercial / non-commercial / editorial).
- [ ] No asset is referenced in OBS scenes / DaVinci timelines without a license-tracking entry.

### Manual review (per feature plan)
- [ ] DaVinci timeline plays without dropped frames in the target resolution.
- [ ] OBS scene collection loads without "Source not found" errors.
- [ ] Exported asset plays in the target platform (QuickTime, VLC, Instagram app preview).
- [ ] Captions / subtitles (if any) match spoken content within tolerance.
- [ ] Hook is in the first 3 seconds (Reel-specific rule, if project is Instagram).
```

**Subagent instructions:**
```markdown
## Video-Content-Specific Validation (if project type == video-content)
- For every exported asset under `assets/` or `<subproject>/exports/`: run the ffprobe metadata checks above. Mark any non-conformance as FAIL with the ffprobe command output.
- Run loudness check with `ffmpeg -af loudnorm=... -f null -` — parse the `Integrated loudness` line.
- Run blackdetect / freezedetect / silencedetect — report any unexpected segments.
- Verify `assets/docs/technical/license-tracking.md` exists and lists every asset referenced in the change.
- Do NOT render timelines — DaVinci/OBS rendering is manual territory.
- If `ffprobe` / `ffmpeg` not in PATH: `[skip: ffmpeg suite missing]`.
```

**Gotchas:**
- `format.bit_rate` is total file bitrate (includes container overhead); `stream.bit_rate` is per-stream. Use stream-level for accurate per-stream math.
- MKV/WebM often don't store `bit_rate` per stream — compute manually: `(file_size_bits) / duration_seconds`.
- `loudnorm` is a two-pass filter; the single-pass summary is approximate. For final QC use the two-pass workflow.
- DaVinci Resolve has no headless CLI for timeline validation — that step stays manual.

**Sources:** ffprobe documentation (ffmpeg.org), ffmpeg-cookbook ffprobe article (2026), Eyevinn/audio-qc GitHub, rendiff-probe GitHub.

---

## web-app

**Test pyramid:** 70% unit / 20% integration / 10% E2E (sparing).

**Tools:**
- Unit: Jest / Vitest / Mocha + testing-library
- Integration: Jest + Testcontainers / Supertest / msw
- E2E: Playwright (preferred) / Cypress
- Static: ESLint / TypeScript compiler / Prettier / knip
- A11y: axe-core / Playwright axe integration
- Visual regression: Playwright snapshots / Percy / Chromatic

**Runner commands:**
```
"npm test*": allow
"npm run test:*": allow
"npx jest*": allow
"npx vitest*": allow
"npx playwright*": allow
"npm run lint*": allow
"npm run typecheck*": allow
"npm run build*": allow
"tsc --noEmit*": allow
"eslint*": allow
```

**Content-QA-Checkliste:**
```markdown
## Web-App-Specific Checks
- [ ] `npm run lint` / `eslint .` exits 0.
- [ ] `tsc --noEmit` / `npm run typecheck` exits 0 (TypeScript projects).
- [ ] Unit tests pass: `npm test` or `npm run test:unit`.
- [ ] Integration tests pass: `npm run test:integration` (if defined).
- [ ] E2E tests pass: `npx playwright test` (only critical-path scenarios).
- [ ] Build succeeds: `npm run build` exits 0.
- [ ] No new console errors / warnings in dev server startup.
- [ ] Critical user journeys (login, main flow, checkout if applicable) have at least one E2E test.
- [ ] Accessibility: `axe` scan on key pages reports zero critical violations.
- [ ] No hard-coded secrets / API keys in source (use `gitleaks` or `trufflehog` if installed).
- [ ] Cross-browser check (Chrome, Firefox, Safari) — at least manual smoke per release.
- [ ] Regression tests added for every fixed bug.
```

**Subagent instructions:**
```markdown
## Web-App-Specific Validation (if project type == web-app)
- Detect package manager: look for `package-lock.json` (npm), `pnpm-lock.yaml` (pnpm), `yarn.lock` (yarn). Use the matching command prefix.
- Run `lint`, `typecheck`, `test:unit`, `build` in that order — stop at first FAIL and report.
- If a script is not defined in `package.json scripts`, skip with `[skip: script not defined]` rather than failing.
- Run Playwright E2E only if `playwright.config.ts` exists and the change touches UI or API routes.
- Do NOT run `npm run dev` / start a dev server — that is manual territory.
```

**Gotchas:**
- pnpm / yarn use different script invocation — auto-detect from lockfile.
- E2E tests are flaky — set `retries: 2` in playwright.config and treat single-run failures with suspicion.
- Build-time vs runtime errors diverge — a clean `tsc` doesn't guarantee a clean `next build`.

**Sources:** Anthropic web-app patterns, Playwright docs, testing-library docs.

---

## mobile-app

**Test pyramid:** 60% unit / 25% widget (Flutter) or component (RN) / 10% integration / 5% E2E.

**Tools:**
- Flutter: `flutter test` (unit + widget), `integration_test` package, Patrol (E2E native layer), `mocktail`
- React Native: Jest + React Native Testing Library, Detox (E2E)
- Native iOS: XCTest
- Native Android: JUnit + Espresso
- Golden tests (Flutter): `matchesGoldenFile()`, regenerate with `flutter test --update-goldens`

**Runner commands:**
```
"flutter test*": allow
"flutter test --update-goldens*": ask   # destructive — only with approval
"flutter integration_test*": allow
"dart test*": allow
"pod install*": allow
"gradle*": allow
"detox*": allow
```

**Content-QA-Checkliste:**
```markdown
## Mobile-App-Specific Checks
- [ ] `flutter test` (or `npm test` for RN) passes — unit + widget/component tests.
- [ ] `flutter test --coverage` reports ≥ project-defined threshold (default 70%, excluding generated).
- [ ] Integration tests (`flutter test integration_test/`) pass for critical flows.
- [ ] Golden tests (Flutter): `flutter test test/golden/` — no unexpected diffs. Diffs require explicit regen + review.
- [ ] `flutter analyze` / `eslint` exits 0 — no lint errors.
- [ ] App builds for the target platform: `flutter build apk --debug` (Android), `flutter build ios --debug --no-codesign` (iOS).
- [ ] Permission flows (camera, location, notifications) have at least one integration test.
- [ ] Offline / degraded-network behavior tested for offline-first features.
- [ ] No hard-coded API URLs / secrets — use `--dart-defines` or env config.
- [ ] Patrol (or Detox) E2E smoke test for login + one critical flow — runs only on CI, not per-PR.
- [ ] Manual device test on at least one real device per release (iOS + Android).
```

**Subagent instructions:**
```markdown
## Mobile-App-Specific Validation (if project type == mobile-app)
- Detect framework: `pubspec.yaml` → Flutter, `package.json` with `react-native` → RN, `.xcodeproj` → iOS native, `build.gradle` → Android native.
- Run `flutter test` / `npm test` / `xcodebuild test` / `./gradlew test` as appropriate.
- Skip golden test regen — it is destructive; only run with explicit user approval.
- Skip full device builds unless the plan says "release candidate" — too slow.
- If simulator / emulator not available: `[skip: no simulator/emulator]`.
```

**Gotchas:**
- `flutter_driver` is deprecated (March 2026) — use `integration_test` for all new work.
- Golden tests are flaky across platforms (fonts render differently on web vs mobile) — pin fonts with Alchemist package.
- E2E tests that cross the native OS boundary (permission dialogs, Apple Pay) require Patrol, not `integration_test` alone.
- iOS CI requires macOS runners — Linux runners can't build iOS.

**Sources:** Flutter testing docs, TestGuild Flutter guide (2026), Autonoma blog (2026), Medium "Flutter at scale" (2026).

---

## api-backend

**Test pyramid:** 50% unit / 30% integration + contract / 15% component / 5% E2E. (Microservices shift weight to the middle layer.)

**Tools:**
- Unit: Jest / Vitest / pytest / JUnit / Go testing
- Integration: Supertest (Node), Testcontainers (Java/Python), `httpx` + `pytest` (Python)
- Contract: Pact (consumer-driven), Spring Cloud Contract (Spring)
- E2E: SuperTest / Newman (Postman) / Karate
- Load: k6 / Gatling / Locust
- Security: OWASP ZAP / Burp Suite / `gitleaks` / Nuclei
- Static: OpenAPI linting (`@redocly/cli lint`), schema validation

**Runner commands:**
```
"npm test*": allow
"npm run test:*": allow
"npx pact*": allow
"pytest*": allow
"mvn test*": allow
"go test*": allow
"k6 run*": allow
"newman run*": allow
"redocly lint*": allow
"zap-cli*": allow
"npx prisma migrate*": allow
```

**Content-QA-Checkliste:**
```markdown
## API-Backend-Specific Checks
- [ ] Lint + OpenAPI spec validation: `redocly lint openapi.yaml` exits 0.
- [ ] Unit tests pass (Jest / pytest / JUnit).
- [ ] Integration tests pass: real DB / real HTTP via Testcontainers or test DB.
- [ ] Contract tests pass: `npm run test:contract` (Pact consumer + provider verification).
- [ ] No 4xx / 5xx responses on critical-path endpoints in integration tests.
- [ ] Auth + authorization checks covered by tests (BOLA / IDOR tests at minimum).
- [ ] Rate limiting behavior verified (if rate limiting is implemented).
- [ ] OpenAPI schema matches implementation (no drift between code and spec).
- [ ] Smoke tests after deploy: Newman `tests/smoke.postman_collection.json` against staging.
- [ ] `can-i-deploy` check via Pact Broker before production deploy.
- [ ] Load test baseline (k6) for the most-trafficked endpoint — run pre-release.
- [ ] Security scan (OWASP ZAP baseline) — run nightly and pre-release.
- [ ] No secrets in source (`gitleaks detect` or `trufflehog`).
- [ ] Migrations apply cleanly: `prisma migrate deploy` (or equivalent) on a fresh test DB.
- [ ] Regression tests added for every fixed bug.
```

**Subagent instructions:**
```markdown
## API-Backend-Specific Validation (if project type == api-backend)
- Detect stack: `package.json` scripts → Node (Jest/Vitest/Supertest), `pyproject.toml` / `requirements.txt` → Python (pytest), `pom.xml` → Java (JUnit), `go.mod` → Go.
- Run lint + OpenAPI validation first — fail fast on schema drift.
- Run unit, then integration, then contract tests. Stop at first FAIL.
- Run Pact provider verification only if a Pact Broker URL is configured (env var `PACT_BROKER_URL`).
- Do NOT run load tests on every change — they are pre-release only.
- Do NOT run full DAST scans per-PR — nightly only.
- If Testcontainers not available (no Docker): `[skip: Testcontainers needs Docker]`.
```

**Gotchas:**
- Contract tests are fast (unit-speed) — wire them into pre-commit, not just CI.
- `can-i-deploy` is the real deploy gate, not "all tests green" — check the broker.
- Integration tests against a shared staging DB are flaky and cause cascading failures — use isolated Testcontainers per test run.
- OpenAPI schema drift is the #1 silent API bug — lint the spec on every PR.

**Sources:** Total Shift Left API testing guide (2026), Vervali API best practices (2026), Codelit API strategies (2026), Pact docs.

---

## data-science

**Test pyramid:** 60% unit (pure functions) / 20% notebook regression (nbval) / 10% data-schema validation / 10% manual review.

**Tools:**
- pytest — unit tests for pure data functions
- nbval — notebook regression (`pytest --nbval`)
- great_expectations — data schema + distribution validation
- pandas-tdd / hypothesis — property-based testing for transformations
- mypy / pyright — static type checks

**Runner commands:**
```
"pytest*": allow
"pytest --nbval*": allow
"python -m mypy*": allow
"python -m pyright*": allow
"python -m great_expectations*": allow
"jupyter nbconvert*": allow
"ruff*": allow
"black --check*": allow
```

**Content-QA-Checkliste:**
```markdown
## Data-Science-Specific Checks
- [ ] `pytest test/` passes — unit tests for pure transformation functions.
- [ ] `pytest --nbval notebooks/` passes — notebook regression (outputs match committed outputs).
- [ ] `ruff check .` exits 0 — no lint errors.
- [ ] `black --check .` exits 0 — formatting consistent.
- [ ] `mypy src/` / `pyright src/` exits 0 — type checks pass.
- [ ] Data schema validation: `great_expectations checkpoint run <name>` passes for current data.
- [ ] Notebooks execute top-to-bottom without errors: `jupyter nbconvert --to notebook --execute notebooks/*.ipynb`.
- [ ] No hard-coded file paths in notebooks — use `pathlib` + config.
- [ ] Random seeds set for any stochastic transformation (reproducibility).
- [ ] Reproduducibility check: re-running the main notebook with the same inputs produces identical outputs.
- [ ] Manual review: notebook narrative + conclusions match the data shown.
```

**Subagent instructions:**
```markdown
## Data-Science-Specific Validation (if project type == data-science)
- Run `ruff`, `black --check`, `mypy` first — fail fast on style/type errors.
- Run `pytest test/` for unit tests.
- Run `pytest --nbval notebooks/` for notebook regression — mark as `[skip: nbval not installed]` if missing.
- Do NOT execute notebooks end-to-end on every change (slow) — only if the change touches notebook cells.
- If `great_expectations` not installed: `[skip: GE not installed]`.
- Do NOT run training / heavy compute — that is pipeline territory.
```

**Gotchas:**
- nbval compares committed outputs — if notebooks are auto-run on save, outputs drift and tests fail spuriously. Use `--nbval-lax` for cell-by-cell comparison or pin notebook versions.
- Great Expectations checkpoints are slow — wire them into nightly, not per-PR.

---

## cli-tool

**Test pyramid:** 50% unit (argparse / command logic) / 30% integration (child-process spawn) / 20% snapshot (output regression).

**Tools:**
- Bash CLI: `bats-core` (TAP-compliant Bash test framework)
- Node CLI: Jest / Vitest + `execa` / `vitest-command-line` / oclif test utils
- Python CLI: pytest + `subprocess.run` / `click.testing.CliRunner`
- Rust CLI: `insta` (snapshot) + `assert_cmd`
- Snapshot testing: `snapshot-test` / `insta` / Jest snapshots

**Runner commands:**
```
"bats*": allow
"npm test*": allow
"pytest*": allow
"cargo test*": allow
"NO_COLOR=1*": allow
"./<binary> --help*": allow
"./<binary> --version*": allow
```

**Content-QA-Checkliste:**
```markdown
## CLI-Tool-Specific Checks
- [ ] Unit tests pass: argument parsing, validation, data transformation.
- [ ] Integration tests run the CLI as a child process and assert on stdout/stderr/exit code.
- [ ] Exit codes are tested explicitly: 0 = success, 1 = error, 2 = usage error.
- [ ] `--help` and `--version` produce stable output (snapshot test if available).
- [ ] `NO_COLOR=1` is set in the test environment (no ANSI escapes in assertions).
- [ ] stdin mocking for interactive CLIs (pipe input in tests).
- [ ] Filesystem tests use a temp directory (`$TMPDIR` / `mktemp -d`), not the user's home.
- [ ] Environment-variable handling tested for all documented env vars.
- [ ] Snapshot tests for help text / error messages catch regressions.
- [ ] Cross-platform: at least a smoke test on macOS + Linux (Windows if supported).
- [ ] Regression tests added for every fixed bug.
```

**Subagent instructions:**
```markdown
## CLI-Tool-Specific Validation (if project type == cli-tool)
- Detect stack: `bats` files → bats-core, `package.json` → Node, `pyproject.toml` → Python, `Cargo.toml` → Rust.
- Run unit tests first, then integration tests that spawn the binary as a subprocess.
- Set `NO_COLOR=1` in the test env before running snapshot tests.
- If the binary isn't built (Rust/Go): `[skip: binary not built — run cargo build / go build first]`.
- Do NOT run interactive prompts — they hang the test runner. Pipe input or skip.
```

**Gotchas:**
- CLI tests spawn real processes — set explicit timeouts (30s default).
- Snapshot tests break when output includes timestamps / paths / PIDs — redact with `sed` before snapshot compare.
- `--help` output from yargs / commander can change across versions — pin the CLI framework version in tests.

**Sources:** bats-core docs, Grizzly Peak Software CLI testing guide (2026), vitest-command-line blog (2026), Scrut blog (2026).

---

## docs-content

**Test pyramid:** N/A. QA is structural + content review.

**Tools:**
- Markdown linting: `markdownlint` / `markdownlint-cli2`
- Link checking: `lychee` / `markdown-link-check` / `lychee`
- Spell check: `cspell` / `aspell`
- Prose linting: `vale` / `write-good`
- Build: `mkdocs build` / `docusaurus build`

**Runner commands:**
```
"markdownlint*": allow
"lychee*": allow
"markdown-link-check*": allow
"cspell*": allow
"vale*": allow
"mkdocs build*": allow
"docusaurus build*": allow
"npm run build*": allow
```

**Content-QA-Checkliste:**
```markdown
## Docs-Content-Specific Checks
- [ ] `markdownlint **/*.md` exits 0 (or only style warnings, per project config).
- [ ] `lychee .` or `markdown-link-check **/*.md` — no broken links.
- [ ] `cspell "**/*.md"` — no spelling errors beyond project allow-list.
- [ ] `vale .` — prose style matches project style guide (if configured).
- [ ] `mkdocs build` / `docusaurus build` succeeds.
- [ ] No hardcoded absolute paths that break on another machine — use relative paths.
- [ ] Every image referenced in markdown exists on disk.
- [ ] Every code block has a language tag (```python, ```bash, etc.).
- [ ] TOC entries resolve to actual headings.
- [ ] Manual review: content is accurate, current, and matches the stated scope.
```

**Subagent instructions:**
```markdown
## Docs-Content-Specific Validation (if project type == docs-content)
- Run `markdownlint`, `lychee`, `cspell` in that order.
- If a tool isn't installed: `[skip: <tool> not installed]` — do NOT fail the whole validation.
- Run the docs build (`mkdocs build` / `docusaurus build`) only if the change touches config or layout.
- Manual content review is human territory — flag missing reviews as a TODO, don't block.
```

**Gotchas:**
- Link checkers hit external URLs and are flaky — configure `lychee --cache` and a reasonable timeout.
- `vale` requires a configured style path — skip if no `vale.ini` exists.

---

## other-custom

Use this skeleton when the project type doesn't match any row above. Run a websearch first (see [#Decision Tree](#decision-tree---which-project-type)), then fill the skeleton.

**Skeleton to fill:**

```markdown
## <PROJECT_TYPE_NAME>-Specific Checks

### Static checks
- [ ] <lint command> exits 0.
- [ ] <typecheck command> exits 0.

### Unit tests
- [ ] <unit test runner command> passes.
- [ ] Coverage ≥ <threshold>% (if defined).

### Integration tests
- [ ] <integration test runner> passes with <real/fake> dependencies.

### E2E / manual
- [ ] <smoke test or manual checklist>.

### Project-specific
- [ ] <project-specific invariant 1>.
- [ ] <project-specific invariant 2>.

### Regression
- [ ] Regression tests added for every fixed bug.
```

**Subagent instructions skeleton:**
```markdown
## <PROJECT_TYPE_NAME>-Specific Validation
- Detect stack from <config files>.
- Run <command list> in order. Stop at first FAIL.
- If <tool> not in PATH: `[skip: <tool> missing]`.
- Do NOT run <heavy command> — that is <release / nightly> territory.
```

**Gotchas to fill from websearch results:**
- (list any platform-specific quirks discovered in the search)

**Sources:**
- (cite the websearch results used to build this custom template)

---

## Integration with the bootstrap workflow

### Phase A (Meta-Repo Skeleton)
- After the user answers the project-type question, read this file.
- Pick the matching template section.
- Copy its "Content-QA-Checkliste" block into `docs/ai/validation.md` (replacing `<QA_CHECKLIST>`).
- Copy its "Subagent instructions" block into `validate-project.md` body (see `references/agent-templates.md`).
- Copy its "Runner commands" block into `<PROJECT_SPECIFIC_BASH_ALLOW>` in every subagent that runs tests (implement-change, validate-project).

### Phase B (Sibling-Repos)
- For each sibling that has its own project type (e.g. `assets/` is video-content, `scripts/` is cli-tool): create a sibling-specific `docs/ai/validation.md` with the matching template, not a copy of the meta-repo one.
- The meta-repo `docs/ai/validation.md` holds the workspace-level baseline; each sibling holds its own type-specific checklist.

### Phase D (first feature workflow)
- `validate-project` subagent runs the project-type-specific checks from the active sibling's `docs/ai/validation.md`.
- If a check is `[skip: <reason>]`, the validator notes it but does not fail the whole validation.
- FAIL on any non-skip check blocks the workflow — return to `implement-change` for a fix.

## When to websearch instead of using a template

Run a `websearch` for `<tool-stack> testing strategy <current year> best practices` when:
1. The Tool-Stack answer doesn't match any row in the Decision Tree.
2. The user explicitly requests a custom testing approach.
3. The project mixes multiple primary types (e.g. a Godot game with a NestJS backend — combine `game-godot` + `api-backend`).
4. The template feels stale (check the "Sources" date of each section; if older than 12 months, refresh).

Summarize the top-3 results into the custom skeleton, cite the sources, and present the result to the user for approval before writing `docs/ai/validation.md`.
