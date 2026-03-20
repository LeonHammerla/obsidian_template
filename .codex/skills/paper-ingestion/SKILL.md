---
name: paper-ingestion
description: Create or update a structured paper note from source metadata and full text when available.
---

# Paper Ingestion

## Purpose

Create or update a structured paper note from source metadata and full text when available.

## When to use

Use when a paper has been selected for ingestion from the discovery queue or an existing note references it.

## MCP tools

- arxiv
- papermcp
- semanticscholar
- openalex

## Inputs

- 04 Papers/
- 99 Templates/Paper.md
- 00 Inbox/Discovery Queue - ...

## Workflow

1. Check whether the paper already exists in 04 Papers.
2. Retrieve metadata and identifiers from semanticscholar/openalex/arxiv as available.
3. Retrieve the abstract and full text or PDF when available via arxiv or papermcp.
4. Create or update the paper note using the template.
5. Populate metadata first, then summary sections conservatively.
6. Link obvious related concepts if they already exist.

## Outputs

- 04 Papers/*.md

## Guardrails

- Never summarize from title alone.
- Prefer metadata -> abstract -> full text.
- Leave missing fields blank.
- Always wrap all YAML string values in double quotes.
