---
name: source-topic-analysis
description: Analyze SOURCE.md to define scope, keywords, subtopics, deliverables, and initial vault structure.
---

# Source Topic Analysis

## Purpose

Analyze SOURCE.md to define scope, keywords, subtopics, deliverables, and initial vault structure.

## When to use

Use when SOURCE.md is new, changed, or when bootstrapping a vault from scratch.

## MCP tools

- playwright
- openalex
- semanticscholar

## Inputs

- SOURCE.md
- AGENTS.md
- 99 Templates/

## Workflow

1. Read SOURCE.md and extract the main topic, scope, preferred sources, constraints, and output expectations.
2. Create a keyword set: canonical terms, synonyms, adjacent phrases, and likely paper-search terms.
3. Use openalex and semanticscholar to validate and expand the keyword list conservatively.
4. Identify 3–8 likely subtopics or field segments.
5. Create or update the main topic note in 01 Topics using the template.
6. Create a bootstrap note in 00 Inbox summarizing the detected scope, keyword set, and suggested next actions.

## Outputs

- 01 Topics/Topic - ...
- 00 Inbox/Bootstrap Scope Review - ...

## Guardrails

- Do not create large numbers of notes yet.
- Do not invent subtopics unsupported by SOURCE.md or discovery results.
- Prefer a compact, explicit scope over broad speculation.
