# Security-Review-Templates (project-type-specific)

This reference holds the default security-checklists, tools, runner commands and subagent-instructions per project type. The bootstrap-skill uses this to fill `<SECURITY_CHECKLIST>` in `docs/ai/security.md` (new file) and to configure the `security-review` subagent.

**Read this file in Phase A** (after the user answers the security-risk question — Question 12) to:
1. Pick the matching template (or websearch for a new one if no match).
2. Fill `docs/ai/security.md` with the template.
3. Fill `<PROJECT_SECURITY_BASH_ALLOW>` in `agent-templates.md` `security-review.md` with the listed scanner commands.

## Decision Tree — which security profile?

Match the project type (from Question 11 — testing) against the table. Security profiles reuse the same project-type classification. If the user gave a custom project type for testing, reuse it here.

| Project type | Security profile | Template section |
|---|---|---|
| `game-godot` | Game client + save integrity | [#game-godot](#game-godot) |
| `game-unity` | Game client + save integrity | [#game-unity](#game-unity) |
| `game-unreal` | Game client + save integrity | [#game-unreal](#game-unreal) |
| `video-content` | Asset license + content compliance | [#video-content](#video-content) |
| `web-app` | OWASP Top 10 web application | [#web-app](#web-app) |
| `mobile-app` | OWASP MASVS mobile | [#mobile-app](#mobile-app) |
| `api-backend` | OWASP API Top 10 + auth | [#api-backend](#api-backend) |
| `data-science` | Data privacy + notebook injection | [#data-science](#data-science) |
| `cli-tool` | Path injection + privilege + secret | [#cli-tool](#cli-tool) |
| `docs-content` | Sensitive-info leak + license | [#docs-content](#docs-content) |
| `other` | Custom — websearch required | [#other-custom](#other-custom) |

If no row matches: do NOT guess. Run `websearch` for "<tool-stack> security review checklist 2026 best practices". Summarize top-3 results, build a custom template following the [#other-custom](#other-custom) skeleton, present to user for approval before writing `docs/ai/security.md`.

## Universal baseline (every project, regardless of type)

These checks apply to every workspace — they are not project-type-specific. Always include them in `docs/ai/security.md`.

### Secret scanning
- `gitleaks detect` — scans git history + staged changes for AWS keys, API tokens, private keys, generic secret patterns.
- Pre-commit hook recommended (`.pre-commit-config.yaml` with `gitleaks` hook).
- CI is the enforcement layer — pre-commit can be bypassed with `--no-verify`.

### SAST (Static Application Security Testing)
- `semgrep ci --config p/owasp-top-ten --config p/security-audit` — multi-language SAST, 30+ languages, fast, open-source, YAML rules.
- Run on every PR (diff-aware) + nightly full scan on default branch.

### SCA (Software Composition Analysis)
- `snyk test` (commercial, multi-ecosystem) OR `trivy fs .` (open-source, multi-ecosystem) OR `npm audit` / `pip-audit` (ecosystem-native).
- Block on fixable high/critical CVEs only — failing on unfixable findings degrades trust.

### License compliance
- `license-check` / `licensecheck` / `snyk license` — verify all dependencies use licenses approved for the project's distribution model.
- For content projects: every asset (music, SFX, footage) must be tracked in `assets/docs/technical/license-tracking.md` with source, license, date, use-site (already enforced by testing-strategy-templates.md video-content section).

### Dependency review (PR-time)
- `dependency-review-action` (GitHub native) — compares lockfile diff against known vulnerabilities, fails on `high` severity.

## Risk rubric — when to add which checks

| Risk signal | Add-on checks |
|---|---|
| User authentication, user data, PII | + Auth-flow review, BOLA/IDOR tests, session management review |
| Payments, financial data, PCI scope | + PCI-DSS compliance review, payment-flow pentest, tokenization review |
| Healthcare, HIPAA, medical data | + HIPAA compliance review, encryption-at-rest review, audit-log review |
| Public-facing (web/mobile) | + Accessibility compliance (WCAG 2.1 AA), cross-origin checks, CORS hardening |
| Multi-tenant | + Cross-tenant isolation tests, RBAC review, tenant-scoped query verification |
| Competitive games, leaderboards | + Anti-cheat (memory, speedhack, save-tamper), server-authoritative validation |
| Third-party API integrations | + Contract verification, outbound-call allowlist, response validation |
| Open-source distribution | + License compatibility matrix, SBOM generation, signed release artifacts |
| Children's apps (COPPA) | + Data minimization review, parental consent flow, no behavioral ads |
| AI/LLM prompts | + Prompt-injection review, PII-in-prompt check, output-validation tests |

Ask the user in Interview Question 12 which risk signals apply. Default: ask if unsure.

---

## game-godot

**Profile:** Game client + save-file integrity + anti-cheat (single-player: light; multiplayer/competitive: full).

**Tools:**
- `gitleaks` — secrets in source/build configs (universal)
- `BeatAC` (kimbunner/BeatAC) — Godot anti-cheat toolkit: speedhack detection, DLL injection scan, anti-debug, tamper detection
- `DER-Anti-Cheat` (kS222138) — comprehensive: memory encryption, file integrity scanner, network protection
- GUT integration tests for save-file round-trip + corruption resilience (overlaps with testing-strategy-templates.md)
- `gdformat` / `gdlint` — code quality (overlaps with testing)

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep --config*": allow
"godot --headless -s addons/gut/gut_cmdln.gd*": allow   # for save integrity tests
```

**Security-Checkliste:**
```markdown
## Godot-Specific Security Checks

### Save-game integrity
- [ ] Save files use a header with version number + checksum (HMAC for competitive, SHA256 for single-player).
- [ ] Save uses atomic write (temp file + rename) — power-loss leaves prior save OR new save, never a half-written file.
- [ ] `Load(corrupt_byte_at(Save(state), position))` either succeeds (non-critical byte) or fails with specific error — never crashes, never silently loads wrong state.
- [ ] Save migration test: `Load_v2(Save_v1(state_v1))` succeeds with valid state OR fails loudly — never silent corruption.
- [ ] Save size bounded: `SaveSize(state) <= MaxSaveSize`, engine rejects larger files fast.
- [ ] Multiplayer / competitive: server-side validation of uploaded save data (HMAC + range/delta limits, see OSLSecureSave pattern).

### Anti-cheat (only if competitive / leaderboards)
- [ ] Memory values protected (XOR encryption, honeypot fields) — BeatAC / DER-Anti-Cheat / SmartShield-equivalent.
- [ ] Speedhack detection: compare engine-frame time vs. wall-clock time.
- [ ] DLL/module injection scan (Windows) — snapshot trusted DLLs at startup, detect new modules at runtime.
- [ ] Anti-debug heuristics: timing probes, pause-gap detection, OS debugger checks.
- [ ] Process scan for known cheat tools (Cheat Engine, GameGuardian, trainers).
- [ ] Tamper detection: verify script paths + MD5 of trusted scripts on load.
- [ ] Command-line scan: block suspicious launch arguments (cheat flags, debug).

### Client hygiene
- [ ] No hardcoded secrets in source (`gitleaks detect` clean).
- [ ] No hardcoded API URLs — use config file.
- [ ] `--check-only` parse pass: no `eval()` / `exec()` on untrusted input in GDScript.
- [ ] No `OS.execute()` calls on user-controlled strings without sanitization.
- [ ] No `HTTPClient` to `http://` (cleartext) — always HTTPS.
```

**Subagent instructions (add to `security-review.md` body):**
```markdown
## Godot-Specific Security Review (if project type == game-godot)
- Run `gitleaks detect --source .` from project root.
- Run `semgrep scan --config p/gdscript --config p/owasp-top-ten` (if gdscript ruleset available).
- Run save-integrity GUT tests if present under `res://test/security/`.
- For competitive projects: verify BeatAC / DER-Anti-Cheat autoload is registered in `project.godot`.
- Do NOT attempt live memory scanning — that is a manual pentest activity.
- If `gitleaks` / `semgrep` not in PATH: `[skip: <tool> not installed]`.
```

**Gotchas:**
- `BinaryFormatter` is forbidden in Unity save systems (RCE risk) — Godot equivalent: don't `var2bytes` untrusted objects.
- Anti-cheat hooks can break in `--remote-debug` F5 mode — disable during dev, enable in export presets.
- Save-file corruption tests need property-based fuzzing (Hypothesis / FsCheck-equivalent) — see GamineAI guide.

**Sources:** BeatAC GitHub (2026), DER-Anti-Cheat GitHub (2026), SmartShield Unity Asset Store (2026), GamineAI save-system corruption test guide (2026).

---

## game-unity

**Profile:** Same as Godot — client + save + anti-cheat. Different tools.

**Tools:**
- `gitleaks`, `semgrep --config p/csharp`
- AntiCheat Pro (Asset Store), SmartShield (Asset Store), OSLSecureSave (Asset Store)
- Unity Test Framework for save integrity tests
- `ProGuard` / `R8` obfuscation for Android builds (raise bar against reverse engineering)

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep --config*": allow
"unity -batchmode -runTests*": allow   # for save integrity tests
"ProGuard*": ask   # build step, not security review
```

**Security-Checkliste:**
```markdown
## Unity-Specific Security Checks

### Save-game integrity
- [ ] No `BinaryFormatter` (RCE risk) — use `JsonUtility`, Newtonsoft JSON, or protobuf.
- [ ] `PlayerPrefs` only for non-critical settings, never for game saves — use `Application.persistentDataPath` with encrypted format.
- [ ] AES-256 encrypted save with HMAC integrity check (SmartShield SecurePlayerPrefs or equivalent).
- [ ] Atomic write (temp + rename), checksum on load, one backup slot.
- [ ] Multiplayer: server-authoritative save validation (OSLSecureSave pattern: type + range + delta limits).

### Anti-cheat (only if competitive)
- [ ] SecureInt / SecureFloat / SecureString for sensitive values (memory encryption + honeypots).
- [ ] Speedhack detection (system time vs Unity Time).
- [ ] Memory scanner detection (Cheat Engine, GameGuardian).
- [ ] Mod loader detection (BepInEx, MelonLoader, HarmonyLib, MonoMod).
- [ ] Debugger detection (single-step, breakpoints).
- [ ] VM detection (VMware, VirtualBox, Hyper-V, QEMU, Parallels).

### Build hygiene
- [ ] `gitleaks detect` clean — no hardcoded AWS/Stripe/Firebase keys.
- [ ] ProGuard / R8 obfuscation enabled for Android release build.
- [ ] IL2CPP scripting backend (not Mono) for release — harder to reverse.
- [ ] No `Debug.LogError` with sensitive data left in release build.
- [ ] No `UnityEngine.PlayerPrefs` storing secrets.
```

**Subagent instructions:**
```markdown
## Unity-Specific Security Review
- Run `gitleaks detect --source .` from project root.
- Run `semgrep scan --config p/csharp` (C# ruleset).
- Run save integrity tests via `unity -batchmode -runTests -testPlatform playmode`.
- Verify ProGuard / R8 config in `Assets/Plugins/Android/` for release builds.
- Do NOT attempt real-device Frida instrumentation — manual pentest territory.
```

**Sources:** AntiCheat Pro Asset Store (2026), SmartShield Asset Store (2026), OSLSecureSave Asset Store (2026).

---

## game-unreal

**Profile:** Same as Godot/Unity. Different tools.

**Tools:**
- `gitleaks`, `semgrep --config p/cpp`
- Unreal built-in `FArchive` save system (binary, structured)
- Custom anti-cheat (Unreal doesn't have an Asset Store anti-cheat ecosystem like Unity)

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep --config*": allow
"UnrealEditor-Cmd*": allow
```

**Security-Checkliste:**
```markdown
## Unreal-Specific Security Checks

### Save-game integrity
- [ ] `USaveGame` subclass with `UPROPERTY(SaveGame)` fields — explicit, no accidental serialization.
- [ ] `FArchive` + `FMemoryWriter` / `FMemoryReader` for binary save (smaller, faster, harder to tamper).
- [ ] HMAC validation on save load (competitive only).
- [ ] Atomic write + backup slot.

### Anti-cheat (only if competitive)
- [ ] Server-authoritative gameplay for any ranked/competitive state.
- [ ] Replay validation (detect tampering with recorded matches).
- [ ] Memory protection for sensitive values (custom — Unreal has no standard library).
- [ ] Speedhack detection (system time vs `UWorld::TimeSeconds`).

### Build hygiene
- [ ] `gitleaks detect` clean.
- [ ] No `UE_LOG(LogTemp, Warning, ...)` with sensitive data in shipping build.
- [ ] Shipping build config (not Development) for release — strips debug symbols.
```

**Sources:** Unreal save-system skill (merceralex397-collab skilllibrary), Intelli-verse-X SDK GitHub (2026).

---

## video-content

**Profile:** Asset license compliance + content safety. No traditional appsec.

**Tools:**
- `assets/docs/technical/license-tracking.md` — mandatory asset ledger (enforced by testing-strategy-templates.md video-content section, reused here)
- Manual review for sensitive content (faces, brands, music rights)
- `gitleaks` (in case API keys are stored in OBS scene JSON or DaVinci project files — yes, this happens)

**Runner commands:**
```
"gitleaks detect*": allow
"ffprobe*": allow   # already allowed by testing
```

**Security-Checkliste:**
```markdown
## Video-Content-Specific Security Checks

### Asset license compliance
- [ ] Every asset (music, SFX, footage, branding) listed in `assets/docs/technical/license-tracking.md` BEFORE use — with source, license, date, use-site.
- [ ] License permits the intended use (commercial / non-commercial / editorial / educational).
- [ ] No stock footage used beyond its license term (e.g. limited-duration festival license).
- [ ] No commercial music used without sync license (covers YouTube Content ID claims).
- [ ] Music from ElevenLabs Music / YouTube Audio Library / own production: license documented.
- [ ] SFX from ElevenLabs SFX / freesound (with attribution): license documented.
- [ ] No third-party logos / trademarks in frame without permission (or covered by editorial use).

### Content safety
- [ ] No PII in exported footage (names, addresses, license plates, faces of non-consenting adults) — blur or cut.
- [ ] No minors' faces without parental consent (COPPA / GDPR-K / DSGVO-Kinder).
- [ ] No copyrighted third-party content used beyond fair use / quotation rights — document the fair-use rationale.
- [ ] No defamatory / infringing content — manual legal review for high-risk topics.

### Secret hygiene
- [ ] `gitleaks detect --source .` clean — no API keys in OBS scene JSON, DaVinci project files, ffmpeg scripts, or .env files committed.
- [ ] No ElevenLabs / OpenAI / cloud API keys committed — use env vars or `.env` (gitignored).
- [ ] No streaming platform credentials (YouTube OAuth, Instagram tokens) in committed config.

### Distribution safety
- [ ] Exported files do not contain metadata exposing the creator's home address / personal device paths (check ffprobe metadata).
- [ ] OBS scene-collection JSON does not contain absolute paths to local directories with sensitive names.
```

**Subagent instructions:**
```markdown
## Video-Content-Specific Security Review
- Verify `assets/docs/technical/license-tracking.md` exists and lists every asset referenced in the change.
- Cross-check the license column permits the use column (commercial/non-commercial).
- Run `gitleaks detect --source .` — report any committed secrets.
- Run `ffprobe` on a sample exported asset and check metadata for absolute local paths or PII leaks.
- Do NOT make legal judgments about fair use — flag for human review if uncertain.
- If `gitleaks` not in PATH: `[skip: gitleaks not installed]`.
```

**Gotchas:**
- OBS scene-collection JSON stores absolute paths by default — sanitize or use relative paths before committing.
- DaVinci Resolve project files can contain absolute media paths + render destinations.

---

## web-app

**Profile:** OWASP Top 10 web application (2025/2026 edition).

**Tools:**
- `gitleaks` (secrets), `semgrep --config p/owasp-top-ten --config p/security-audit` (SAST)
- `snyk test` or `trivy fs .` (SCA)
- `owasp-zap` (DAST) — `zap-api-scan.py` or `zap-baseline-scan.py`
- `axe-core` (a11y security-adjacent: ARIA, role=button on sensitive controls)
- `npm audit` / `pnpm audit` / `yarn audit` (ecosystem SCA)

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep scan*": allow
"semgrep ci*": allow
"snyk test*": allow
"trivy fs*": allow
"trivy image*": allow
"npm audit*": allow
"pnpm audit*": allow
"yarn audit*": allow
"zap-baseline-scan*": allow
"zap-api-scan*": allow
"zap.sh*": allow
"axe-core*": ask   # browser-based, manual trigger
```

**Security-Checkliste:**
```markdown
## Web-App-Specific Security Checks (OWASP Top 10 2025/2026)

### A01: Broken Access Control
- [ ] Every protected route has an auth + authz check (not just auth).
- [ ] IDOR tests: User A cannot GET/PUT/DELETE User B's resources by changing IDs.
- [ ] Role escalation tests: regular user cannot reach admin endpoints.
- [ ] CORS allowlist is restrictive, not `*`.

### A02: Cryptographic Failures
- [ ] All HTTP is redirected to HTTPS (HSTS header set).
- [ ] No TLS 1.0 / 1.1 — minimum TLS 1.2, prefer 1.3.
- [ ] No MD5 / SHA-1 for password hashing — use bcrypt / argon2 / scrypt.
- [ ] No hard-coded keys / passwords in source — `gitleaks detect` clean.

### A03: Injection (incl. XSS as sub-category in 2026)
- [ ] Parameterized SQL queries only — no string concatenation.
- [ ] ORM used safely — no `.raw()` with user input.
- [ ] No `eval()` / `Function()` / `vm.runInNewContext()` on user input.
- [ ] Output encoding for all user-content rendering (React `{}` is safe; `dangerouslySetInnerHTML` reviewed).
- [ ] CSP header set, no `unsafe-inline` for scripts.

### A04: Insecure Design
- [ ] Threat model exists for the feature (manual — flag for review, not automatable).

### A05: Security Misconfiguration
- [ ] No default credentials (`admin/admin`) in shipped config.
- [ ] Debug toolbar / stack traces disabled in production.
- [ ] Framework version is not EOL (SCA check).
- [ ] Security headers: CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy.

### A06: Vulnerable Components
- [ ] `snyk test` or `trivy fs .` exits 0 on fixable high/critical CVEs.
- [ ] Dependabot / Renovate enabled.

### A07: Authentication Failures
- [ ] Password reset tokens are single-use + expire within 1 hour.
- [ ] Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`).
- [ ] Rate limiting on login + password reset endpoints.
- [ ] MFA available for accounts handling sensitive data.

### A08: Integrity Failures
- [ ] CI pipeline uses pinned action versions (not `@master`).
- [ ] SBOM generated for release.
- [ ] Release artifacts signed (sigstore / cosign).

### A09: Logging Failures
- [ ] Security-relevant events (login, password change, role change) are logged.
- [ ] Logs do NOT contain passwords, tokens, PII.
- [ ] Log retention ≥ 90 days (SIEM if applicable).

### A10: SSRF
- [ ] Outbound HTTP from user-supplied URLs is allowlisted (no `169.254.169.254` metadata endpoint).
- [ ] Image / URL previews reject private IP ranges.

### Prompt injection (2026 addendum for LLM features)
- [ ] User input to LLM prompts is sandboxed — no `system:` overrides possible from user content.
- [ ] LLM output is validated before being shown to other users or executed.
- [ ] No PII in prompts sent to third-party LLM APIs (or use a PII-scrubbing layer).

### Accessibility (security-adjacent)
- [ ] `axe` scan on key pages reports zero critical WCAG 2.1 AA violations.
- [ ] Sensitive controls (delete, transfer, logout) are not `role=button` on a non-focusable element.
```

**Subagent instructions:**
```markdown
## Web-App-Specific Security Review
- Run `gitleaks detect` first — fail fast on committed secrets.
- Run `semgrep ci --config p/owasp-top-ten --config p/security-audit --error` — block on findings.
- Run `snyk test --severity-threshold=high --fail-on=upgradable` (or `trivy fs --severity HIGH,CRITICAL .`).
- Run `npm audit` / `pnpm audit` / `yarn audit` (auto-detect lockfile).
- Run `zap-baseline-scan` against a running dev/staging instance ONLY if the change touches routes, auth, or input handling. Skip if no running instance.
- Review diffs manually for IDOR / BOLA patterns: any route accepting an `:id` must verify the requester owns it.
- If a tool isn't installed: `[skip: <tool> not installed]`.
- Do NOT run `zap-api-scan` against production — staging only.
```

**Gotchas:**
- DAST is slow (10–30 min) — don't run on every PR, run on staging nightly + pre-release.
- `npm audit` produces lots of false positives on dev dependencies — scope SCA to production deps.
- `semgrep` rulesets drift — pin rule versions or accept that findings change over time.

**Sources:** OWASP Top 10 2025 (owasp.org), OWASP ASVS 5.0 (May 2025), OWASP WSTG, ShieldGraph 2026 guide, Qualys 2026 breakdown, AppSec Santa tool coverage matrix (2026).

---

## mobile-app

**Profile:** OWASP MASVS (Mobile Application Security Verification Standard) — L1 minimum, L2 for regulated data.

**Tools:**
- `gitleaks`, `semgrep --config p/owasp-mobile-top-10` (if available) or `p/security-audit`
- `MobSF` (Mobile Security Framework) — automated SAST + DAST for APK/IPA
- `Frida` + `Objection` — runtime instrumentation (manual pentest territory, not per-PR)
- `mobilepkg` (nao1215) — APK/AAB/IPA package inspector with security findings as JSON/Markdown
- `Burp Suite` (manual) — for cert pinning bypass testing

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep scan*": allow
"semgrep ci*": allow
"mobsf*": allow
"mobilepkg*": allow
"frida*": ask   # runtime instrumentation, manual
"objection*": ask
"flutter analyze*": allow
"eslint*": allow
```

**Security-Checkliste:**
```markdown
## Mobile-App-Specific Security Checks (OWASP MASVS)

### MASVS-L1 (minimum, all apps handling user data)

#### Storage (MASVS-STORAGE)
- [ ] No credentials / tokens in `SharedPreferences` (Android) or `NSUserDefaults` (iOS) — use Keystore / Keychain.
- [ ] No PII in plaintext SQLite / files — encrypt at rest.
- [ ] No secrets in app binary — `gitleaks` / `mobilepkg` secrets scan clean.
- [ ] No credentials in app logs / crash reports.

#### Cryptography (MASVS-CRYPTO)
- [ ] No MD5 / SHA-1 for security-sensitive hashes.
- [ ] AES-256-GCM for symmetric encryption (not ECB).
- [ ] No hardcoded crypto keys — derive from device Keystore / Keychain.

#### Authentication (MASVS-AUTH)
- [ ] Biometric integration uses platform BiometricPrompt (Android) / LocalAuthentication (iOS), not custom.
- [ ] Session tokens expire and are refreshed server-side.
- [ ] Logout invalidates the token server-side, not just locally.

#### Network (MASVS-NETWORK)
- [ ] ATS (iOS) / NetworkSecurityConfig (Android) in strict mode — TLS 1.2+, modern ciphers only.
- [ ] No `usesCleartextTraffic` / `NSAllowsArbitraryLoads` for production domains.
- [ ] Certificate pinning for sensitive API endpoints (per threat model — not always warranted, but documented decision).
- [ ] Pinning bypass test: app refuses connection to hostile proxy CA (manual Frida test, not automated).

#### Platform interaction (MASVS-PLATFORM)
- [ ] No over-broad permission requests — minimum necessary, graceful degradation on decline.
- [ ] Exported components (`android:exported="true"`) reviewed — each has a justification.
- [ ] Deep links / URL schemes validated — no auto-execution of untrusted URLs.

#### Code quality (MASVS-CODE)
- [ ] No `eval()` / `Function()` on user input.
- [ ] No hardcoded API URLs — use config.
- [ ] ProGuard / R8 obfuscation enabled for Android release.

### MASVS-L2 (regulated data: healthcare, finance)
- [ ] Multi-layer anti-tamper (root/jailbreak detection, app integrity attestation).
- [ ] App Attest (iOS) / Play Integrity (Android) gating sensitive API operations.
- [ ] Server-side detection of compromised clients.

### MASVS-R (resilience, if client compromise has business impact)
- [ ] Anti-debugging.
- [ ] Anti-instrumentation (Frida / Objection detection).
- [ ] Tamper detection + response (silent / warning / disconnect).

### Supply chain
- [ ] `snyk test` / `trivy fs .` clean on fixable high/critical.
- [ ] SDK inventory: every third-party SDK reviewed for data-exfiltration risk.
- [ ] SBOM generated for release.
```

**Subagent instructions:**
```markdown
## Mobile-App-Specific Security Review
- Detect framework: `pubspec.yaml` → Flutter, `package.json` with `react-native` → RN, `AndroidManifest.xml` → Android native, `*.xcodeproj` → iOS native.
- Run `gitleaks detect` + `semgrep ci --config p/security-audit`.
- Run `flutter analyze` (Flutter) or `eslint .` (RN) for lint-level issues.
- Run `mobsf scan <apk-or-ipa>` if a build artifact exists — else `[skip: no built artifact]`.
- Run `mobilepkg inspect <apk-or-ipa>` for manifest + DEX secrets + WebView config findings.
- Do NOT run Frida / Objection — manual runtime instrumentation territory.
- Do NOT run real-device pentest — manual territory, runs pre-release not per-PR.
- If `mobsf` / `mobilepkg` not in PATH: `[skip: <tool> not installed]`.
```

**Gotchas:**
- ATS exceptions in `Info.plist` are subject to App Store review — justify each.
- Cert pinning can break when devs add new endpoints without updating pinning config — about 30% of apps have at least one endpoint that fails to pin (Safeguard.sh 2026 data).
- `flutter_driver` is deprecated (March 2026) — use `integration_test` for new work (overlap with testing-strategy).

**Sources:** OWASP MASVS 2.1 / MASTG (mas.owasp.org), Safeguard.sh mobile testing guide (2026), 42gears mobile security guide (2026), Appknox MAST tools (2026), SecureCodingHub 2026 developer guide, mobilepkg docs (2026).

---

## api-backend

**Profile:** OWASP API Security Top 10 (2023 edition, current as of 2026).

**Tools:**
- `gitleaks`, `semgrep --config p/owasp-top-ten --config p/security-audit`
- `snyk test` / `trivy fs .`
- `owasp-zap` — `zap-api-scan.py -f openapi -t openapi.yaml` (DAST against API spec)
- `pact-broker can-i-deploy` (contract-related but also a deploy safety check)
- `nuclei` — template-based DAST, fast, focused

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep scan*": allow
"semgrep ci*": allow
"snyk test*": allow
"trivy fs*": allow
"trivy image*": allow
"zap-api-scan*": allow
"zap.sh*": allow
"nuclei*": allow
"redocly lint*": allow
"pact-broker*": allow
"npm audit*": allow
"pip-audit*": allow
"mvn org.owasp:dependency-check*": allow
```

**Security-Checkliste:**
```markdown
## API-Backend-Specific Security Checks (OWASP API Top 10)

### API1: Broken Object Level Authorization (BOLA / IDOR)
- [ ] Every endpoint accepting an object ID (`/users/:id`, `/orders/:id`) verifies the requester owns it.
- [ ] BOLA regression tests: two authenticated users, User B cannot fetch/modify/delete User A's resource (expect 403/404, not 200).
- [ ] Use `/users/me` instead of `/users/:id` where possible — server extracts user from session/JWT.
- [ ] Cross-tenant isolation test for multi-tenant systems.

### API2: Broken Authentication
- [ ] JWT expiry ≤ 1 hour for access tokens, refresh tokens rotate on use.
- [ ] Password reset tokens are single-use + short expiry.
- [ ] Rate limiting on login + password reset + OTP endpoints.
- [ ] No `alg: "none"` JWT accepted — pin algorithms server-side.

### API3: Broken Object Property Level Authorization (mass assignment / data exposure)
- [ ] No mass-assignment: DTOs explicitly allowlist fields, not `Object.assign(req.body, entity)`.
- [ ] Response DTOs explicitly exclude sensitive fields (`password`, `secret`, `internal_id`) — no `SELECT *`.

### API4: Unrestricted Resource Consumption
- [ ] Pagination enforced on list endpoints (no `?limit=1000000`).
- [ ] Rate limiting per user + per IP.
- [ ] File upload size + count limits.
- [ ] Query timeout + max complexity (GraphQL depth limit).

### API5: Broken Function Level Authorization
- [ ] Admin endpoints have admin-only authz, not just admin routes (no "security by obscurity").
- [ ] Role checks on every endpoint, not just the route definition.

### API6: Unrestricted Access to Sensitive Business Flows
- [ ] Critical flows (purchase, ticket booking, comment post) have rate limiting + bot detection.
- [ ] No flow can be brute-forced to deplete inventory (e.g. hold-all-seats attack).

### API7: SSRF
- [ ] Outbound HTTP from user-supplied URLs rejects private IP ranges (RFC1918, link-local 169.254.x.x).
- [ ] Image / URL preview / webhook receiver reject metadata endpoints (`169.254.169.254`).

### API8: Security Misconfiguration
- [ ] No default credentials in shipped config.
- [ ] No `DEBUG=true` in production env.
- [ ] No exposed `/metrics` / `/debug` / `/swagger` endpoints in production (or auth-gated).
- [ ] CORS allowlist restrictive, not `*`.

### API9: Improper Inventory Management
- [ ] API spec (OpenAPI) covers all production endpoints.
- [ ] Deprecated API versions have a sunset date + are actually removed after.
- [ ] No "shadow APIs" — endpoints in code but not in spec, flagged by SAST.

### API10: Unsafe Consumption of APIs (third-party)
- [ ] Outbound calls to third-party APIs validate response schema — don't trust blindly.
- [ ] Outbound call allowlist — no calls to user-controlled URLs.
- [ ] Third-party API credentials in env vars, not committed.

### Universal
- [ ] `gitleaks detect` clean.
- [ ] `semgrep ci --config p/owasp-top-ten --config p/security-audit --error` exits 0.
- [ ] `snyk test --severity-threshold=high --fail-on=upgradable` clean (or `trivy fs --severity HIGH,CRITICAL .`).
- [ ] OpenAPI spec lints: `redocly lint openapi.yaml` exits 0.
- [ ] `pact-broker can-i-deploy` passes before deploy (contract + compatibility gate).
- [ ] Security smoke test after deploy: `nuclei -t <target> -t cves/2026/` (only against staging).
```

**Subagent instructions:**
```markdown
## API-Backend-Specific Security Review
- Run `gitleaks detect` first.
- Run `redocly lint openapi.yaml` — fail fast on schema drift.
- Run `semgrep ci --config p/owasp-top-ten --config p/security-audit --error`.
- Run `snyk test --severity-threshold=high --fail-on=upgradable` (or `trivy fs --severity HIGH,CRITICAL .`).
- For BOLA review: read the diff manually. Every new endpoint accepting `:id` must show an authz check. If missing — FAIL with the route path.
- Run `zap-api-scan -t openapi.yaml -f openapi` only if a staging URL is configured — skip on pure-code review.
- Run `nuclei -t <staging-url> -severity high,critical` only if staging is up.
- Do NOT run DAST against production.
- If `zap` / `nuclei` / `snyk` not installed: `[skip: <tool> not installed]`.
```

**Gotchas:**
- BOLA is the #1 API risk (OWASP API Top 10 2023, still top in 2026) — manual review of `:id` routes is mandatory, scanners miss it.
- `pact-broker can-i-deploy` is the real deploy gate, not "tests green" — check the broker.
- ZAP API scan consumes OpenAPI spec — if spec drifts from implementation, scan misses real endpoints.

**Sources:** OWASP API Security Top 10 2023 (current as of 2026), OWASP WSTG API testing, BOLA hunting guide (Decryption Digest 2026), RedTeam Worldwide BOLA guide (2026), OneUptime ZAP API guide (2026), ITNotes ZAP BOLA guide (2026).

---

## data-science

**Profile:** Data privacy + notebook injection + secret hygiene.

**Tools:**
- `gitleaks`, `semgrep --config p/python --config p/security-audit`
- `bandit -r .` (Python SAST)
- `nbconvert --to script` + review for hidden cells with secrets
- `pip-audit` / `safety check` (Python SCA)

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep scan*": allow
"bandit*": allow
"pip-audit*": allow
"safety check*": allow
"jupyter nbconvert*": allow
```

**Security-Checkliste:**
```markdown
## Data-Science-Specific Security Checks

### Secrets in notebooks
- [ ] No API keys / DB passwords hardcoded in notebook cells — `gitleaks detect` clean on `.ipynb` files too.
- [ ] No `os.environ['OPENAI_API_KEY'] = "sk-..."` assignments — use `.env` (gitignored) + `python-dotenv`.
- [ ] `nbconvert --to script notebooks/*.ipynb` + scan output for secrets.

### Data privacy
- [ ] No PII columns committed in CSV / parquet fixtures — anonymize or synthesize.
- [ ] No real customer data in notebooks committed to the repo — use sampled / synthetic.
- [ ] If real data is necessary: data-processing agreement (DPA) in place + notebook is in access-controlled env, not public repo.

### Code injection
- [ ] No `!pip install <user-input>` / `!bash <user-input>` in notebook cells.
- [ ] No `eval()` / `exec()` on DataFrame values.
- [ ] No `pickle.load()` on untrusted files — use `joblib` with `allowlist` or JSON.
- [ ] `nbconvert --execute` against a fresh kernel doesn't run arbitrary code from cell metadata.

### Dependency hygiene
- [ ] `pip-audit` exits 0 on fixable high/critical.
- [ ] `bandit -r . -ll` (medium+ severity) exits 0.
- [ ] No `requirements.txt` pinning `numpy==1.21` from 2021 — SCA check.

### Reproducibility + integrity
- [ ] Random seeds set for any stochastic transformation.
- [ ] Notebooks execute top-to-bottom without errors (`jupyter nbconvert --to notebook --execute`).
```

**Subagent instructions:**
```markdown
## Data-Science-Specific Security Review
- Run `gitleaks detect --source .` — scans `.ipynb` files too.
- Run `bandit -r . -ll` (Python SAST, medium+ severity).
- Run `pip-audit` (or `safety check`) on dependency tree.
- Run `semgrep ci --config p/python --config p/security-audit`.
- Run `jupyter nbconvert --to script notebooks/*.ipynb` and scan the generated .py files for secrets (gitleaks on output dir).
- Inspect committed data files for PII columns (manual scan — flag any `name`, `email`, `phone`, `address`, `ssn` headers).
- Do NOT execute notebooks end-to-end on every PR — slow.
```

**Gotchas:**
- `.ipynb` files are JSON with cell outputs embedded — secrets in cell output survive even after the input cell is edited. Clear outputs before commit, or use `nbstripout`.
- `pickle` files from untrusted sources are RCE vectors — never `pickle.load(open(user_file, 'rb'))`.

---

## cli-tool

**Profile:** Path injection + privilege escalation + secret hygiene.

**Tools:**
- `gitleaks`, `semgrep --config p/security-audit`
- `shellcheck` (bash static analysis)
- `bandit` (Python CLI), `semgrep p/csharp` / `p/rust` / etc.
- `bandit -r .` for Python CLIs

**Runner commands:**
```
"gitleaks detect*": allow
"semgrep scan*": allow
"shellcheck*": allow
"bandit*": allow
"cargo audit*": allow
"go vet*": allow
"govulncheck*": allow
```

**Security-Checkliste:**
```markdown
## CLI-Tool-Specific Security Checks

### Path / argument injection
- [ ] No `os.system()` / `subprocess.run(shell=True)` on user input — use `shell=False` + arg list.
- [ ] No `eval()` / `Function()` on user-provided strings.
- [ ] File paths from user input are sanitized — no `../` traversal beyond intended root (resolve + verify prefix).
- [ ] Temp files use `mktemp -d` / `tempfile.mkdtemp()` — no predictable paths.

### Privilege / environment
- [ ] No `sudo` / `chmod 777` / `chown root` in shipped scripts without documentation.
- [ ] No `setuid` / `setgid` bits set on the binary.
- [ ] No `eval $(curl ...)` patterns — fetch + validate before eval.
- [ ] Environment variables handling: no secret echoed in `--help` / `--debug` output.
- [ ] No `HOME` directory writes without user consent — respect XDG dirs.

### Secrets
- [ ] `gitleaks detect` clean.
- [ ] No API tokens / SSH keys read from CLI args (visible in `ps` / process list) — use env vars or config files.
- [ ] Config files with secrets are `0600` permission, not `0644`.

### Dependency hygiene
- [ ] `snyk test` / `trivy fs .` clean on fixable high/critical.
- [ ] `cargo audit` (Rust), `go vet` + `govulncheck` (Go), `pip-audit` (Python), `npm audit` (Node).
- [ ] Pinned dependency versions in lockfile — no `latest` / `*`.

### Exit codes (security-adjacent)
- [ ] Sensitive error messages do not leak filesystem layout (`/etc/passwd not found` vs `permission denied`).
```

**Subagent instructions:**
```markdown
## CLI-Tool-Specific Security Review
- Run `gitleaks detect` + `semgrep ci --config p/security-audit`.
- Detect stack: `*.sh` → `shellcheck *.sh`, `pyproject.toml` → `bandit -r .`, `Cargo.toml` → `cargo audit`, `go.mod` → `govulncheck ./...`.
- Manual diff review for `subprocess.run(shell=True)`, `os.system`, `eval`, `Function` patterns — fail if user input flows to any of them unsanitized.
- Manual review for path traversal: any path from CLI args must be resolved and checked against the intended root.
- If a tool isn't installed: `[skip: <tool> not installed]`.
```

**Gotchas:**
- CLI args are visible in `ps` / process list — no secrets in args, only env vars or config files.
- `shellcheck` is opinionated — tune rules to project style before failing builds.
- `setuid` CLIs are a major risk — audit and justify every one.

---

## docs-content

**Profile:** Sensitive-info leak + license compliance.

**Tools:**
- `gitleaks` (in case API keys are pasted into docs as examples)
- `cspell` / `aspell` (catches accidental sensitive strings, weak)
- Manual review for PII / internal hostnames / customer names

**Runner commands:**
```
"gitleaks detect*": allow
"cspell*": allow
"markdownlint*": allow   # already allowed by testing
"lychee*": allow          # already allowed by testing
```

**Security-Checkliste:**
```markdown
## Docs-Content-Specific Security Checks

### Sensitive info leak
- [ ] No real API keys / tokens / passwords in code examples — use placeholder (`YOUR_API_KEY`, `sk-...`).
- [ ] No real customer names / emails / internal hostnames in examples — use `example.com`, `alice@example.com`, `foo-corp`.
- [ ] No real IP addresses — use documentation ranges (192.0.2.0/24, 2001:db8::/32 — RFC 3849 / RFC 5737).
- [ ] No screenshots with real PII (faces, names, addresses, license plates) — redact or use stock.

### License compliance
- [ ] All quoted text / images from third parties are attributed + within fair use / licensed.
- [ ] No copyrighted code snippets without attribution + license compatibility notice.
- [ ] No trademarked logos / brands without permission (or covered by editorial use).

### Link safety
- [ ] No links to malware / phishing / known-bad domains (manual spot-check, `lychee` doesn't flag these).
- [ ] No link shorteners (bit.ly, tinyurl) in docs — opaque destinations are a phishing vector.

### Secret hygiene
- [ ] `gitleaks detect` clean on `.md` files too — example configs sometimes contain real secrets by accident.
- [ ] No `.env` example with real-looking values — use obviously-fake placeholders.
```

**Subagent instructions:**
```markdown
## Docs-Content-Specific Security Review
- Run `gitleaks detect` (covers `.md` files).
- Manual scan of new markdown for: real-looking API keys, customer names, internal hostnames, real IPs, real emails.
- Verify code blocks marked as examples use placeholder values, not real credentials.
- Verify any trademarked logos / brand screenshots have a documented fair-use / permission rationale.
- `cspell` / `markdownlint` already run in testing-strategy — don't duplicate.
```

**Gotchas:**
- "Example configs" in docs are a frequent source of real secret leaks — devs copy a working config, redact the key but forget the password.
- Markdown images can have URL references to internal staging environments — `lychee` will hit them, flag broken + expose internal hostnames.

---

## other-custom

Use this skeleton when the project type doesn't match any row. Run a websearch first.

**Skeleton:**

```markdown
## <PROJECT_TYPE_NAME>-Specific Security Checks

### Universal baseline (always)
- [ ] `gitleaks detect` clean.
- [ ] `semgrep ci --config p/security-audit` exits 0.
- [ ] `snyk test` / `trivy fs .` clean on fixable high/critical.

### Project-specific
- [ ] <security check 1 from websearch>
- [ ] <security check 2 from websearch>
- [ ] <project-specific invariant>
```

**Subagent instructions skeleton:**
```markdown
## <PROJECT_TYPE_NAME>-Specific Security Review
- Detect stack from <config files>.
- Run <scanner list> in order. Stop at first FAIL.
- If <tool> not in PATH: `[skip: <tool> not installed]`.
- Do NOT run <heavy/manual scan> — that is <release / pentest> territory.
```

**Gotchas to fill from websearch results:**
- (list platform-specific quirks)

**Sources:**
- (cite websearch results used)

---

## Integration with the bootstrap workflow

### Phase A (Meta-Repo Skeleton)
- After the user answers the security-risk question (Question 12), read this file.
- Pick the matching template section (or build a custom one via websearch).
- Copy its "Security-Checkliste" block into `docs/ai/security.md` (new file, replacing `<SECURITY_CHECKLIST>`).
- Copy its "Subagent instructions" block into `security-review.md` body (see `references/agent-templates.md`).
- Copy its "Runner commands" block into `<PROJECT_SECURITY_BASH_ALLOW>` in `security-review.md`.
- The `security-review.md` subagent file is always created — security review is a fixed step in the workflow, not optional.

### Phase B (Sibling-Repos)
- Each sibling that has a different project type from the meta-repo gets its own `docs/ai/security.md` with its type-specific checklist.
- Meta-repo `docs/ai/security.md` holds the universal baseline + the dominant project type.

### Workflow — when does security-review run?

The security-review subagent runs AFTER `validate` and BEFORE `review-diff`. It runs on every feature cycle, not only at release time, because:
- Secret leaks (gitleaks) and SAST findings (semgrep) are cheap to catch per-change.
- BOLA / IDOR patterns are easy to introduce in a single PR and hard to catch later.
- DAST scans (slow, 10–30 min) are skipped per-PR unless the change touches routes/auth — the subagent decides based on the diff scope, see "Subagent instructions" per project type.

The subagent reports findings; it does NOT fix them. Fixes go back to `implement-change`. Critical findings block the workflow from advancing to `review-diff`.

### When to websearch instead of using a template

Run `websearch` for `<tool-stack> security review checklist <current year> best practices` when:
1. The project type doesn't match any row in the Decision Tree.
2. The user requests a custom security approach.
3. The risk profile mentions a domain not covered by the templates (e.g. AI/LLM-specific risks not in any template — prompt injection, model exfiltration).
4. The template's "Sources" date is older than 12 months — refresh.

Summarize top-3 results into the custom skeleton, cite sources, present to user for approval before writing `docs/ai/security.md`.
