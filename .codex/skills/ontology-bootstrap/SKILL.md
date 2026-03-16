---
name: ontology-bootstrap
description: Build the first-pass ontology of the field from SOURCE.md and early research discovery.
---

# Ontology Bootstrap

## Purpose

Build the first-pass ontology of the field from SOURCE.md and early research discovery.

## When to use

Use after source-topic-analysis or whenever a new topic area needs an ontology scaffold.

## MCP tools

- openalex
- semanticscholar
- playwright

## Inputs

- SOURCE.md
- 01 Topics/
- 99 Templates/Ontology.md

## Workflow

1. Start from SOURCE.md and the current topic note.
2. Use openalex and semanticscholar to identify recurring concepts, methods, datasets, tools, theories, and applications.
3. Use playwright to consult Wikipedia or other broad overview pages for category structure when helpful.
4. Group findings into ontology categories: field, subfield, concept, method, tool, dataset, theory, problem, metric, application.
5. Create ontology notes in 10 Ontology with parent/child/related links.
6. Create a top-level ontology MOC or index note if missing.

## Outputs

- 10 Ontology/*.md
- 02 MOCs/MOC - Ontology - ...

## Guardrails

- Create a small, high-confidence scaffold first.
- Prefer stubs with correct structure over long speculative notes.
- Do not overfit the ontology to one paper.
