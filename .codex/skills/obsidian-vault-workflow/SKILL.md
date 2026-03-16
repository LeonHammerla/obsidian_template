---
name: obsidian-vault-workflow
description: Wrapper guidance for using the general Obsidian skills from kepano/obsidian-skills within this research vault.
---

# Obsidian Vault Workflow

## Purpose

Provide project-specific guidance for using the general-purpose Obsidian skills from `kepano/obsidian-skills` inside this research vault.

## When to use

Use when creating or editing markdown notes, bases, canvases, or when interacting with the Obsidian CLI in ways that must respect this repository's research-vault conventions.

## Expected companion skills

This wrapper assumes the following external skills are installed separately from `kepano/obsidian-skills`:

- obsidian-markdown
- obsidian-bases
- json-canvas
- obsidian-cli
- defuddle

## Project-specific rules

1. Follow `AGENTS.md` and `SOURCE.md` before using general-purpose Obsidian operations.
2. Prefer the templates in `99 Templates/`.
3. Prefer atomic notes over monolithic notes.
4. Keep MOCs curated.
5. Use wikilinks for vault-internal references and typed YAML links for the canonical graph structure.
6. Do not move, rename, or merge notes aggressively.

## Guardrails

- Use `obsidian-markdown` for `.md` notes.
- Use `obsidian-bases` only for `.base` files or base-specific workflows.
- Use `json-canvas` only when a concept map or visual ontology is clearly useful.
- Use `obsidian-cli` only when vault-aware CLI actions are necessary and safe.
