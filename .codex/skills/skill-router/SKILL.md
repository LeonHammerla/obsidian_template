# Skill Router

## Purpose

Determine which skill should be executed next in order to expand and maintain the research vault.

The router observes the vault state and selects the appropriate skill.

---

## Inputs

Observe the following:

- SOURCE.md
- ontology coverage
- number of papers
- concept graph density
- citation maps
- literature reviews
- research ideas
- open questions

---

## Decision Rules

### If vault is empty

Run:

source-topic-analysis

Then:

ontology-bootstrap

Then:

initial-moc-generator

---

### If ontology is incomplete

Run:

ontology-expander

---

### If there are few papers

Run:

paper-discovery

Then:

paper-ingestion

---

### If papers exist but concepts are missing

Run:

concept-extraction

---

### If graph connectivity is weak

Run:

graph-link-builder

---

### If clusters exist but no citation map

Run:

citation-graph-analysis

---

### If many papers but no synthesis

Run:

literature-review-generator

---

### If knowledge graph is mature

Run:

research-gap-detection

Then:

question-generator

---

### Periodic maintenance

Run:

duplicate-note-detector

link-density-checker

frontmatter-validator

---

## Output

Return the next skill to execute.
