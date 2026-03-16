---
name: ontology-expander
description: Extend an existing ontology based on new notes and new discoveries.
---

# Ontology Expander

## Purpose

Extend an existing ontology based on new notes and new discoveries.

## When to use

Use after several new papers or concept notes are added.

## MCP tools

- openalex
- semanticscholar
- playwright

## Inputs

- 10 Ontology/
- 03 Concepts/
- 04 Papers/

## Workflow

1. Detect ontology gaps from recently added concepts, methods, datasets, and applications.
2. Create missing ontology nodes and connect them to parent/child/related nodes.
3. Update related topic notes or ontology MOCs if needed.

## Outputs

- Updated 10 Ontology/*.md

## Guardrails

- Expand conservatively.
- Do not create fine-grained ontology branches without evidence of repeated use.
