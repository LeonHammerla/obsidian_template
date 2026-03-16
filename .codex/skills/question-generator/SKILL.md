---
name: question-generator
description: Generate focused open-question notes from existing papers, concepts, and reviews.
---

# Question Generator

## Purpose

Generate focused open-question notes from existing papers, concepts, and reviews.

## When to use

Use after ingestion or review writing when unresolved issues are visible.

## MCP tools

- none

## Inputs

- 04 Papers/
- 03 Concepts/
- 08 Literature Reviews/
- 06 Questions/

## Workflow

1. Identify unresolved questions stated or implied by the literature.
2. Create one question note per question.
3. Link each question to the relevant concepts and papers.

## Outputs

- 06 Questions/*.md

## Guardrails

- Do not create generic questions that are too broad to be useful.
- Prefer questions tied to evidence and a concrete problem frame.
