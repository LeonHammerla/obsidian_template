---
name: citation-map-updater
description: Refresh citation map, cluster, and influence notes from the current paper set.
---

# Citation Map Updater

## Purpose

Refresh citation map, cluster, and influence notes from the current paper set.

## When to use

Use after a new batch of papers is ingested.

## MCP tools

- semanticscholar
- openalex

## Inputs

- 04 Papers/
- 11 Citation Maps/

## Workflow

1. Review current paper notes and existing citation-map notes.
2. Update foundational papers, bridge papers, emerging clusters, and reading-order suggestions.
3. Refresh influence reports when enough new information exists.

## Outputs

- Updated 11 Citation Maps/*.md

## Guardrails

- Do not overwrite thoughtful human synthesis without reason.
- Preserve prior notes and add dated updates where appropriate.
