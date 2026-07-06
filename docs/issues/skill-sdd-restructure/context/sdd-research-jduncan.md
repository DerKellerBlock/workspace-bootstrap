> Quelle: https://jduncan.io/blog/2025-11-01-spec-driven-development/
> Abruf: 2026-07-06

# 43-Agent-System mit backlog.md — jduncan.io

## Kern-Erkenntnisse

43 spezialisierte AI-Agenten über 3 Repos. Haben versehentlich SDD gemacht
(CLAUDE.md = Project-Spec, .claude/agents/*.md = Identity-Specs, Workflow-Docs
= Task-Specs).

## 5 Verbesserungen identifiziert

1. **CLAUDE.md in fokussierte Sektionen aufteilen** — statt 200-Zeilen-Monolith
   mehrere thematische Dateien
2. **Feature-Spec-Template** — `specs/features/_template.md` für neue Features
3. **backlog.md in allen Repos** — zentraler Index für Spec-Verbesserungen
4. **Test-Writing-Agent separat von Implementierung** — verhindert
   Confirmation Bias
5. **Context-Window-Optimierung im Agent-Routing** — Agenten laden nur
   relevante Specs, nicht alle

## Relevant für uns

- **backlog.md-Pattern** (Nr. 3) → unsere `docs/ai/open-work.md`
- **Context-Loading-Rules** (Nr. 5, „Muster 1") → unsere selektive
  Task-Ordner-Ladung
- **Feature-Spec-Template** (Nr. 2) → unsere `spec.md`-Template

## backlog.md-Beispiel aus dem Artikel

```markdown
# Specification Backlog

## High Priority

### Content Publishing Workflow
- [ ] Add LinkedIn API integration
- [ ] Implement automatic image resizing for social previews

### Agent Improvements
- [ ] seo-specialist: Integrate GA4 keyword performance data
```

## Context-Loading-Rules-Beispiel

```
## Agent Context Loading Rules

When invoking agents, load ONLY relevant specs:

- content-publishing-specialist:
  - workflows/publishing.md
  - blog configuration
  - content integrity rules

- seo-specialist:
  - products.md (for brand voice)
  - SEO guidelines
  - Analytics access
```

Das reduziert Context-Window-Verbrauch um 60-70%.

## Was wir NICHT übernehmen

- Test-Writing-Agent (überdimensioniert für Solo-Hub)
- CLAUDE.md-Aufteilung (wir haben AGENTS.md + docs/ai/ bereits modular)
