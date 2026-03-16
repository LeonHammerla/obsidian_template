# AI Research Vault for Obsidian

This repository is an AI-assisted research vault built for Obsidian.

Its purpose is to let coding agents such as Codex or Claude Code work inside a structured markdown vault and gradually turn a single topic into a navigable research knowledge base. The system is designed for atomic notes, conservative linking, literature mapping, ontology building, citation-aware paper prioritization, open-question tracking, and research-idea generation.

The vault is driven by one central file: `SOURCE.md`.

`SOURCE.md` defines the topic, scope, priorities, and goals of the vault. From that seed, the agent should discover sources, ingest papers, extract concepts, build ontology notes, create literature reviews, and maintain a linked graph of notes.

## Core idea

This repo combines several proven knowledge-management patterns:

- atomic notes inspired by Zettelkasten
- MOCs (Maps of Content) for navigation
- typed YAML links for machine-readable structure
- ontology notes for field structure
- citation maps for influence and cluster analysis
- literature reviews for high-level synthesis

The result is a vault that is not just a note collection, but a structured research graph.

## How it works

The repo is meant to be opened as an Obsidian vault and also used as the working directory for an agent.

The intended workflow is:

1. Define the research domain in `SOURCE.md`
2. Let the agent read `AGENTS.md`
3. Let the agent bootstrap the vault conservatively
4. Expand through paper ingestion, concept extraction, linking, and review generation
5. Re-run the agent periodically to deepen and refine the graph

The durable behavioral rules for the agent live in `AGENTS.md`. That means you do not need to repeat the full vault schema in every prompt.

## Repository structure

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

### Folder purpose

`00 Inbox`
Review notes, ambiguity reports, and uncertain cases.

`01 Topics`
Top-level topic notes.

`02 MOCs`
Maps of Content. These are curated navigation hubs.

`03 Concepts`
Atomic concept notes. One concept per note whenever possible.

`04 Papers`
One paper note per paper.

`05 Authors`
Author nodes for major researchers.

`06 Questions`
Open questions and unresolved issues.

`07 Research Ideas`
Possible research directions, gap notes, benchmarks, synthesis ideas, and hypotheses.

`08 Literature Reviews`
Structured syntheses of subfields or the full topic.

`09 Databases`
Dataview dashboards and index pages.

`10 Ontology`
Field structure: subfields, methods, concepts, datasets, tools, theories, applications.

`11 Citation Maps`
Citation maps, cluster notes, and influence reports.

`99 Templates`
Canonical templates for all note types.

## The role of `SOURCE.md`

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

## The role of `AGENTS.md`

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

In practice, `AGENTS.md` is the repo-wide operating manual for Codex or Claude Code.

## Note philosophy

The vault prefers:

* many small notes over a few large notes
* source-grounded claims over broad unsupported summaries
* typed semantic links over vague cross-linking
* conservative edits over aggressive automation
* reusable concept notes over repeated explanations

A good note is atomic, understandable on its own, and meaningfully linked to the rest of the graph.

## Linking model

The repo uses two kinds of linking:

### Body links

Normal Obsidian wikilinks inside the markdown body.

Example:

```md
[[Concept - Induction Heads]]
```

These are mainly for human readability.

### Typed links in YAML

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

The agent should prefer specific relation types over generic `related`.

## Multi-agent workflow

The repo is designed around a conceptual multi-agent pipeline. Even if one model performs all steps, it should behave as if these roles exist:

### Discovery Agent

Finds papers, Wikipedia pages, surveys, datasets, tools, and benchmarks.

### Ontology Agent

Builds the conceptual scaffold of the field.

### Citation Analyst Agent

Identifies foundational papers, bridge papers, emerging clusters, and reading order.

### Paper Reader Agent

Creates paper notes and structured summaries.

### Concept Extractor Agent

Converts paper content into atomic concept notes.

### Graph Builder Agent

Strengthens links, updates MOCs, and reduces orphan nodes.

### Research Gap Agent

Finds open questions, repeated limitations, sparse areas, and bridge opportunities.

### Literature Review Agent

Creates synthesis notes that summarize the state of the field.

## What the agent should do first

When run on a fresh vault, the agent should begin conservatively.

Recommended first-run behavior:

1. Read `SOURCE.md`
2. Read `AGENTS.md`
3. Create the main topic note
4. Create 2–3 MOCs
5. Build an initial ontology
6. Identify the most important survey and foundational papers
7. Ingest the first small set of high-priority papers
8. Create concept notes from those papers
9. Add links and update MOCs
10. Create a few question notes
11. Create a few research-idea notes
12. Create an initial literature review
13. Create an initial citation map

## Recommended first prompt

Use something like this with Codex or Claude Code:

```text
Read SOURCE.md and AGENTS.md.

Then bootstrap the vault conservatively:
1. create the main topic note
2. create 2–3 MOCs
3. build an initial ontology of the field
4. identify the most important survey and foundational papers
5. create paper notes for the first 5 high-priority papers
6. create atomic concept notes extracted from those papers
7. update links and MOCs
8. create 3 open question notes
9. create 3 research idea notes
10. create one initial literature review note
11. create one initial citation map note

Follow the templates in 99 Templates.
Do not invent citations.
Prefer stubs over speculative detail when uncertain.
```

## Example follow-up prompts

### Expand the literature

```text
Read SOURCE.md and AGENTS.md.

Expand the vault by ingesting 10 additional high-priority papers.
Prefer bridge papers and emerging papers that connect existing ontology nodes.
Create paper notes, concept notes, and update links conservatively.
```

### Improve the graph

```text
Read SOURCE.md and AGENTS.md.

Scan the vault for weakly connected notes and improve the graph.
Prefer typed YAML links over generic body links.
Do not create links unless there is a real semantic relationship.
Produce a short review note in 00 Inbox for ambiguous cases.
```

### Generate a literature review

```text
Read SOURCE.md and AGENTS.md.

Generate or update a literature review for the main topic.
Synthesize the current vault, including key papers, methods, timeline, open problems, and future directions.
Ground all claims in existing notes.
```

### Detect research gaps

```text
Read SOURCE.md and AGENTS.md.

Analyze the ontology graph, concept graph, and citation structure.
Identify underexplored areas, repeated limitations, weakly connected clusters, and missing benchmarks.
Create research idea notes and open question notes.
```

### Build citation maps

```text
Read SOURCE.md and AGENTS.md.

Analyze the paper network in the vault.
Identify foundational papers, bridge papers, and emerging clusters.
Create or update citation map notes, cluster notes, and one influence report.
Do not fabricate citation links.
```

## Templates

All notes should be created from templates in `99 Templates`.

Important templates include:

* `Topic.md`
* `MOC.md`
* `Concept.md`
* `Paper.md`
* `Author.md`
* `Question.md`
* `Research Idea.md`
* `Literature Review.md`
* `Ontology.md`
* `Citation Map.md`
* `Cluster.md`
* `Influence Report.md`

If a suitable template is missing, the agent should not improvise a completely new style. It should create a review note in `00 Inbox`.

## Naming conventions

Use stable, explicit names.

Recommended naming:

* `Topic - X`
* `MOC - X`
* `Concept - X`
* `Paper - X`
* `Author - X`
* `Cluster - X`
* `Citation Map - X`
* `Influence Report - X`

Examples:

* `Topic - Mechanistic Interpretability`
* `MOC - Transformer Circuits`
* `Concept - Induction Heads`
* `Paper - Attention Is All You Need`
* `Author - Ashish Vaswani`

These conventions make linking and automation more reliable.

## Citation and source strategy

The agent should prefer automation-friendly and reliable research sources.

Typical source priority:

1. peer-reviewed papers
2. survey and review papers
3. arXiv papers
4. Wikipedia
5. high-quality technical blogs
6. textbooks or course notes

For automated workflows, APIs and structured sources are usually better than scraping search interfaces. The agent should avoid inventing metadata when full source data is unavailable.

## Safety and quality rules

The agent should be conservative.

It should never:

* invent papers
* invent citations
* delete notes automatically
* merge ambiguous concepts automatically
* rename large parts of the vault automatically

When uncertain, it should:

* mark `confidence: low`
* prefer a stub over a speculative full note
* create a review note in `00 Inbox`

## MCP Tool Usage

The vault is configured with these MCP servers:

- arxiv
- semanticscholar
- openalex
- playwright
- papermcp
- latest_science

Agents should use these tools deliberately and conservatively.

### Preferred usage by task

#### arxiv
Use `arxiv` for:
- finding arXiv preprints
- downloading arXiv papers
- reading arXiv paper content
- retrieving arXiv metadata

Prefer `arxiv` when:
- the topic is in ML, AI, CS, math, physics, or related fields
- the paper is known to be on arXiv
- full paper access is needed quickly

#### semanticscholar
Use `semanticscholar` for:
- citation graph analysis
- references and cited-by relationships
- author metadata
- influential paper discovery
- paper metadata enrichment

Prefer `semanticscholar` when:
- identifying foundational papers
- finding bridge papers
- building citation maps
- enriching paper notes with citation context

#### openalex
Use `openalex` for:
- broad scholarly search across disciplines
- social science and humanities discovery
- author and institution discovery
- topic and venue exploration
- cross-disciplinary literature mapping

Prefer `openalex` when:
- the field is outside arXiv-heavy disciplines
- searching philosophy, social science, economics, humanities, or interdisciplinary topics
- broad discovery is more important than direct PDF retrieval

#### playwright
Use `playwright` for:
- websites that do not have a usable API
- pages that require browser rendering
- difficult source inspection
- fallback retrieval when MCP research APIs are insufficient

Do not use `playwright` as the first choice when a structured academic MCP server already provides the needed information.

#### papermcp
Use `papermcp` as an optional discovery and aggregation tool when:
- multiple academic sources need to be searched quickly
- broad paper discovery is needed
- metadata or PDFs may come from non-primary sources

Treat `papermcp` as a secondary convenience layer, not the sole source of truth.

#### latest_science
Use `latest_science` for:
- recent paper discovery
- fast horizon scanning
- identifying newly published or newly indexed scientific work

Treat `latest_science` as a scouting tool, not the canonical source for metadata or citations.

### Tool priority rules

When multiple tools could answer the same question, prefer:

1. arxiv for direct arXiv paper retrieval
2. semanticscholar for citations, references, and author graph
3. openalex for broad cross-disciplinary discovery
4. papermcp and latest_science for additional discovery
5. playwright only as fallback

### Source quality rules

- Prefer structured academic sources over rendered webpages.
- Prefer primary metadata from research APIs over scraped text.
- Never create a paper note without retrieving at least metadata or abstract.
- Never make citation claims unless citation data was actually retrieved.
- If tool outputs disagree, prefer the more structured and source-specific result and note uncertainty when needed.

### Paper ingestion order

When building the vault for a topic:
1. use openalex and semanticscholar to identify major papers
2. use arxiv when a paper is available there for direct access
3. use semanticscholar for citations and references
4. use openalex for broader topic expansion
5. use playwright only for missing or difficult sources

### Social science and humanities guidance

For social science, humanities, and philosophy topics:
- prefer openalex first
- use semanticscholar for citation analysis if coverage exists
- use playwright only when structured tools do not provide enough coverage

### Reliability rules

- Do not assume optional MCP servers are always complete or authoritative.
- Use multiple tools when validating important papers or relationships.
- Prefer conservative note creation over speculative synthesis.

## Recommended working style

This repo works best when the agent is allowed to build the structured research areas of the vault, while your personal handwritten notes stay separate until the workflow is stable.

A good initial boundary is to let the agent mainly write in:

* `03 Concepts`
* `04 Papers`
* `06 Questions`
* `07 Research Ideas`
* `08 Literature Reviews`
* `10 Ontology`
* `11 Citation Maps`

## What this repo is for

This repo is for building a living research encyclopedia around a topic.

It is a good fit if you want:

* structured literature discovery
* paper notes with clear links
* ontology-driven exploration
* citation-aware prioritization
* question and idea generation
* living literature reviews
* a traversable research graph inside Obsidian

It is not meant to be a fully autonomous “write anything anywhere” agent system. It is deliberately structured so the graph stays interpretable and useful over time.

## Minimal setup checklist

1. Create the folder structure
2. Add `SOURCE.md`
3. Add `AGENTS.md`
4. Add the templates
5. Open the repo in Obsidian
6. Point Codex or Claude Code at the repo root
7. Run the first bootstrap prompt
8. Review the first generated notes before scaling up

## Final recommendation

Start small.

Let the agent ingest one topic, one ontology, and a handful of core papers first. Once the linking and note quality look good, scale the workflow up to more papers, more subfields, and more synthesis.

The system works best when structure comes first and volume comes second.

