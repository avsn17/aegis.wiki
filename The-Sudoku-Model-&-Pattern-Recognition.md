# The Sudoku Model & Pattern Recognition

**How constraint resolution, subconscious pattern matching, and graph topology uncover hidden linguistic structures in AEGIS.**

---

## 1. Cognitive Inspiration: How Humans Solve Sudoku

When solving a Sudoku puzzle, humans rarely operate like a brute-force algorithm testing every permutation from `1` to `9` in every empty cell. Instead, human cognition relies on a blend of **conscious deduction** and **subconscious pattern recognition**:

* **Structural Elimination:** Noticing that a number cannot exist in a row or box because surrounding constraints forbid it.
* **Relational Triangulation:** Seeing how two distant cells force a third cell into a specific state, even when no direct neighbor reveals the answer.
* **Gestalt Pattern Recognition:** Recognizing familiar shapes (such as *X-Wings* or *naked pairs*) intuitively before articulating the mathematical rule behind them.

AEGIS asks a core cognitive question: **What happens when we translate this style of constraint-based pattern recognition from numbers on a 9×9 grid to words in an evolving semantic network?**

---

## 2. Translating Sudoku to Semantic Graphs

In AEGIS, there is no fixed grid and no predefined list of valid answers. Instead, the "puzzle" is the user's growing vocabulary, and the "constraints" are the semantic relationships between words.

| Sudoku Concept | AEGIS Linguistic Equivalent |
| :--- | :--- |
| **Grid Cells** | Words (nodes) in the personal dictionary |
| **Given Clues** | Explicit definitions, synonyms, antonyms, and associations |
| **Row / Column / Box Rules** | Shared semantic neighborhoods and contextual overlap |
| **Eliminating Contradictions** | Separating opposing clusters via antonym contrast |
| **Deducing an Empty Cell** | Proposing a dashed **inferred link** between two unconnected words |

---

## 3. How AEGIS Performs Pattern Recognition

AEGIS currently combines two complementary graph passes to reveal emergent structure:

### Pass 1: Weighted Label Propagation (Organic Clustering)
Before inferring missing links, AEGIS identifies thematic neighborhoods:
1. Every word starts with its own unique cluster label.
2. Across multiple iterations, each node inspects its connected neighbors—weighing strong direct relations (like synonyms and shared definition terms) higher than weak ones.
3. Each word adopts the dominant label of its neighborhood until stable **semantic clusters** emerge.

### Pass 2: The Constraint Pass (Inferred Links)
Once explicit and implicit edges are mapped, AEGIS runs a Sudoku-inspired triangulation pass:
1. It scans the graph for pairs of words (A, B) that have **no direct connection** (neither a shared synonym/antonym nor a mention in each other's definitions).
2. It checks whether A and B share **at least two common neighbors** (C, D) in the network.
3. If two unconnected words are repeatedly anchored to the same surrounding concepts, their structural context implies a hidden relationship. AEGIS renders this hypothesis as a **dashed inferred link** in both the CLI (`./w/net`) and the interactive web graph.

```text
   [ Word C ]
    /      \
   /        \
[ Word A ] - - - [ Word B ]   <-- Dashed Inferred Link (0 direct edges, ≥2 shared neighbors)
   \        /
    \      /
   [ Word D ]
```

---

## 4. What Inferred Links Achieve

* **Bridging Conceptual Gaps:** Surfaces analogies and thematic parallels the user never explicitly defined.
* **Guiding the Conversation Engine:** During a network walk (`./w/conversation`), inferred links allow AEGIS to leap across adjacent ideas rather than repeating the same rigid definition paths.
* **Highlighting Missing Vocabulary:** When multiple inferred links cluster around a conceptual gap, they often reveal a missing bridge word waiting to be added to the dictionary.

---

## 5. Experimental Scope & Future Directions

> **Important Note:** The Sudoku constraint pass is **one experimental model** within AEGIS, not the defining boundary of the system.

Because AEGIS is an open framework for exploring emergent cognition, future experiments will test and compare additional pattern-recognition models alongside or in place of neighbor triangulation:

* **Contradiction & Antonym Tension:** Using antonym pairs as negative constraints (similar to Sudoku exclusions) to prevent opposing concepts from merging into the same cluster.
* **Graph Centrality & Structural Roles:** Identifying "hub" words vs. "bridge" words using betweenness centrality.
* **Vector Embeddings:** Comparing topological inference (graph shape) against statistical semantic similarity (word vectors).
* **Temporal Emergence:** Tracking how inferred links solidify into explicit connections—or dissolve—as the user's vocabulary grows over time.

---

### Related Wiki Pages
* **[[The Semantic Network]]** — How explicit edges, shared tokens, and hollow bridging nodes are constructed.
* **[[Linguistic Personality & Conversation Engine]]** — How clusters and inferred links influence sentence generation.
* **[[Experiment Log & Roadmap]]** — Active tests and upcoming cognitive models.
