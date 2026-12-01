# The Semantic Network

**How isolated dictionary entries connect through explicit tags, shared definitions, and hollow bridging nodes to form an evolving knowledge graph.**

---

## 1. Beyond a Static Dictionary

In a traditional dictionary, words are stored alphabetically as isolated islands of text. Even if Word A mentions Word B in its definition, there is no structural awareness of how concepts cluster, reinforce, or oppose one another.

In AEGIS, every word introduced via `./w$add` becomes a **node** inside a dynamic, weighted **semantic network** (`./w/net`). Meaning is not treated as a static string—it emerges from the topology of connections surrounding each word.

---

## 2. Node Types

AEGIS distinguishes between two kinds of nodes in the main semantic graph:

| Node Type | Appearance | Description |
| :--- | :--- | :--- |
| **Defined Word Node** | Solid node | A word explicitly added to your personal dictionary with a definition (either user-supplied via `-d` or fetched from the Free Dictionary API). |
| **Hollow Bridging Node** | Hollow / outlined node | An external word that has **not** yet been added to your dictionary, but is pointed to by **two or more** defined entries (via synonyms, antonyms, associations, or definition mentions). |

### Why Hollow Bridging Nodes Matter
Hollow bridging nodes act as **structural scaffolding** for your growing vocabulary:
* They prevent disconnected "islands" in your graph by linking entries that reference the same underlying concept.
* They serve as organic prompts for what to teach AEGIS next—once you add and define a hollow bridging word (`./w$add <word>`), it transforms into a solid node and immediately inherits all of its existing connections.

---

## 3. Edge Types (How Words Connect)

AEGIS builds connections between words across **five layers**—combining intentional user input with automatic text analysis:

### Explicit Relations (User-Supplied & API-Fetched)
1. **Synonyms (`-s`):** Strong positive edges linking words with overlapping meanings.
2. **Antonyms (`-a`):** Contrast edges linking opposing concepts (which also feed into the Personality Engine's contrast metric).
3. **Associations / Related Terms (`-r`):** Custom conceptual links defined by the user (e.g., linking `sudoku` → `cognition`).

### Implicit Relations (Discovered Automatically)
4. **Direct Definition Mentions:** If Word A appears inside Word B's definition text, AEGIS creates a directional semantic link between them.
5. **Shared Definition Vocabulary:** AEGIS tokenizes definitions (filtering out common stop words) and links words whose definitions share significant overlapping terms.

### Inferred Relations (Pattern Exploration)
6. **Dashed Inferred Links:** Proposed during the **Sudoku-style constraint pass** whenever two unconnected words share at least two common neighbors. *(See [[The Sudoku Model & Pattern Recognition]] for details.)*

---

## 4. Network Evolution Over Time

The semantic network is designed to change qualitatively as its scale increases:

* **Early Stage (1–15 words):** Sparse connections dominated by explicit `-s` / `-r` tags and hollow bridging nodes.
* **Mid Stage (15–50 words):** Shared definition vocabulary begins weaving separate entries together; weighted label propagation groups words into distinct **semantic clusters**.
* **Mature Stage (50+ words):** Dense neighborhoods trigger **inferred links**, revealing latent analogies and giving the Conversation Engine rich pathways for multi-hop walks.

---

## 5. Exploring the Network

### In the CLI / Interactive Shell
Running `./w/net` (or `./w net`) outputs:
* Total node and edge counts (broken down by explicit, implicit, bridging, and inferred links).
* Detected thematic clusters from weighted label propagation.
* Newly proposed inferred links and active hollow bridging nodes.

### In the Web Interface
The Vercel web app renders the network interactively:
* **Inspect Nodes:** Click any word to view its definition, Cambridge Dictionary reference link, cluster assignment, and neighbors.
* **Main / Mistakes Switch:** Toggle between the main semantic network and the separate graph of undefined words (*see [[The Mistake Dictionary]]*).
* **Export / Import:** Save your network state as JSON to back up your graph or transfer it between the browser and the CLI (`data/aegis.json`).

---

### Related Wiki Pages
* **[[The Sudoku Model & Pattern Recognition]]** — How clusters and dashed inferred links are computed.
* **[[The Mistake Dictionary]]** — How undefined words form their own parallel network.
* **[[Linguistic Personality & Conversation Engine]]** — How AEGIS traverses the network to generate sentences.
