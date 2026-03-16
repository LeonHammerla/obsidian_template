---
name: dataset-detection
description: Identify datasets, benchmarks, and evaluation corpora from papers and reviews.
---

# Dataset Detection

## Purpose

Identify datasets, benchmarks, and evaluation corpora from papers and reviews.

## When to use

Use when papers frequently mention datasets or benchmarks relevant to the vault.

## MCP tools

- papermcp
- openalex
- semanticscholar

## Inputs

- 04 Papers/
- 10 Ontology/

## Workflow

1. Scan paper notes for named datasets and benchmarks.
2. Create or update ontology notes with category dataset or metric when appropriate.
3. Link papers and methods to the datasets they use.

## Outputs

- 10 Ontology/*.md

## Guardrails

- Use consistent naming.
- Do not create dataset notes for one-off or unclear mentions.
