---
name: cluster-detection
description: Detect research clusters or subclusters and represent them as cluster notes.
---

# Cluster Detection

## Purpose

Detect research clusters or subclusters and represent them as cluster notes.

## When to use

Use when there are enough papers in a topic to show grouping or when citation analysis suggests a stable cluster.

## MCP tools

- semanticscholar
- openalex

## Inputs

- 04 Papers/
- 11 Citation Maps/
- 10 Ontology/

## Workflow

1. Use citation patterns, recurring terms, and ontology overlap to identify clusters.
2. Create or update cluster notes.
3. Link foundational papers, bridge papers, and key concepts into each cluster note.

## Outputs

- 11 Citation Maps/Cluster - *.md

## Guardrails

- Do not create clusters from tiny or noisy evidence.
- Prefer stable, interpretable cluster boundaries.
