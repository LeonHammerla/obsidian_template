---
name: duplicate-note-detector
description: Find likely duplicate concepts, methods, or topics and propose cleanup actions.
---

# Duplicate Note Detector

## Purpose

Find likely duplicate concepts, methods, or topics and propose cleanup actions.

## When to use

Use periodically as the vault grows.

## MCP tools

- none

## Inputs

- 03 Concepts/
- 10 Ontology/
- 02 MOCs/

## Workflow

1. Scan titles, aliases, and closely overlapping definitions.
2. Create a review note listing likely duplicates and suggested merges or aliasing actions.

## Outputs

- 00 Inbox/Duplicate Review - ...

## Guardrails

- Do not merge automatically.
- Prefer review notes over destructive edits.
