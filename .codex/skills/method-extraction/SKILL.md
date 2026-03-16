---
name: method-extraction
description: Extract methods from papers and represent them consistently in ontology and concept notes.
---

# Method Extraction

## Purpose

Extract methods from papers and represent them consistently in ontology and concept notes.

## When to use

Use when a cluster of papers relies on specific methods or evaluation procedures.

## MCP tools

- papermcp
- openalex

## Inputs

- 04 Papers/
- 10 Ontology/
- 03 Concepts/

## Workflow

1. Identify methods mentioned across paper notes.
2. Create or update ontology nodes for methods.
3. Create concept notes only when a method merits atomic note treatment.
4. Link papers to method nodes through about/applies_to as appropriate.

## Outputs

- 10 Ontology/*.md
- 03 Concepts/*.md optional

## Guardrails

- Keep method names canonical and stable.
- Do not duplicate method nodes and concept notes without need.
