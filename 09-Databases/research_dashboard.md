# Research Dashboard

This dashboard summarizes the current state of the research vault and highlights areas for expansion.

---

## Papers in the Vault

```dataview
TABLE year, authors
FROM "04-Papers"
SORT year DESC
````

Purpose:
Quick overview of all ingested papers.

---

# Recently Added Papers

```dataview
TABLE file.ctime as Created
FROM "04-Papers"
SORT file.ctime DESC
LIMIT 10
```

Purpose:
Helps track recent ingestion.

---

## Concepts with Few Supporting Papers

Concepts supported by very few papers may indicate weak evidence or research gaps.

```dataview
TABLE evidence_for
FROM "03-Concepts"
WHERE length(evidence_for) < 2
```

Possible actions:

* find additional supporting papers
* refine concept definition
* mark as speculative

---

## Papers Without Concepts

These papers still need concept extraction.

```dataview
TABLE authors
FROM "04-Papers"
WHERE length(about) = 0
```

Agent prompt suggestion:

```
Extract atomic concepts from these papers.
```

---

## Concepts Without Links

Concepts that may be isolated in the graph.

```dataview
TABLE file.outlinks
FROM "03-Concepts"
WHERE length(file.outlinks) < 2
```

Possible actions:

* connect to ontology
* connect to related concepts
* connect to supporting papers

---

## Research Ideas

```dataview
TABLE idea_type, file.ctime
FROM "07-Research_Ideas"
SORT file.ctime DESC
```

Purpose:
Track emerging research directions.

---

## Open Questions

```dataview
TABLE file.ctime
FROM "06-Questions"
SORT file.ctime DESC
```

Purpose:
Monitor unresolved issues.

---

## Literature Reviews

```dataview
TABLE topics
FROM "08-Literature_Reviews"
```

Purpose:
High-level synthesis notes.

---

## Ontology Coverage

```dataview
TABLE category, part_of
FROM "10-Ontology"
```

Purpose:
View conceptual structure of the field.

---

## Citation Maps

```dataview
TABLE cluster
FROM "11-Citation_Maps"
```

Purpose:
Explore citation clusters and research areas.

---

## Weak Areas of the Graph

Potential research opportunities:

```dataview
TABLE file.name
FROM "03-Concepts"
WHERE length(evidence_for) <= 1
```

---

# Agent Task Suggestions

If many papers have no concepts:

→ run concept extraction prompt.

If ontology is sparse:

→ run ontology expansion prompt.

If literature reviews are missing:

→ run literature review prompt.

If many concepts have little evidence:

→ run research gap detection.
