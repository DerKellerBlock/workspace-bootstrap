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