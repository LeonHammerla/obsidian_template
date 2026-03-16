---
name: foundational-paper-detection
description: Find survey, foundational, bridge, and priority papers for a topic.
---

# Foundational Paper Detection

## Purpose

Find survey, foundational, bridge, and priority papers for a topic.

## When to use

Use after ontology bootstrap, when bootstrapping a new subtopic, or when prioritizing the next ingestion batch.

## MCP tools

- semanticscholar
- openalex
- arxiv

## Inputs

- SOURCE.md
- 10 Ontology/
- 04 Papers/

## Workflow

1. Search for survey papers first.
2. Use citation and reference metadata to identify foundational papers.
3. Identify bridge papers that connect otherwise separate subareas.
4. Identify a short list of emerging but high-value recent papers.
5. Write a prioritized candidate list into a review note and optionally create paper stubs for the top items.

## Outputs

- 00 Inbox/Paper Priority Queue - ...
- 04 Papers/* stubs optional

## Guardrails

- Do not rank by raw citation count alone.
- Prefer survey + foundational + bridge coverage before long-tail papers.
- Skip papers already represented in 04 Papers.
