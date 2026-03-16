# SOURCE.md

This file defines the research domain for the vault.

The entire knowledge base should evolve around this specification.

Agents must read this file before performing any actions.

---

# Research Topic

**Primary topic**

Describe the main research topic of the vault.

Example:

Mechanistic interpretability of transformer models.

---

# Topic Description

Provide a short explanation of the research area.

Example:

Mechanistic interpretability aims to reverse engineer neural networks to understand how internal circuits implement learned algorithms.

Include:

- what the field studies
- why it matters
- what kinds of systems or phenomena are involved

---

# Scope

Define what **is included** and **excluded**.

## Included

Examples:

- theoretical foundations
- empirical interpretability techniques
- mechanistic studies of neural circuits
- interpretability benchmarks

## Excluded

Examples:

- generic explainable AI methods not related to mechanistic approaches
- high level policy discussions
- unrelated machine learning techniques

Agents should avoid ingesting sources outside the defined scope.

---

# Subtopics of Interest

List major areas that should appear in the ontology.

Example:

- transformer circuits
- activation patching
- probing methods
- causal tracing
- mechanistic feature analysis
- interpretability benchmarks
- circuit discovery methods

Agents should prioritize papers and concepts related to these subtopics.

---

# Key Concepts (Optional)

List known important concepts if available.

Example:

- induction heads
- superposition
- attention circuits
- feature visualization

Agents should ensure these concepts exist in the concept graph.

---

# Key Papers (Optional)

List foundational or must-include papers.

Example:

- Attention Is All You Need
- A Mathematical Framework for Transformer Circuits

Agents should ingest these early when possible.

---

# Goals of the Vault

The vault should become a structured research knowledge base including:

- atomic **concept notes**
- summaries of **key papers**
- curated **Maps of Content (MOCs)**
- structured **ontology nodes**
- **citation maps** and clusters
- **open research questions**
- **research ideas**
- a strongly connected **knowledge graph**

The vault should prioritize **understanding and synthesis**, not just collection.

---

# Preferred Sources

Sources should be prioritized in this order:

1. peer-reviewed papers
2. survey and review papers
3. preprints (arXiv, etc.)
4. textbooks
5. Wikipedia
6. high-quality technical blog posts

Agents should prefer **structured academic metadata sources**.

---

# MCP Tool Guidance

Preferred MCP tools for discovery:

1. **arxiv** — preprints and paper access
2. **semanticscholar** — citation graph and metadata
3. **openalex** — broad academic discovery
4. **latest_science** — new research scanning

Fallback:

5. **playwright** — retrieving webpages when APIs are insufficient

Agents should prefer structured sources over scraped webpages.

---

# Paper Prioritization Strategy

When selecting papers to ingest, prioritize:

1. survey papers
2. foundational papers
3. bridge papers connecting subfields
4. highly cited papers
5. emerging papers in growing clusters

Avoid ingesting many peripheral papers early.

---

# Expected Outputs

Over time the vault should contain:

### Topics
High-level entry points to the field.

### Ontology
Structured conceptual hierarchy of the domain.

### Papers
Structured summaries of key research papers.

### Concepts
Atomic concept notes derived from papers.

### Citation Maps
Clusters of related papers.

### Literature Reviews
Synthesis of the current state of the field.

### Questions
Open research questions.

### Research Ideas
Potential research directions and hypotheses.

---

# Agent Tasks

The agent should perform the following tasks iteratively.

1. discover relevant sources
2. ingest high quality papers
3. extract atomic concepts
4. expand the ontology
5. connect notes through meaningful links
6. build citation maps
7. generate literature reviews
8. detect research gaps
9. create research questions and ideas

Agents should proceed conservatively and prioritize accuracy over volume.

---

# Quality Guidelines

Agents must:

- never invent papers
- never invent citations
- avoid duplicate concepts
- prefer conservative stub notes when uncertain
- link notes using meaningful relationships

If uncertain:

- mark `confidence: low`
- create a review note in `00-Inbox`.

---

# Success Criteria

The vault should eventually provide:

- a navigable map of the research field
- structured summaries of major papers
- a well-linked concept graph
- synthesis of the literature
- identification of open research problems
