# AI Research Vault for Obsidian

This repository is an AI-assisted research vault built for Obsidian.

Its purpose is to let coding agents such as Codex or Claude Code work inside a structured markdown vault and gradually turn a single topic into a navigable research knowledge base. The system is designed for atomic notes, conservative linking, literature mapping, ontology building, citation-aware paper prioritization, open-question tracking, and research-idea generation.

The vault is driven by one central file: `SOURCE.md`.

`SOURCE.md` defines the topic, scope, priorities, and goals of the vault. From that seed, the agent should discover sources, ingest papers, extract concepts, build ontology notes, create literature reviews, and maintain a linked graph of notes.

---

# Core idea

This repo combines several proven knowledge-management patterns:

* atomic notes inspired by Zettelkasten
* MOCs (Maps of Content) for navigation
* typed YAML links for machine-readable structure
* ontology notes for field structure
* citation maps for influence and cluster analysis
* literature reviews for high-level synthesis

The result is a vault that is not just a note collection, but a **structured research graph**.

---

# How it works

The repo is meant to be opened as an **Obsidian vault** and also used as the **working directory for an agent**.

The intended workflow is:

1. Define the research domain in `SOURCE.md`
2. Let the agent read `AGENTS.md`
3. Let the agent bootstrap the vault conservatively
4. Expand through paper ingestion, concept extraction, linking, and review generation
5. Re-run the agent periodically to deepen and refine the graph

The durable behavioral rules for the agent live in `AGENTS.md`. That means you do **not need to repeat the full vault schema in every prompt**.

---

# Repository structure

```text
00 Inbox
01 Topics
02 MOCs
03 Concepts
04 Papers
05 Authors
06 Questions
07 Research Ideas
08 Literature Reviews
09 Databases
10 Ontology
11 Citation Maps
99 Templates
99 Templates/examples
attachments
scripts
SOURCE.md
AGENTS.md
README.md
```

---

# Folder purpose

### `00 Inbox`

Review notes, ambiguity reports, and uncertain cases.

### `01 Topics`

Top-level topic notes.

### `02 MOCs`

Maps of Content. These are curated navigation hubs.

### `03 Concepts`

Atomic concept notes. One concept per note whenever possible.

### `04 Papers`

One paper note per paper.

### `05 Authors`

Author nodes for major researchers.

### `06 Questions`

Open questions and unresolved issues.

### `07 Research Ideas`

Possible research directions, gap notes, benchmarks, synthesis ideas, and hypotheses.

### `08 Literature Reviews`

Structured syntheses of subfields or the full topic.

### `09 Databases`

Dataview dashboards and index pages.

### `10 Ontology`

Field structure: subfields, methods, concepts, datasets, tools, theories, applications.

### `11 Citation Maps`

Citation maps, cluster notes, and influence reports.

### `99 Templates`

Canonical templates for all note types.

---

# The role of `SOURCE.md`

`SOURCE.md` is the seed of the entire vault.

It should define:

* the main topic
* the scope of the vault
* subtopics of interest
* goals
* source priorities
* constraints
* expected outputs

When the topic changes, update `SOURCE.md`. The agent should then keep future work aligned with the new topic and priorities.

---

# The role of `AGENTS.md`

`AGENTS.md` is the persistent instruction file for agents working in this repository.

It tells the agent:

* how the vault is structured
* what note types exist
* how linking should work
* how to ingest papers
* how to build ontology notes
* how to use citation structure
* how to generate literature reviews
* how to detect research gaps
* what safety rules to follow

In practice, `AGENTS.md` is the **operating manual** for Codex or Claude Code.

---

# Note philosophy

The vault prefers:

* many small notes over a few large notes
* source-grounded claims over broad unsupported summaries
* typed semantic links over vague cross-linking
* conservative edits over aggressive automation
* reusable concept notes over repeated explanations

A good note is **atomic, understandable on its own, and meaningfully linked to the rest of the graph**.

---

# Linking model

The repo uses two kinds of linking.

## Body links

Normal Obsidian wikilinks inside the markdown body.

Example:

```md
[[Concept - Induction Heads]]
```

These are mainly for human readability.

---

## Typed links in YAML

The canonical structure of the graph lives in frontmatter fields.

Common relation types include:

* `topics`
* `part_of`
* `contains`
* `related`
* `prerequisites`
* `depends_on`
* `extends`
* `contrasts_with`
* `about`
* `authored_by`
* `cites`
* `cited_by`
* `evidence_for`
* `applies_to`
* `introduced_in`
* `surveyed_in`
* `influenced_by`
* `bridge_between`
* `cluster`

The agent should prefer **specific relation types over generic `related`**.

---

# Multi-agent workflow (conceptual)

The repo is designed around a conceptual multi-agent pipeline.

Even if **one model performs all steps**, it should behave as if these roles exist:

* Discovery Agent
* Ontology Agent
* Citation Analyst Agent
* Paper Reader Agent
* Concept Extractor Agent
* Graph Builder Agent
* Research Gap Agent
* Literature Review Agent

In practice, a **single agent performs these roles sequentially**.

---

# Running the Agent

The system works best when the agent performs **controlled research sessions**, not one long autonomous run.

Typical workflow cycle:

```
discovery
↓
paper ingestion
↓
concept extraction
↓
graph linking
↓
literature synthesis
↓
research gap detection
```

Each phase can be run with a focused prompt.

---

# Example prompt workflows

## Bootstrap a new vault

```
Read SOURCE.md and AGENTS.md.

Bootstrap the research vault conservatively.

Steps:
1. identify the main research topic
2. build an initial ontology in 10-Ontology
3. create 2–3 MOCs in 02-MOCs
4. identify the 5 most important foundational or survey papers
5. create paper notes using templates

Use MCP tools:
- openalex
- semanticscholar
- arxiv

Do not create concept notes yet.
```

---

## Expand the literature

```
Read SOURCE.md and AGENTS.md.

Expand the vault by ingesting 5 additional high-quality papers.

Rules:
- prioritize foundational papers
- then bridge papers
- then emerging papers

Use:
- openalex
- semanticscholar
- arxiv
- papermcp

Create structured paper notes in 04-Papers.
Do not create concept notes yet.
```

---

## Extract concepts

```
Read SOURCE.md and AGENTS.md.

Analyze all paper notes in 04-Papers.

Extract atomic concepts and create concept notes.

Rules:
- one concept per note
- link concepts to supporting papers via evidence_for
- prefer existing concepts over creating duplicates

Write concept notes in 03-Concepts.
```

---

## Improve the knowledge graph

```
Read SOURCE.md and AGENTS.md.

Improve the vault knowledge graph.

Tasks:
- connect concepts to papers
- connect concepts to ontology nodes
- update MOCs
- create author nodes where needed

Avoid weak or purely lexical links.
```

---

## Generate a literature review

```
Read SOURCE.md and AGENTS.md.

Generate a literature review summarizing the field.

Include:
- overview
- key papers
- concept structure
- method comparison
- timeline
- open problems
- future directions
```

---

## Detect research gaps

```
Read SOURCE.md and AGENTS.md.

Analyze the knowledge graph and identify research gaps.

Look for:
- concepts with few papers
- repeated limitations
- weakly connected clusters
- missing benchmarks

Create:
- research idea notes
- open question notes
```

---

# Maintenance prompt

Occasionally run:

```
Read SOURCE.md and AGENTS.md.

Perform vault maintenance.

Tasks:
- detect duplicate concepts
- improve linking
- update citation maps
- validate YAML frontmatter
- update literature reviews if new papers exist.
```

---

# Advanced Prompts

These prompts allow you to **target specific improvements** in the vault.

Use them when the dashboard or your inspection shows gaps.

---

## Author Extraction & Author Notes

```
Read SOURCE.md and AGENTS.md.

Scan all paper notes in 04-Papers.

Tasks:
1. extract all authors from paper metadata
2. create author notes in 05-Authors if they do not exist
3. link papers to authors using authored_by
4. optionally add basic metadata (affiliation if available)

Rules:
- do not duplicate author notes
- prefer exact name matching
- do not invent missing metadata
```

---

## Enrich Author Graph

```
Read SOURCE.md and AGENTS.md.

Improve author nodes in 05-Authors.

Tasks:
- link authors to their papers
- identify frequently occurring authors
- detect collaboration patterns (co-authors)
- optionally link authors to topics

Do not invent affiliations or biographies.
```

---

## Find Missing Concepts

```
Read SOURCE.md and AGENTS.md.

Scan all paper notes in 04-Papers.

Tasks:
- identify important concepts mentioned in papers but missing in 03-Concepts
- create new concept notes
- link them to papers via evidence_for

Rules:
- avoid duplicates
- prefer atomic concepts
- create stubs if uncertain
```

---

## Strengthen Weak Concepts

```
Read SOURCE.md and AGENTS.md.

Identify concepts with few supporting papers.

Tasks:
- find additional papers supporting these concepts using MCP tools
- update concept notes with new evidence
- improve definitions if necessary

Do not add speculative links.
```

---

## Find Orphan Notes

```
Read SOURCE.md and AGENTS.md.

Scan the vault for orphan notes.

Tasks:
- find notes with few or no links
- connect them to relevant concepts, papers, or topics

Rules:
- only create links with real semantic relationships
- do not force connections
```

---

## Improve Ontology Coverage

```
Read SOURCE.md and AGENTS.md.

Analyze ontology in 10-Ontology.

Tasks:
- identify missing subfields or categories
- expand ontology based on papers and concepts
- ensure parent-child relationships are consistent

Do not create overly granular nodes unless justified.
```

---

## Map Concepts to Ontology

```
Read SOURCE.md and AGENTS.md.

Tasks:
- link all concept notes to appropriate ontology nodes
- ensure each concept belongs to at least one subfield

Avoid weak or ambiguous mappings.
```

---

## Detect Duplicate Concepts

```
Read SOURCE.md and AGENTS.md.

Scan 03-Concepts for duplicate or highly similar notes.

Tasks:
- identify potential duplicates
- suggest merges in a review note in 00-Inbox

Do not automatically merge notes.
```

---

## Improve MOCs

```
Read SOURCE.md and AGENTS.md.

Improve Maps of Content in 02-MOCs.

Tasks:
- ensure key concepts and papers are included
- remove clutter
- organize sections logically

MOCs should remain curated and readable.
```

---

## Build Citation Clusters

```
Read SOURCE.md and AGENTS.md.

Use:
- semanticscholar
- openalex

Tasks:
- identify clusters of related papers
- group them into cluster notes
- update citation maps

Do not fabricate citation relationships.
```

---

## Identify Bridge Papers

```
Read SOURCE.md and AGENTS.md.

Analyze citation graph.

Tasks:
- find papers that connect different subfields
- mark them as bridge_between in YAML
- highlight them in citation maps
```

---

## Expand Literature Reviews

```
Read SOURCE.md and AGENTS.md.

Update literature reviews.

Tasks:
- incorporate newly added papers
- refine structure
- improve synthesis

Focus on explanation, not repetition.
```

---

## Generate Timeline of Research

```
Read SOURCE.md and AGENTS.md.

Tasks:
- analyze publication years of papers
- identify key milestones
- add a timeline section to literature reviews
```

---

## Extract Methods

```
Read SOURCE.md and AGENTS.md.

Scan papers for methods.

Tasks:
- identify recurring methods
- create or update ontology method nodes
- link papers to methods

Avoid creating overly specific method nodes.
```

---

## Extract Datasets and Benchmarks

```
Read SOURCE.md and AGENTS.md.

Scan papers for datasets and benchmarks.

Tasks:
- create ontology nodes for datasets
- link papers using applies_to or related fields

Do not invent dataset names.
```

---

## Improve Research Ideas

```
Read SOURCE.md and AGENTS.md.

Refine notes in 07-Research_Ideas.

Tasks:
- clarify problem statements
- link to supporting concepts and papers
- improve feasibility descriptions
```

---

## Generate New Research Ideas

```
Read SOURCE.md and AGENTS.md.

Analyze the vault.

Tasks:
- detect underexplored areas
- identify repeated limitations
- generate new research ideas

Each idea must include:
- motivation
- why it matters
- a possible approach
```

---

## Validate YAML Frontmatter

```
Read SOURCE.md and AGENTS.md.

Scan all notes.

Tasks:
- ensure YAML is valid
- ensure all string fields are quoted
- check required fields exist

Fix minor issues but do not restructure notes.
```

---

## Clean Up the Vault

```
Read SOURCE.md and AGENTS.md.

Perform a light cleanup.

Tasks:
- fix broken links
- normalize naming conventions
- ensure notes are in correct folders

Do not delete content.
```

---

# How to use these prompts

Use them when:

- the dashboard shows a weakness
    
- a part of the vault feels incomplete
    
- you want to improve one specific layer
    

Examples:

|situation|prompt|
|---|---|
|no author notes|Author Extraction|
|weak concept graph|Strengthen Concepts|
|messy graph|Find Orphans + Improve MOCs|
|missing synthesis|Expand Literature Reviews|
|unclear research direction|Generate Research Ideas|

---

# Key insight

These prompts are powerful because they are:

```text
small
focused
repeatable
safe
```

This is much better than:

```text
"improve the entire vault"
```

---

If you want, I can next give you a **perfect “weekly workflow plan”** (like a checklist) so you always know exactly which prompts to run and in what order.
# MCP Tool Usage

The vault is configured with these MCP servers:

* arxiv
* semanticscholar
* openalex
* playwright
* papermcp
* latest_science

Agents should use these tools deliberately and conservatively.

---

# Recommended working style

This repo works best when the agent mainly writes in:

* `03 Concepts`
* `04 Papers`
* `06 Questions`
* `07 Research Ideas`
* `08 Literature Reviews`
* `10 Ontology`
* `11 Citation Maps`

Personal notes can remain separate.

---

# What this repo is for

This repo is for building a **living research encyclopedia** around a topic.

It is a good fit if you want:

* structured literature discovery
* paper notes with clear links
* ontology-driven exploration
* citation-aware prioritization
* question and idea generation
* living literature reviews
* a traversable research graph inside Obsidian

It is **not meant to be a fully autonomous “write anything anywhere” agent system**.
The structure is deliberate so the graph remains interpretable and useful.

---

# Minimal setup checklist

1. Create the folder structure
2. Add `SOURCE.md`
3. Add `AGENTS.md`
4. Add the templates
5. Open the repo in Obsidian
6. Point Codex or Claude Code at the repo root
7. Run the bootstrap prompt
8. Review results before scaling up

---

# Final recommendation

Start small.

Let the agent ingest:

* one topic
* one ontology
* a handful of core papers

Once the linking and note quality look good, scale the workflow to larger literature sets.

Structure first, volume second.


