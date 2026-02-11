# Analysis of Reasoning Capabilities and Failure Modes

This document summarizes qualitative observations from the archived
LLM graph reasoning experiments in `Prompt_experiments.ipynb`.

---

## 1. Arithmetic vs. Structural Reasoning Gap

A recurring pattern across all datasets was a mismatch between
explicit mathematical reasoning and final predictions.

- When prompted with Chain-of-Thought instructions involving
  modularity-based objectives, the model frequently produced
  incorrect or fabricated intermediate numerical values.
- Despite this, final community assignments were often correct
  for locally well-connected nodes.

**Interpretation:**  
The model appears to rely on structural heuristics derived from
adjacency patterns rather than faithfully executing mathematical
operators.

---

## 2. Local Context Dominance

Restricting the prompt context to **immediate neighbors only**
often produced results comparable to global-context prompts.

- Performance remained stable when limiting reasoning to 1-hop
  neighborhoods.
- Accuracy degraded rapidly when reasoning required consistent
  multi-hop aggregation.

**Interpretation:**  
LLM-based community inference is driven primarily by **local
homophily**, not global graph structure.

---

## 3. Multi-Hop and Dense Graph Failure Modes

For dense graphs or prompts requiring reasoning beyond two hops:

- The model hallucinated edges or ignored existing connections.
- Reasoning chains became verbose but internally inconsistent.

**Interpretation:**  
Chain-of-Thought improves transparency but does not guarantee
topological correctness in graph reasoning tasks.

---

## 4. Implications

These observations suggest that prompt-only LLMs are unsuitable
as standalone graph solvers.  
They are better positioned as components in **hybrid systems**,
augmenting graph-native methods (e.g., GNNs or algorithmic tools)
rather than replacing them.
