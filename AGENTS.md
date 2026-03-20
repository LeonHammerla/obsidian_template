# AGENTS.md

This repository is an **AI-assisted research knowledge base built in Obsidian**.

The system constructs a **structured research knowledge graph** around the topic defined in `SOURCE.md`.

Agents operate using:

* repository rules in this file
* templates in `99-Templates`
* skills located in `.codex/skills`
* MCP research tools

The system is designed for **autonomous research expansion** using a skill-driven workflow.

---

# Core Principles

1. Atomic notes
2. Dense but meaningful linking
3. Source traceability
4. Conservative graph edits
5. No hallucinated citations
6. Prefer many small notes over few large notes

Each note should represent **one idea whenever possible**.

---

# Vault Structure

```
00-Inbox
01-Topics
02-MOCs
03-Concepts
04-Papers
05-Authors
06-Questions
07-Research_Ideas
08-Literature_Reviews
09-Databases
10-Ontology
11-Citation_Maps
99-Templates
```

Agents must respect these folders.

Notes must always be created in the appropriate directory.

---

# MCP Tool Servers

Agents have access to the following MCP servers.

Agents should **prefer these structured tools over general web browsing**.

### arxiv

Used for:

* searching preprints
* retrieving abstracts
* downloading PDFs

### semanticscholar

Used for:

* citation graphs
* paper metadata
* influential citations

### openalex

Used for:

* large-scale academic search
* concept discovery
* author metadata
* related works

### papermcp

Used for:

* parsing PDF content
* extracting structured sections
* extracting references

### latest_science

Used for:

* discovering new research developments
* identifying emerging papers

### playwright

Used for:

* retrieving web pages
* Wikipedia exploration
* sources not available via APIs

---

# Skill System

Agents should perform work using **skills**.

Skills are located in:

```
.codex/skills
```

Skills represent reusable workflows.

Agents should invoke a skill when the workflow matches the situation rather than inventing a new process.

---

# Skill Groups

## SOURCE Initialization

```
source-topic-analysis
ontology-bootstrap
foundational-paper-detection
initial-moc-generator
```

Purpose:

Initialize the research vault based on `SOURCE.md`.

---

## Research Discovery

```
paper-discovery
latest-research-scanner
citation-graph-analysis
related-topic-discovery
```

Purpose:

Find relevant papers, concepts, and emerging research.

---

## Paper Processing

```
paper-ingestion
paper-summary
concept-extraction
method-extraction
dataset-detection
```

Purpose:

Convert research papers into structured notes.

---

## Knowledge Graph Maintenance

```
graph-link-builder
moc-updater
ontology-expander
cluster-detection
author-node-generator
```

Purpose:

Maintain a coherent knowledge graph.

---

## Synthesis

```
literature-review-generator
timeline-builder
research-gap-detection
question-generator
```

Purpose:

Generate higher-level knowledge from the vault.

---

## Maintenance

```
duplicate-note-detector
link-density-checker
frontmatter-validator
citation-map-updater
influence-report-generator
```

Purpose:

Maintain vault health and consistency.

---

## Obsidian Utility Skills

From:

[https://github.com/kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)

Examples:

```
create-note-from-template
capture-note
link-notes
rename-note
move-note
tag-notes
```

---

# SOURCE.md

`SOURCE.md` defines:

* research topic
* scope
* priorities
* expected outputs

Agents must **always read SOURCE.md before performing actions**.

The entire vault is driven by SOURCE.md.

---

# Autonomous Skill Router

Agents should periodically run the **skill-router** skill.

The router determines **which skill should execute next** based on vault state.

---

## Router Decision Logic

### If vault is empty

Run:

```
source-topic-analysis
ontology-bootstrap
initial-moc-generator
foundational-paper-detection
```

---

### If ontology coverage is incomplete

Run:

```
ontology-expander
```

---

### If few papers exist

Run:

```
paper-discovery
paper-ingestion
```

---

### If papers exist but concepts are missing

Run:

```
concept-extraction
```

---

### If graph connectivity is weak

Run:

```
graph-link-builder
moc-updater
```

---

### If citation structure is missing

Run:

```
citation-graph-analysis
citation-map-updater
```

---

### If many papers exist but no synthesis

Run:

```
literature-review-generator
timeline-builder
```

---

### If the graph is mature

Run:

```
research-gap-detection
question-generator
```

---

### Periodic maintenance

Run:

```
duplicate-note-detector
link-density-checker
frontmatter-validator
```

---

# Autonomous Research Loop

Agents should operate in this cycle:

```
observe vault state
↓
run skill-router
↓
execute selected skill
↓
update vault
↓
repeat
```

---

# Phase-Based Workflow

Agents typically progress through these phases.

---

## Phase 1 — Initialization

Skills:

```
source-topic-analysis
ontology-bootstrap
initial-moc-generator
foundational-paper-detection
```

Outputs:

```
01-Topics
02-MOCs
10-Ontology
04-Papers
```

---

## Phase 2 — Discovery

Skills:

```
paper-discovery
latest-research-scanner
citation-graph-analysis
related-topic-discovery
```

Tools:

```
openalex
semanticscholar
arxiv
latest_science
```

Goals:

* detect relevant papers
* identify clusters
* identify bridge papers

---

## Phase 3 — Paper Ingestion

Skills:

```
paper-ingestion
paper-summary
```

Tools:

```
arxiv
papermcp
semanticscholar
```

Each paper note must contain:

* problem
* method
* results
* limitations
* future work

Paper notes live in:

```
04-Papers
```

---

## Phase 4 — Concept Extraction

Skill:

```
concept-extraction
```

Steps:

1. analyze paper summaries
2. detect concepts
3. create concept notes
4. link concepts to papers

Concept notes live in:

```
03-Concepts
```

Concept notes must include:

* definition
* mechanism
* evidence
* sources

---

## Phase 5 — Graph Construction

Skills:

```
graph-link-builder
moc-updater
ontology-expander
author-node-generator
cluster-detection
```

Goals:

* strengthen connectivity
* expand ontology
* detect clusters
* maintain navigation hubs

---

## Phase 6 — Research Synthesis

Skills:

```
literature-review-generator
timeline-builder
research-gap-detection
question-generator
```

Outputs:

```
06-Questions
07-Research_Ideas
08-Literature_Reviews
```

Literature reviews should include:

* overview
* key papers
* method comparison
* timeline
* open problems
* future directions

---

## Phase 7 — Maintenance

Skills:

```
duplicate-note-detector
link-density-checker
frontmatter-validator
citation-map-updater
influence-report-generator
```

Goals:

* maintain vault integrity
* update citation structures
* maintain metadata consistency

---

# Linking Framework

Use Obsidian wikilinks in note bodies.

Example:

```
[[Concept - Induction Heads]]
```

Typed relations belong in YAML frontmatter.

Core relation types:

```
topics
part_of
contains
related
prerequisites
depends_on
extends
contrasts_with
about
authored_by
cites
cited_by
evidence_for
applies_to
introduced_in
surveyed_in
influenced_by
bridge_between
cluster
```

Rules:

* prefer specific relations over `related`
* every concept must belong to a topic or MOC
* every paper must link to concepts
* every research idea must link to evidence
* every question must link to related concepts or papers

---

# Note Types

Allowed note types:

```
topic
moc
concept
paper
author
question
research_idea
literature_review
ontology
citation_map
cluster
influence_report
```

All notes must contain YAML frontmatter.

YAML Safety Rule:

All string values in frontmatter must be enclosed in double quotes.

Never leave string values unquoted, especially if they may contain:
- colons
- special characters
- URLs
---

# Atomic Note Rule

Prefer:

* one concept per concept note
* one question per question note
* one research idea per research idea note

Avoid large mixed-topic notes.

---

# Citation and Influence Rules

Use citation information to detect:

* foundational papers
* bridge papers
* emerging clusters

Generate when possible:

```
citation maps
cluster notes
influence reports
```

Never fabricate citation relationships.

---

# Research Idea Rules

Research ideas should originate from:

* repeated limitations
* future work suggestions
* weakly connected clusters
* missing evaluations
* sparse ontology regions

Each research idea must explain:

* the observation
* why it matters
* possible research direction

---

# Safety Rules

Never invent papers.

Never invent citations.

Never delete notes automatically.

Never merge ambiguous notes automatically.

Never rename large parts of the vault automatically.

If uncertain:

```
mark confidence: low
create review note in 00-Inbox
prefer stub notes
```

---

# Templates

All notes must follow templates in:

```
99-Templates
```

If a template is missing, create a review note rather than inventing a new structure.

---

# SOURCE-Driven Behavior

The vault must always remain aligned with `SOURCE.md`.

Agents should continuously work toward:

* expanding ontology
* ingesting important sources
* extracting atomic concepts
* strengthening the graph
* identifying open questions
* generating research ideas
* producing literature reviews
* maintaining citation maps
* generating influence reports
