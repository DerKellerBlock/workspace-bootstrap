> Quelle: https://www.agentic-dev.org/en/handbook/framework/spec-driven-development
> Abruf: 2026-07-06

# Spec-Driven Development — agentic-dev.org Handbook

## Kern-Prinzipien

- Specs sind maschinenlesbare, deterministische Verträge zwischen Menschen
  und Agenten
- 3 Minimum-Assets pro Live Spec:
  1. Behavioral Contract (Verhalten, Inputs, Outputs, Edge Cases)
  2. System Constitution (System Prompt, Constraints, Coding Standards)
  3. Actionable Task Map (dekomponierte, geordnete Implementierungsschritte)
- Live Spec = versioniert, modular, executable, evolving
- Continuous Development Loop (CDL) = agentic Evolution von CI/CD mit
  Spec-Injection, automatischem Context-Assembly, Eval Harness als
  Quality Gate

## Relevanz für uns

- Bestätigt unsere Spec+Plan-Konvention (Behavioral Contract + Actionable Task Map)
- System Constitution = unsere AGENTS.md + docs/ai/best-practices.md
- Modular = unsere `docs/issues/<task-id>/`-Struktur pro Task
- Versioniert in Git = bereits erfüllt

## Alternative Frameworks (genannt im Artikel)

- BMAD Method
- GitHub Spec Kit
- Tessl

Alle teilen das Kernprinzip: Agenten brauchen strukturierte, maschinenlesbare
Eingaben für verlässliche Ausgaben.
