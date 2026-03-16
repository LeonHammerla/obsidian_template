---
name: concept-extraction
description: Extract atomic concept notes from paper notes or literature reviews.
---

# Concept Extraction

## Purpose

Extract atomic concept notes from paper notes or literature reviews.

## When to use

Use after paper ingestion, after review generation, or when a large note contains mixed concepts.

## MCP tools

- none

## Inputs

- 04 Papers/
- 08 Literature Reviews/
- 03 Concepts/

## Workflow

1. Scan selected paper notes or literature reviews for repeated, high-value concepts.
2. Prefer one note per concept.
3. Create concept notes using the template.
4. Add definition, mechanism, evidence, and sources sections.
5. Link the concept back to supporting paper notes through evidence_for.

## Outputs

- 03 Concepts/*.md

## Guardrails

- Avoid creating trivial or duplicate concepts.
- Prefer strengthening an existing note over spawning near-duplicates.
