---
type: concept
title: Induction Heads
topics:
  - "[[Topic - Mechanistic Interpretability]]"
part_of:
  - "[[MOC - Transformer Circuits]]"
related:
  - "[[Concept - In-context Learning]]"
prerequisites:
  - "[[Concept - Self Attention]]"
evidence_for:
  - "[[Paper - A Mathematical Framework for Transformer Circuits]]"
introduced_in: []
surveyed_in: []
status: draft
confidence: medium
reviewed: false
last_updated: 2026-03-15
---

# Induction Heads

## Definition
A proposed mechanism in transformer models where certain attention heads help continue repeated patterns by copying tokens from earlier positions.

## Mechanism
These heads are often described as attending to tokens that match a previous context pattern and then routing predictive information forward.

## Evidence
See [[Paper - A Mathematical Framework for Transformer Circuits]].

## Variants

## Implications
May help explain forms of in-context pattern continuation.

## Open Questions
Do induction heads generalize across architectures and scales?

## Related Concepts
- [[Concept - In-context Learning]]
- [[Concept - Self Attention]]

## Sources
- [[Paper - A Mathematical Framework for Transformer Circuits]]
