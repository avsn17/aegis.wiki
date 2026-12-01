Welcome to the aegis wiki!

# Welcome to the AEGIS Wiki!

**Adaptive Emergent Graph & Intelligence System**  
*An experimental framework exploring emergent linguistic identity through semantic networks, pattern recognition, and evolving relationships between words.*

> *"From individual words to relationships. From relationships to patterns. From patterns to emergent linguistic structures."*

---

## What is this Wiki?

While the main `README.md` provides a high-level overview and quick setup, this Wiki documents the **cognitive theories, graph algorithms, command specifications, and experimental notes** behind AEGIS.

### Core Research Question
> **How can relationships between individual pieces of information develop into complex structures that exhibit patterns, meaning, and a recognizable linguistic identity?**

---

## Wiki Navigation

### Getting Started
* **[[Installation & Setup]]** — Running AEGIS locally, seeding starter vocabulary, and deploying to Vercel.
* **[[Command Reference]]** — Complete guide to conceptual commands (`./w$add`, `./w/net`), CLI short forms, and interactive shell usage.

### Core Concepts & Theory
* **[[The Semantic Network]]** — How definitions, explicit tags, shared tokens, and hollow bridging nodes form a living graph.
* **[[The Sudoku Model & Pattern Recognition]]** — How constraint-based inference and weighted label propagation uncover hidden structures.
* **[[The Mistake Dictionary]]** — How undefined words are isolated, linked by spelling similarity, and promoted into the main graph.

### Engines & Architecture
* **[[Linguistic Personality & Conversation Engine]]** — How graph density, word length, and synonym/antonym contrast shape AEGIS's voice and network walks.
* **[[System Architecture & Data Format]]** — Inside `data/aegis.json`, `localStorage` syncing, and API integrations (Free Dictionary API & Cambridge Dictionary).

### Research & Roadmap
* **[[Experiment Log & Roadmap]]** — Active hypotheses, completed milestones, and upcoming cognitive models.

---

## Quick Orientation

| Environment | Best Used For | Storage |
| :--- | :--- | :--- |
| **Web Interface (Vercel)** | Interactive graph exploration, **Main / Mistakes** toggling, visual clustering | Browser `localStorage` (with JSON Export/Import) |
| **Interactive Shell (`./w`)** | Typing conceptual commands (`./w$add`, `./w/conversation`) without Bash escaping | `data/aegis.json` |
| **CLI (`node bin/aegis.js`)** | Scripting, seeding starter data, quick terminal queries | `data/aegis.json` |


### AEGIS Wiki
* **[[Home]]**
* **Getting Started**
  * [[Installation & Setup]]
  * [[Command Reference]]
* **Core Systems**
  * [[The Semantic Network]]
  * [[The Sudoku Model & Pattern Recognition]]
  * [[The Mistake Dictionary]]
* **Engines & Internals**
  * [[Linguistic Personality & Conversation Engine]]
  * [[System Architecture & Data Format]]
* **Research**
  * [[Experiment Log & Roadmap]]


# Command Reference

AEGIS supports conceptual commands across the **Web Console** and **Interactive Shell (`./w`)**, alongside Bash-safe CLI short forms.

## All Commands

| Conceptual Form | CLI Short Form | Arguments & Flags | Description |
| :--- | :--- | :--- | :--- |
| `./w$add` | `./w add` | `<word> [-d "def"] [-s syn,syn] [-a ant,ant] [-r rel,rel]` | Adds a word. Looks up definitions online unless `-d` is specified. |
| `./w$dictionary` | `./w dictionary` | `[filter]` | Lists all defined words in the main dictionary (optionally filtered). |
| `./w/net` | `./w net` | — | Computes and displays clusters, bridging nodes, and inferred links. |
| `./w/conversation` | `./w conversation` | `[message]` | Generates an original sentence or responds to your message via a network walk. |
| `./w -dictionary` | `./w mistakes dictionary` | `[filter]` | Displays words stored in the **Mistake Dictionary** (no definition). |
| `./w -net` | `./w mistakes net` | — | Displays the spelling-similarity and relation network of undefined words. |

## Shell Escaping Rules
In Bash/Zsh, `$add` and `$dictionary` are interpreted as environment variables. When running directly in a standard terminal:
* **Recommended:** Use the short forms (`./w add emergence -s pattern`).
* **Alternative:** Wrap conceptual commands in single quotes (`'./w$add emergence'`).
* **No escaping needed:** Inside the interactive shell (`node bin/aegis.js` or `./w`) and the Web Console.

# The Sudoku Model & Pattern Recognition

## Inspiration: Human Constraint Resolution
When humans solve a Sudoku puzzle, they rarely brute-force every possible number combination. Instead, they rely on structural intuition—spotting patterns, eliminating contradictions, and deducing missing relationships from surrounding constraints.

## How AEGIS Applies This to Language
AEGIS translates this process from numbers on a grid to words in a semantic graph:

1. **Explicit & Implicit Edges:** Words first connect via definitions, synonyms, antonyms, and shared definition vocabulary.
2. **Weighted Label Propagation (Clustering):** Nodes iteratively adopt the dominant cluster label of their strongest neighbors, organically grouping vocabulary into thematic neighborhoods.
3. **The Constraint Pass (Inferred Links):** AEGIS scans for unconnected word pairs $(A, B)$ that share at least two common neighbors $(C, D)$. Even without an explicit dictionary link, their structural overlap triggers a dashed **inferred link**, hypothesizing a latent semantic relationship.

> **Research Note:** The Sudoku constraint pass is one modular experiment within AEGIS. Future iterations will compare this approach against graph centrality metrics and vector embeddings.

