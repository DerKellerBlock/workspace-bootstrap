# Workspace Scripts Reference

Templates für `workspace_check.sh` und `workspace_status.sh`. Generisch gehalten, anpassbar an beliebige Workspaces. Wird in **Phase A** (Erstellung) und **Phase C** (Finalisierung) verwendet.

Platzhalter:
- `<WORKSPACE_NAME>` — Workspace-Name
- `<META_REPO_NAME>` — Meta-Repo-Name
- `<REPO_ENTRIES>` — Python-Dict-Liste der Repos für das Fallback-Manifest (siehe unten)
- `<ALLOWED_ENTRIES>` — Komma-getrennte erlaubte Top-Level-Einträge pro Sibling (Skeleton-Constraint)

---

## Voraussetzungen

`workspace_check.sh` und `workspace_status.sh` versuchen, `workspace.yml` mit PyYAML (`import yaml`) zu parsen. Falls PyYAML nicht installiert ist, fallen beide Skripte automatisch auf das Fallback-Manifest (`FALLBACK_REPOS`) zurück, das hardcodierte Repos-Einträge enthält.

**Optionale Installation:**
```bash
pip3 install pyyaml
```

Ohne PyYAML funktionieren die Skripte, aber das Fallback-Manifest muss dann manuell gepflegt werden (bei neuen Siblings ergänzt werden).

---

## 1. workspace_check.sh

```bash
#!/usr/bin/env bash
# workspace_check.sh — Validierung des <WORKSPACE_NAME>-Workspace-Zustands
#
# Parst workspace.yml, prüft alle Repos (path_exists, is_git_repo, has_readme,
# has_agents_md, has_workspace_yml im Meta), validiert JSON (opencode.json) und
# bash-Syntax der Scripts.
#
# Skeleton-Constraint: Siblings dürfen im Setup-Zustand nur README/AGENTS/docs
# enthalten — siehe check_sibling_only_readme_agents. Diese Constraint ist
# Phase-B-only und MUSS gelockert werden, sobald Siblings echte Content-Dateien
# erhalten.
#
# Exit 0 = PASS, Exit 1 = FAIL.

set -uo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
META_DIR="$(cd "$SCRIPT_DIR/.." && pwd)"
WORKSPACE_YML="$META_DIR/workspace.yml"

PASS=0
FAILURES=()

# --- Fallback-Manifest (falls workspace.yml fehlt oder nicht parsebar) ---
# Format: Python-Dict-Liste. paths relativ zum Meta-Repo.
FALLBACK_REPOS=$(cat <<'PY'
[
  <REPO_ENTRIES>
]
PY
)

# Beispielformat für <REPO_ENTRIES>:
# {"name": "<META_REPO_NAME>", "role": "meta", "path": "."},
# {"name": "<SIBLING_1>",      "role": "sibling", "path": "../<SIBLING_1>"},

# --- Repos aus workspace.yml parsen (oder Fallback) ---
parse_repos() {
  if [[ ! -f "$WORKSPACE_YML" ]]; then
    echo "$FALLBACK_REPOS"
    return
  fi
  python3 - "$WORKSPACE_YML" <<'PY'
import sys, yaml, json
try:
    data = yaml.safe_load(open(sys.argv[1]))
    repos = data.get("repos", []) if isinstance(data, dict) else []
    out = []
    for r in repos:
        out.append({"name": r["name"], "role": r["role"], "path": r["path"]})
    print(json.dumps(out))
except Exception:
    print("[]")
PY
}

REPOS_JSON="$(parse_repos)"

if [[ -z "$REPOS_JSON" || "$REPOS_JSON" == "[]" ]]; then
  echo "FAIL: workspace.yml nicht gefunden oder leer und kein Fallback."
  exit 1
fi

# Erlaubte Top-Level-Einträge pro Sibling (Skeleton-Phase-B-Constraint).
# Diese Liste MUSS gelockert werden, sobald Siblings echte Content-Dateien erhalten.
SIBLING_ALLOWED_ENTRIES="README.md AGENTS.md docs LICENSE .gitignore .gitattributes .git"

# --- Hilfsfunktionen ---
check_path_exists() {
  local name="$1"; local path="$2"
  local abs
  abs="$(cd "$META_DIR" && cd "$path" 2>/dev/null && pwd)" || true
  if [[ -z "$abs" || ! -d "$abs" ]]; then
    FAILURES+=("[$name] path_exists FAIL — Pfad '$path' nicht gefunden")
    return 1
  fi
  return 0
}

check_is_git_repo() {
  local name="$1"; local path="$2"
  local abs
  abs="$(cd "$META_DIR" && cd "$path" 2>/dev/null && pwd)" || true
  if [[ ! -d "$abs/.git" ]]; then
    FAILURES+=("[$name] is_git_repo FAIL — kein .git-Verzeichnis")
    return 1
  fi
  return 0
}

check_has_readme() {
  local name="$1"; local path="$2"
  local abs
  abs="$(cd "$META_DIR" && cd "$path" 2>/dev/null && pwd)" || true
  if [[ ! -f "$abs/README.md" ]]; then
    FAILURES+=("[$name] has_readme FAIL — README.md fehlt")
    return 1
  fi
  return 0
}

check_has_agents_md() {
  local name="$1"; local path="$2"
  local abs
  abs="$(cd "$META_DIR" && cd "$path" 2>/dev/null && pwd)" || true
  if [[ ! -f "$abs/AGENTS.md" ]]; then
    FAILURES+=("[$name] has_agents_md FAIL — AGENTS.md fehlt")
    return 1
  fi
  return 0
}

check_has_workspace_yml() {
  # Nur Meta-Repo benötigt workspace.yml
  local name="$1"; local path="$2"
  local abs
  abs="$(cd "$META_DIR" && cd "$path" 2>/dev/null && pwd)" || true
  if [[ ! -f "$abs/workspace.yml" ]]; then
    FAILURES+=("[$name] has_workspace_yml FAIL — workspace.yml fehlt im Meta")
    return 1
  fi
  return 0
}

# Skeleton-Constraint: Siblings dürfen nur die erlaubten Top-Level-Einträge
# enthalten. Phase-B-only — MUSS gelockert werden, sobald Siblings echte
# Content-Dateien erhalten.
check_sibling_only_readme_agents() {
  local name="$1"; local path="$2"
  local abs
  abs="$(cd "$META_DIR" && cd "$path" 2>/dev/null && pwd)" || true
  if [[ ! -d "$abs" ]]; then
    return 0  # path_exists Fehler bereits gemeldet
  fi
  local violations=()
  while IFS= read -r entry; do
    [[ -z "$entry" ]] && continue
    local allowed=0
    for a in $SIBLING_ALLOWED_ENTRIES; do
      if [[ "$entry" == "$a" ]]; then
        allowed=1; break
      fi
    done
    if [[ "$allowed" -eq 0 ]]; then
      violations+=("$entry")
    fi
  done < <(cd "$abs" && ls -A1 2>/dev/null)
  if (( ${#violations[@]} > 0 )); then
    FAILURES+=("[$name] sibling_only_readme_agents FAIL — unerlaubte Top-Level-Einträge: ${violations[*]}")
    return 1
  fi
  return 0
}

check_opencode_json() {
  local oc="$META_DIR/.opencode/opencode.json"
  if [[ -f "$oc" ]]; then
    if ! python3 -m json.tool "$oc" >/dev/null 2>&1; then
      FAILURES+=("[opencode] JSON invalid — .opencode/opencode.json nicht parsebar")
      return 1
    fi
  fi
  return 0
}

check_scripts_syntax() {
  local s
  for s in "$META_DIR"/scripts/*.sh; do
    [[ -f "$s" ]] || continue
    if ! bash -n "$s"; then
      FAILURES+=("[scripts] syntax FAIL — $(basename "$s")")
      return 1
    fi
  done
  return 0
}

# Prueft, dass jeder Primary-Agent (.opencode/agents/*.md mit mode: primary)
# eine permission.task-Sektion hat und deren allow-Regeln gegen die echten
# Subagent-Dateinamen (Dateiname ohne .md) matchen. Wildcards via fnmatch.
#
# Hintergrund: allow-Regeln muessen den vollen Subagent-Namen (z.B.
# "plan-change") oder ein passendes Wildcard-Pattern (z.B. "plan-*")
# enthalten. Abgekuerzte Namen wie "plan" matchen NICHT den Subagent
# "plan-change" -> *:deny gewinnt -> Task-Aufrufe werden geblockt und
# der Orchestrator kann keine Subagents mehr aufrufen.
# Vgl. Live-Fix 2026-06-27 im video-blog Workspace (Fehlerklasse:
# abgekuerzte Task-Permission-Namen).
# OpenCode-Doku: https://opencode.ai/docs/agents#task-permissions
# ("last matching rule wins").
check_opencode_agent_task_permissions() {
  local agents_dir="$META_DIR/.opencode/agents"
  [[ -d "$agents_dir" ]] || return 0

  local out
  out="$(python3 - "$agents_dir" <<'PYCHECK'
import sys, re, fnmatch
from pathlib import Path

agents_dir = Path(sys.argv[1])

def parse_frontmatter(path):
    txt = path.read_text()
    m = re.match(r"^---\n(.*?)\n---\n", txt, re.DOTALL)
    if not m:
        return None
    fm = m.group(1)
    in_task = False
    task_rules = {}
    mode = None
    task_indent = None
    for line in fm.splitlines():
        if re.match(r"^mode:\s*primary\s*$", line):
            mode = "primary"
            continue
        mt = re.match(r"^(\s*)task:\s*$", line)
        if mt:
            in_task = True
            task_indent = len(mt.group(1))
            continue
        if in_task:
            m = re.match(r"^(\s*)(\S.*)$", line)
            if not m:
                continue
            indent = len(m.group(1))
            if indent <= task_indent:
                in_task = False
                continue
            kv = re.match(r"^\s+([^:]+):\s*(\S+)\s*$", line)
            if kv:
                key = kv.group(1).strip().strip("\"'")
                action = kv.group(2).strip().strip("\"'")
                task_rules[key] = action
    return {"mode": mode, "task_rules": task_rules}

all_files = sorted(f for f in agents_dir.glob("*.md"))
real_subagents = []
primary_agents = []
for f in all_files:
    fm = parse_frontmatter(f)
    if fm is None:
        continue
    if fm["mode"] == "primary":
        primary_agents.append((f, fm))
    else:
        real_subagents.append(f.stem)

for f, fm in primary_agents:
    rules = fm.get("task_rules", {})
    if not rules:
        print(f"[{f.name}] hat keine permission.task-Sektion - Task-Tool-Aufrufe ohne eigene Regeln greifen auf globale Permission zurueck; empfohlen wird eine explizite Default-Deny + allow-Liste.")
        continue
    allowed_patterns = [p for p, a in rules.items() if a == "allow"]
    missing = [s for s in real_subagents
               if not any(fnmatch.fnmatchcase(s, pat) for pat in allowed_patterns)]
    for s in missing:
        print(f"[{f.name}] task-permission allow-Regeln matchen NICHT den Subagent '{s}'. Erlaubte Patterns: {', '.join(allowed_patterns) or '(keine)'}. Wirkung: *:deny gewinnt fuer diesen Subagent.")
    suspicious = [p for p in allowed_patterns
                  if "-" not in p and "*" not in p and "?" not in p and len(p) <= 8]
    for p in suspicious:
        print(f"[{f.name}] task-permission allow-Regel '{p}' sieht abgekuerzt aus (kein '-' und kein Wildcard, <=8 Zeichen). Subagent-Dateinamen sind i.d.R. <name>-<rolle>; allow-Regeln muessen den vollen Namen oder ein Wildcard-Pattern wie '<name>-*' enthalten.")
PYCHECK
)"

  if [[ -n "$out" ]]; then
    while IFS= read -r line; do
      [[ -z "$line" ]] && continue
      FAILURES+=("$line")
    done <<< "$out"
  else
    echo "OK: opencode agent task-permissions match subagent files"
  fi
}

# --- Alle Repos iterieren ---
iter_repos_python() {
  python3 -c "
import json, sys
data = json.loads('''$REPOS_JSON''')
for r in data:
    print(f\"{r['name']}|{r['role']}|{r['path']}\")
"
}

while IFS='|' read -r name role path; do
  [[ -z "$name" ]] && continue
  check_path_exists "$name" "$path" || true
  check_is_git_repo "$name" "$path" || true
  check_has_readme "$name" "$path" || true
  check_has_agents_md "$name" "$path" || true
  if [[ "$role" == "meta" ]]; then
    check_has_workspace_yml "$name" "$path" || true
  else
    check_sibling_only_readme_agents "$name" "$path" || true
  fi
done < <(iter_repos_python)

check_opencode_json || true
check_scripts_syntax || true
check_opencode_agent_task_permissions || true

# --- Ergebnis ausgeben ---
if (( ${#FAILURES[@]} == 0 )); then
  echo "WORKSPACE CHECK: PASS (exit 0)"
  exit 0
else
  echo "WORKSPACE CHECK: FAIL (exit 1)"
  for f in "${FAILURES[@]}"; do
    echo "  - $f"
  done
  exit 1
fi
```

### Hinweise zu `workspace_check.sh`

- **`check_opencode_agent_task_permissions`** ist ein **zwingend erforderlicher Check** gegen eine Fehlerklasse, die den gesamten Subagent-gesteuerten Workflow lahmlegt: erlaubte Task-Regeln muessen den **vollen Subagent-Namen** (z.B. `plan-change`) oder ein **Wildcard-Pattern** (z.B. `plan-*`) enthalten. Abgekuerzte Namen wie `plan` matchen via OpenCode-Pattern-Matching NICHT den Subagent `plan-change` → die `*: deny`-Regel gewinnt ("last matching rule wins", OpenCode-Doku `docs/agents#task-permissions`) → Task-Tool-Aufrufe werden geblockt. Der Check validiert zwei Bedingungen:
    1. Jeder echte Subagent-Dateiname wird von mind. einer allow-Regel gematcht (Wildcard-aware via `fnmatch`).
    2. Allow-Regeln ohne `-` und ohne Wildcard und ≤8 Zeichen werden als WARN markiert (Frühwarnung für abgekürzte Namen).
- `SIBLING_ALLOWED_ENTRIES` ist eine **Phase-B-only Constraint**. Sobald Siblings echte Content-Dateien erhalten (Content-Phase), muss diese Liste erweitert oder der Check ganz entfernt werden. Im Setup-Plan als Known-Issue dokumentieren.
- `workspace.yml` muss als YAML geparst werden können. Fallback ist das inline-Python-Manifest `FALLBACK_REPOS`.
- Exit-Codes sind verbindlich: `0` = PASS, `1` = FAIL.

---

## 2. workspace_status.sh

```bash
#!/usr/bin/env bash
# workspace_status.sh — Status-Tabelle aller Repos im <WORKSPACE_NAME>-Workspace
#
# Parst workspace.yml, gibt Tabelle mit NAME, ROLE, PATH, EXISTS, GIT, BRANCH,
# DIRTY aus. Verwendet resolve_path() mit cd + pwd für saubere absolute Pfade.

set -uo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
META_DIR="$(cd "$SCRIPT_DIR/.." && pwd)"
WORKSPACE_YML="$META_DIR/workspace.yml"

FALLBACK_REPOS=$(cat <<'PY'
[
  <REPO_ENTRIES>
]
PY
)

parse_repos() {
  if [[ ! -f "$WORKSPACE_YML" ]]; then
    echo "$FALLBACK_REPOS"
    return
  fi
  python3 - "$WORKSPACE_YML" <<'PY'
import sys, yaml, json
try:
    data = yaml.safe_load(open(sys.argv[1]))
    repos = data.get("repos", []) if isinstance(data, dict) else []
    out = []
    for r in repos:
        out.append({"name": r["name"], "role": r["role"], "path": r["path"]})
    print(json.dumps(out))
except Exception:
    print("[]")
PY
}

# Saubere absolute Pfadauflösung — KEINE rohen ../-Pfade ausgeben.
# Verhindert zerrissene Pfade wie /Users/.../meta/../assets.
resolve_path() {
  local rel="$1"
  local abs
  abs="$(cd "$META_DIR" && cd "$rel" 2>/dev/null && pwd)" || true
  echo "$abs"
}

REPOS_JSON="$(parse_repos)"

iter_repos_python() {
  python3 -c "
import json
data = json.loads('''$REPOS_JSON''')
for r in data:
    print(f\"{r['name']}|{r['role']}|{r['path']}\")
"
}

# Header
printf "%-25s %-10s %-55s %-8s %-5s %-15s %-8s\n" \
  "NAME" "ROLE" "PATH" "EXISTS" "GIT" "BRANCH" "DIRTY"
printf "%-25s %-10s %-55s %-8s %-5s %-15s %-8s\n" \
  "$(printf '%.0s-' {1..25})" \
  "$(printf '%.0s-' {1..10})" \
  "$(printf '%.0s-' {1..55})" \
  "$(printf '%.0s-' {1..8})" \
  "$(printf '%.0s-' {1..5})" \
  "$(printf '%.0s-' {1..15})" \
  "$(printf '%.0s-' {1..8})"

while IFS='|' read -r name role relpath; do
  [[ -z "$name" ]] && continue
  abs="$(resolve_path "$relpath")"
  exists="no"
  git="no"
  branch="-"
  dirty="-"
  if [[ -n "$abs" && -d "$abs" ]]; then
    exists="yes"
    if [[ -d "$abs/.git" ]]; then
      git="yes"
      branch="$(cd "$abs" && git rev-parse --abbrev-ref HEAD 2>/dev/null || echo '?')"
      if [[ -n "$(cd "$abs" && git status --porcelain 2>/dev/null)" ]]; then
        dirty="yes"
      else
        dirty="no"
      fi
    fi
  fi
  printf "%-25s %-10s %-55s %-8s %-5s %-15s %-8s\n" \
    "$name" "$role" "${abs:-missing}" "$exists" "$git" "$branch" "$dirty"
done < <(iter_repos_python)
```

### Hinweise zu `workspace_status.sh`

- `resolve_path()` ist zentral: nie rohe `../`-Pfade ausgeben — immer `cd + pwd` auflösen.
- Die Tabelle muss alle Repos abdecken. Fehlende Repos zeigen `EXISTS=no`.

---

## 3. Beispiel-Ausgaben

### workspace_check.sh — PASS

```
$ ./scripts/workspace_check.sh
WORKSPACE CHECK: PASS (exit 0)
```

### workspace_check.sh — FAIL (Phase A, Siblings noch nicht angelegt — erwartet!)

```
$ ./scripts/workspace_check.sh
WORKSPACE CHECK: FAIL (exit 1)
  - [<SIBLING_1>] path_exists FAIL — Pfad '../<SIBLING_1>' nicht gefunden
  - [<SIBLING_2>] path_exists FAIL — Pfad '../<SIBLING_2>' nicht gefunden
```

Diese FAILs sind in Phase A **erwartet** und müssen im Setup-Plan als Known-Issue dokumentiert werden.

### workspace_status.sh — alle Repos vorhanden

```
$ ./scripts/workspace_status.sh
NAME                      ROLE       PATH                                                   EXISTS   GIT   BRANCH          DIRTY
------------------------- ---------- ------------------------------------------------------ -------- ----- --------------- --------
<meta>                    meta       /Users/.../work/<WORKSPACE_NAME>/<META_REPO_NAME>     yes      yes   main            no
<sibling_1>               sibling    /Users/.../work/<WORKSPACE_NAME>/<SIBLING_1>           yes      yes   main            no
<sibling_2>               sibling    /Users/.../work/<WORKSPACE_NAME>/<SIBLING_2>           yes      yes   main            no
```

### workspace_status.sh — Sibling fehlt

```
NAME                      ROLE       PATH                                                   EXISTS   GIT   BRANCH          DIRTY
------------------------- ---------- ------------------------------------------------------ -------- ----- --------------- --------
<meta>                    meta       /Users/.../work/<WORKSPACE_NAME>/<META_REPO_NAME>     yes      yes   main            no
<sibling_1>               sibling    /Users/.../work/<WORKSPACE_NAME>/<SIBLING_1>           yes      yes   main            no
<sibling_2>               sibling    missing                                                no       no    -               -
```

---

## Platzhalter-Erläuterungen

- `<REPO_ENTRIES>` — Eine Python-kompatible Liste von Dicts. Beispiel:
  ```
  {"name": "<META_REPO_NAME>", "role": "meta", "path": "."},
  {"name": "video",             "role": " sibling", "path": "../video"},
  {"name": "audio",             "role": "sibling", "path": "../audio"}
  ```
  Achtung: Strings escapen, Commata am Ende OK (Python erlaubt das).
- `<ALLOWED_ENTRIES>` — Falls `SIBLING_ALLOWED_ENTRIES` projektspezifisch erweitert werden muss. Standard:
  ```
  README.md AGENTS.md docs LICENSE .gitignore .gitattributes .git
  ```

---

## Wartungs-Hinweise

- Nach Phase B (Siblings angelegt) MUSS die `check_sibling_only_readme_agents` Constraint gelockert werden. Entweder die Liste `SIBLING_ALLOWED_ENTRIES` erweitern oder den Check entfernen. Als ADR dokumentieren.
- `workspace.yml` ist Source of Truth. Wenn neue Siblings hinzukommen, dort eintragen — nicht im Fallback-Manifest.
- Nach Updates der Skripte IMMER `bash -n scripts/*.sh` ausführen, um Syntax zu prüfen.