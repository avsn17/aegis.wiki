<div align="center">

# Welcome to the AEGIS Wiki!
### Adaptive Emergent Graph & Intelligence System

*An experimental framework exploring emergent linguistic identity through semantic networks, pattern recognition, and evolving relationships between words.*

> **"From individual words to relationships. From relationships to patterns. From patterns to emergent linguistic structures."**

[Explore Wiki Directory](#wiki-directory) • [Quick Start](#quick-start) • [Command Cheat Sheet](#command-cheat-sheet) • [Environments](#environments--storage)

</div>

---

## About This Wiki

While the main `README.md` introduces the project, this Wiki serves as the **living research notebook and technical manual** for AEGIS—documenting its cognitive theories, graph algorithms, command specifications, and experiment logs.

### Core Research Question
> **How can relationships between individual pieces of information develop into complex structures that exhibit patterns, meaning, and a recognizable linguistic identity?**

---

## Wiki Directory

| Getting Started | Core Concepts & Theory |
| :--- | :--- |
| **[[Installation & Setup]]**<br><sub>Run AEGIS locally, seed starter words, and deploy to Vercel.</sub> | **[[The Semantic Network]]**<br><sub>How definitions, explicit tags, shared tokens, and hollow bridging nodes form a living graph.</sub> |
| **[[Command Reference]]**<br><sub>Full syntax for conceptual commands, CLI short forms, and shell escaping rules.</sub> | **[[The Sudoku Model & Pattern Recognition]]**<br><sub>How constraint-based inference and weighted label propagation uncover hidden structures.</sub> |
| | **[[The Mistake Dictionary]]**<br><sub>How undefined words are isolated, linked by spelling similarity, and promoted into the main graph.</sub> |

| Engines & Architecture | Research & Roadmap |
| :--- | :--- |
| **[[Linguistic Personality & Conversation Engine]]**<br><sub>How graph density, word length, and synonym/antonym contrast shape AEGIS's voice.</sub> | **[[Experiment Log & Roadmap]]**<br><sub>Active cognitive hypotheses, completed milestones, and upcoming graph models.</sub> |
| **[[System Architecture & Data Format]]**<br><sub>Inside `data/aegis.json`, browser `localStorage` syncing, and dictionary APIs.</sub> | |

---

## Quick Start

```bash
npm start                      # Launch the interactive web app at http://localhost:3000
node bin/aegis.js seed         # Load 13 starter words into data/aegis.json
node bin/aegis.js net          # Inspect the semantic network, clusters, and inferred links
node bin/aegis.js              # Start the interactive shell (./w)
npm test                       # Run offline smoke tests
```

---

## Command Cheat Sheet

AEGIS supports conceptual commands in the **Web Console** and **Interactive Shell (`./w`)**, alongside Bash-safe CLI short forms:

| Conceptual Form | CLI Short Form | Arguments & Flags | Purpose |
| :--- | :--- | :--- | :--- |
| `./w$add` | `./w add` | `<word> [-d "def"] [-s syn] [-a ant] [-r rel]` | Add a word (fetches definitions online unless `-d` is given). |
| `./w$dictionary` | `./w dictionary` | `[filter]` | List all defined words in the main dictionary. |
| `./w/net` | `./w net` | — | Compute and display clusters, bridging nodes, and inferred links. |
| `./w/conversation` | `./w conversation` | `[message]` | Generate original sentences or reply to a prompt via network walks. |
| `./w -dictionary` | `./w mistakes dictionary` | `[filter]` | Display words in the **Mistake Dictionary** (no definition). |
| `./w -net` | `./w mistakes net` | — | View the spelling-similarity and relation network of undefined words. |

> **Bash / Zsh Tip:** Standard terminals interpret `$add` and `$dictionary` as variables. In a terminal, either use the CLI short forms (`./w add emergence -s pattern`) or wrap conceptual commands in single quotes (`'./w$add emergence'`). No escaping is needed inside the `./w` shell or Web Console.

---

## Environments & Storage

| Environment | Best Used For | Data Storage |
| :--- | :--- | :--- |
| **Web Interface (Vercel)** | Interactive graph exploration, **Main / Mistakes** toggling, visual clustering | Browser `localStorage` *(supports JSON Export / Import)* |
| **Interactive Shell (`./w`)** | Typing conceptual commands (`./w$add`, `./w/conversation`) directly | Local `data/aegis.json` |
| **CLI (`node bin/aegis.js`)** | Scripting, seeding starter vocabulary, fast terminal queries | Local `data/aegis.json` |

---

## At a Glance: The Sudoku Model

Inspired by how humans solve Sudoku through **structural intuition rather than brute force**, AEGIS uncovers latent meaning in two passes:
1. **Weighted Label Propagation:** Groups tightly linked vocabulary into organic semantic clusters.
2. **Constraint Inference:** Scans for unconnected word pairs `(A, B)` sharing at least two common neighbors `(C, D)` and proposes a dashed **inferred link** between them.

*Read the full breakdown in **[[The Sudoku Model & Pattern Recognition]]**.*

---

<div align="center">
  <sub><strong>AEGIS Wiki</strong> • An open exploration of language, cognition, and emergence.</sub>
</div>

### AEGIS Wiki
* **[[Home]]**

**Getting Started**
* [[Installation & Setup]]
* [[Command Reference]]

**Core Concepts**
* [[The Semantic Network]]
* [[The Sudoku Model & Pattern Recognition]]
* [[The Mistake Dictionary]]

**Engines & Internals**
* [[Linguistic Personality & Conversation Engine]]
* [[System Architecture & Data Format]]

**Research**
* [[Experiment Log & Roadmap]]
