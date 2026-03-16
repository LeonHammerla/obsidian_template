---
name: graph-link-builder
description: Strengthen the semantic graph across topics, concepts, papers, ontology nodes, and questions.
---

# Graph Link Builder

## Purpose

Strengthen the semantic graph across topics, concepts, papers, ontology nodes, and questions.

## When to use

Use after ingestion, after concept extraction, or when the vault contains weakly connected notes.

## MCP tools

- none

## Inputs

- 01 Topics/
- 02 MOCs/
- 03 Concepts/
- 04 Papers/
- 06 Questions/
- 07 Research Ideas/
- 10 Ontology/

## Workflow

1. Review new and recently updated notes.
2. Add typed YAML links where a real semantic relationship exists.
3. Ensure every concept links upward to a topic or MOC and sideways to related concepts when justified.
4. Connect papers to concepts, methods, datasets, and authors.

## Outputs

- Updated existing notes

## Guardrails

- Do not create links just because words overlap.
- Prefer specific relation fields over generic related.
