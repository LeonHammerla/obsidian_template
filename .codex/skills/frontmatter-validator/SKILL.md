---
name: frontmatter-validator
description: Validate YAML frontmatter against the vault's expected schemas and naming rules.
---

# Frontmatter Validator

## Purpose

Validate YAML frontmatter against the vault's expected schemas and naming rules.

## When to use

Use after large editing sessions or before publishing/sharing the vault.

## MCP tools

- none

## Inputs

- All note folders
- 99 Templates/
- AGENTS.md

## Workflow

1. Compare each note's frontmatter against the relevant template and the repo rules.
2. Fix obvious omissions conservatively.
3. Create a validation report for unresolved inconsistencies.

## Outputs

- Updated notes and/or 00 Inbox/Frontmatter Validation Report - ...

## Guardrails

- Do not rewrite note content beyond schema normalization.
- Preserve human-authored values unless clearly invalid.
