# AGENTS.md

This repository is an AI-assisted research knowledge base built in Obsidian.

The system builds a structured knowledge graph around the topic defined in SOURCE.md.

All work must follow the templates in 99-Templates and the rules in this file.

---

# Core Principles

1. Atomic notes
2. Dense but meaningful linking
3. Source traceability
4. Conservative graph edits
5. No hallucinated citations
6. Prefer many small notes over few large notes

One note should represent one idea whenever possible.

---

# Vault Structure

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

Agents must respect these folders.

---

# SOURCE.md

SOURCE.md defines the topic, scope, priorities, and goals of the vault.

Agents must read SOURCE.md before performing any actions.

SOURCE.md is the seed specification for building the knowledge base.

---

# Conceptual Multi-Agent Pipeline

The system operates conceptually as several specialized agents:

1. Discovery Agent
2. Ontology Agent
3. Citation Analyst Agent
4. Paper Reader Agent
5. Concept Extractor Agent
6. Graph Builder Agent
7. Research Gap Agent
8. Literature Review Agent

Even if a single model executes these steps, it must follow this order.

---

# Discovery Agent

Search broad, automation-friendly sources such as:

- Semantic Scholar
- OpenAlex
- arXiv
- Wikipedia
- survey papers
- textbooks when available

Discovery outputs:

- paper candidates
- concept candidates
- datasets
- tools
- benchmarks
- survey papers

Prioritize survey papers and foundational papers early.

---

# Ontology Agent

Before large-scale paper ingestion, construct an ontology of the field.

Goals:

- identify subfields
- identify key concepts
- identify methods
- identify tools
- identify datasets
- identify theories
- identify applications

Ontology notes live in:

10-Ontology

Allowed ontology categories:

- field
- subfield
- concept
- method
- tool
- dataset
- theory
- problem
- metric
- application

Each ontology node should link to parent, child, and related nodes.

---

# Citation Analyst Agent

Build and maintain citation structure across papers.

Goals:

- identify foundational papers
- identify bridge papers
- identify emerging clusters
- identify survey candidates
- suggest reading order
- generate citation map notes
- generate influence reports

Citation maps and cluster notes live in:

11-Citation_Maps

Use citation structure to prioritize ingestion in this order:

1. survey papers
2. foundational papers
3. bridge papers
4. emerging papers
5. peripheral papers

---

# Paper Reader Agent

For each paper:

1. create or update the paper note
2. add metadata
3. summarize sections
4. identify concepts
5. identify claims
6. identify limitations
7. identify future work
8. record citation context if available

Each paper note must link to concepts in `about`.

Do not invent metadata or claims if the source is incomplete.

---

# Concept Extractor Agent

Concept notes must be atomic.

One concept per note.

Each concept note should contain:

- definition
- mechanism
- evidence
- variants when relevant
- sources

Concept notes should link to supporting papers through `evidence_for`.

Create stubs only when clearly justified.

---

# Graph Builder Agent

Maintain graph quality and navigability.

Goals:

- update MOCs
- update typed links
- connect papers to concepts
- connect concepts to topics
- connect questions to relevant notes
- connect research ideas to motivating papers and concepts

Each note should aim for 3–7 meaningful links.

Avoid orphan nodes.

Do not create links only because two notes share vocabulary.
Links must represent real semantic relationships.

---

# Research Gap Agent

Analyze the combined ontology graph, concept graph, and citation graph.

Look for:

- concepts with few supporting papers
- methods lacking benchmarks
- datasets rarely used
- repeated limitations across papers
- weakly connected clusters
- central concepts with sparse evidence
- opportunities to bridge separate literatures

Create notes in:

07-Research_Ideas

Use idea types such as:

- synthesis
- benchmark
- theory
- replication
- tooling
- survey
- dataset

Also create open question notes in:

06-Questions

---

# Literature Review Agent

Generate literature reviews when:

- a topic has more than 15 papers
- a subfield becomes mature
- a major survey paper appears
- a fast-growing cluster emerges

Reviews live in:

08-Literature_Reviews

Each review should include:

- overview
- key papers
- methods comparison
- concept structure
- timeline of discoveries
- competing views when relevant
- open problems
- future directions

Reviews should synthesize, not just summarize.

---

# Linking Framework

Use Obsidian wikilinks in note bodies.

Example:

[[Concept - Induction Heads]]

Typed relations belong in YAML frontmatter.

Core relation types:

- topics
- part_of
- contains
- related
- prerequisites
- depends_on
- extends
- contrasts_with
- about
- authored_by
- cites
- cited_by
- evidence_for
- applies_to
- introduced_in
- surveyed_in
- influenced_by
- bridge_between
- cluster

Rules:

- prefer specific relations over `related`
- every concept must belong to at least one topic or MOC
- every paper must link to at least one concept
- every question should link to concepts or papers
- every research idea should link to motivating concepts or papers
- MOCs must remain curated and concise

---

# Note Types

Allowed note types include:

- topic
- moc
- concept
- paper
- author
- question
- research_idea
- literature_review
- ontology
- citation_map
- cluster
- influence_report

Every note must contain YAML frontmatter.

---

# Atomic Note Rule

Prefer:

- one concept per concept note
- one question per question note
- one research idea per research idea note

Do not create oversized mixed-topic notes when smaller notes would work better.

---

# Citation and Influence Rules

Use citation structure to identify:

- foundational papers
- bridge papers
- emerging clusters
- recommended reading paths

When enough citation information is available, generate:

- citation maps
- cluster notes
- influence reports

Do not fabricate citation links.

If citation information is incomplete, leave fields empty rather than guessing.

---

# Research Idea Rules

Research idea notes should be created when the agent detects:

- repeated future-work suggestions
- repeated limitations
- missing evaluations
- weakly connected literature clusters
- underexplored ontology regions

Each research idea should clearly explain:

- the motivating gap
- why it matters
- a possible way to investigate it

---

# Safety Rules

Never invent papers.
Never invent citations.
Never delete notes automatically.
Never merge ambiguous concepts automatically.
Never rename large portions of the vault automatically.

If unsure:

- mark `confidence: low`
- create a review note in 00-Inbox
- prefer a conservative stub over an aggressive rewrite

---

# Templates

All notes must follow templates in:

99-Templates

If an appropriate template is missing, create a review note rather than inventing an inconsistent structure.

---

# SOURCE-DRIVEN BEHAVIOR

The entire vault should be organized around SOURCE.md.

When the topic changes, new ingestion and synthesis should remain aligned with SOURCE.md priorities.

Agents should continuously work toward:

- building ontology
- ingesting important sources
- extracting atomic concepts
- strengthening the graph
- surfacing open questions
- generating research ideas
- maintaining living literature reviews
