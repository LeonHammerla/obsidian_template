---
name: paper-discovery
description: Find relevant papers for the current vault scope or an existing ontology branch.
---

# Paper Discovery

## Purpose

Find relevant papers for the current vault scope or an existing ontology branch.

## When to use

Use for recurring discovery, expansion of existing notes, or when a concept/topic note needs supporting literature.

## MCP tools

- openalex
- semanticscholar
- arxiv
- latest_science

## Inputs

- SOURCE.md
- 10 Ontology/
- 03 Concepts/
- 04 Papers/

## Workflow

1. Determine whether discovery should be driven by SOURCE.md, a topic note, an ontology node, or an existing concept note.
2. Search openalex for breadth, semanticscholar for citation salience, arxiv for preprints, and latest_science for recent developments.
3. Merge results, deduplicate, and rank by relevance, importance, and novelty relative to the existing vault.
4. Produce a concise candidate list with reasons for inclusion.

## Outputs

- 00 Inbox/Discovery Queue - ...

## Guardrails

- Do not create full paper notes in this skill unless explicitly asked.
- Prefer a short, high-signal queue over a long raw dump.
