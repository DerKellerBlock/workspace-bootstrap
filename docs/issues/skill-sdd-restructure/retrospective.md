# Retrospektive: Skill SDD Restructure

> **Task-ID:** skill-sdd-restructure
> **Datum:** 2026-07-06
> **Spec:** docs/issues/skill-sdd-restructure/spec.md
> **Plan:** docs/issues/skill-sdd-restructure/plan.md

## Ziel

Den `workspace-bootstrap`-Skill von flacher `docs/superpowers/`-Struktur
auf issue-zentrierte `docs/issues/<task-id>/`-Struktur umstellen. Kompletter
Bruch für neue Projekte; alte Projekte unangetastet. Plus `docs/ai/open-work.md`
als zentraler Index und Context-Loading-Rules für selektives Laden.

## Was lief gut

- **Recherche vor Design**: 4 Quellen (agentic-dev.org, jduncan.io, GitHub
  Spec Kit, flowspec) ergaben ein klares Bild, ohne Raterei. Die
  `context/`-Abschnitte mit den Quellen-Zusammenfassungen sind ein gutes
  Beispiel für die neue Konvention.
- **Spec + Plan vor Implementierung**: Die 425-Zeilen-Spec mit
  Akzeptanzkriterien war das Sicherheitsnetz. Der 145-Zeilen-Plan mit 7
  Tasks und Verify-Schritten machte die Implementierung sequenziell und
  nachvollziehbar.
- **Noah-Entscheidungen eingeholt**: 4 Open Questions vorab, klare
  Entscheidungen, dann zügige Implementierung ohne Rückfragen.
- **Task-für-Task mit Verify**: Jeder Task hatte einen Verify-Schritt, der
  vor dem nächsten Task bestätigt wurde. Kein Task musste zurückgerollt
  werden.
- **Skill nutzt eigene Konvention**: Spec + Plan + context/ liegen in
  `docs/issues/skill-sdd-restructure/` — das ist gleichzeitig das erste
  Beispiel für die neue Struktur. Dogfooding.

## Was überraschend war

- **Wenige Widerstände beim Umbau**: 7 Tasks in 8 Dateien, ~328 insertions
  / 90 deletions. Der Skill war größer (386 + 4659 = 5045 Zeilen), aber
  die Pfad-Referenzen waren gut lokalisierbar (grep-findebar). Keine
  versteckten Pfade in Code-Snippets.
- **workspace-scripts.md braucht keine Änderung**: Prüft Repo-Struktur,
  nicht Docs-Struktur. testing-strategy / security-templates ebenfalls
  unangetastet — sie sind projekttyp-spezifisch, nicht struktur-spezifisch.
- **2 verbleibende `docs/superpowers`-Referenzen in SKILL.md sind korrekt**:
  Eine beschreibt die alte Struktur als Kontrast („flachen
  `docs/superpowers/`-Struktur. Pro Task..."), — die andere in der
  Lessons-Learned-Historie-Markierung. Beide sind kontextuell korrekt und
  als Historie markiert.

## Was nicht so gut lief

- **TodoWrite-Tool hatte JSON-Schema-Fehler bei Quotes**: Zweimal
  SchemaError wegen fehlender Quotes im JSON. Kosmetisch, aber
  Unterbrechung im Flow. Workaround: manuelle JSON-Escaping-Prüfung.
- **Kein automatisierter Test des Skills**: Der Skill ist ein
  Markdown-Templates-System, kein Code. „Skill bleibt funktionsfähig" war
  ein mentaler Test (Akzeptanzkriterium), kein automatisierter. Ein
  echter Test-Bootstrap (neues Projekt aufsetzen) wurde nicht
  durchgeführt — wäre ein guter Follow-up, aber Noah hat es visuell
  abgenommen.

## Lessons Learned

1. **Spec-Driven Development funktioniert** — die Spec mit
   Akzeptanzkriterien war das Sicherheitsnetz. Der Plan mit 7 Tasks +
   Verify-Schritten machte die Implementierung vorhersehbar. Keine
   Überraschungen, kein Refactoring nötig.
2. **Recherche-Quellen im `context/`-Ordner sind Gold wert** — die 3
   context-Dateien (agentic-dev, jduncan, github-spec-kit) sind
   Referenzmaterial für zukünftige Skill-Weiterentwicklungen. Sie
   bleiben im Repo und sind von zukünftigen Agenten lesbar.
3. **Kompletter Bruch ist besser als Migration** — die Entscheidung,
   alte Projekte unangetastet zu lassen und nur neue Projekte auf die
   neue Struktur umzustellen, war richtig. Keine Migrations-Skripte,
   keine kaputten Verweise in alten Projekten.
4. **Context-Loading-Rules sind die wichtigste Neuerung** — nicht die
   Ordnerstruktur selbst, sondern die Regel „Agent lädt nur den
   Task-Ordner, nicht alle Issues" ist der Hebel für kleine Context
   Windows. Die Struktur ermöglicht es, die Regel operationalisiert es.

## Was beim nächsten Mal anders

- **Automatisierten Test-Bootstrap durchführen**: Nach dem Umbau einen
  Mini-Workspace bootstrapen (z.B. „test-workspace" mit 1 Sibling) und
  verifizieren, dass die neue Struktur tatsächlich erzeugt wird. Das
  wäre ein echter Funktionstest statt mentaler Abnahme.
- **Subagent-Prompts testen**: Die geänderten Subagent-Templates wurden
  nicht in einer echten OpenCode-Session getestet. Ein kurzer Smoke-Test
  (Orchestrator startet, ruft plan-change, dieser schreibt spec.md +
  plan.md in `docs/issues/<task-id>/`) wäre wertvoll.
- **Migration-Notes für alte Projekte**: Wenn Noah später alte Projekte
  (Knowledge Hub, nak-hopper-game, video-blog) auf die neue Struktur
  migrieren will, wäre ein Migrations-Spec nötig. Jetzt nicht relevant,
  aber als Follow-up dokumentieren.

## Follow-up Kandidaten

1. **Test-Bootstrap**: Mini-Workspace mit der neuen Struktur bootstrappen
   (echter Funktionstest)
2. **Knowledge Hub Migration**: Falls Noah die alte `docs/superpowers/`-
   Struktur im Knowledge Hub auf `docs/issues/` migrieren will (nicht
   empfohlen jetzt, aber möglich)
3. **`context/`-Extraktion automatisieren**: aktuell manuell durch
   `plan-change`-Subagent. Könnte später durch ein Template-Snippet
   unterstützt werden, das die relevanten Abschnitte aus `docs/ai/`
   extrahiert.

## Unsicherheiten / Open Points

- **Keine** — alle 4 Open Questions von Noah beantwortet, alle 7 Tasks
  abgeschlossen, alle Verify-Schritte bestanden.

## Referenzen

- Spec: `docs/issues/skill-sdd-restructure/spec.md`
- Plan: `docs/issues/skill-sdd-restructure/plan.md`
- Context: `docs/issues/skill-sdd-restructure/context/` (3 Quellen)
- Commit: fb71f0f
