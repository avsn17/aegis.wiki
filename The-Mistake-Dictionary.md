<div align="center">

# The Mistake Dictionary
### Quarantine, Spelling Similarity & Semantic Promotion

*How AEGIS handles undefined words, typos, and unverified concepts without polluting the primary semantic network.*

[How It Works](#1-why-a-mistake-dictionary) • [The Mistake Network](#2-the-mistake-network) • [Promotion Workflow](#3-promoting-words-to-the-main-dictionary) • [Commands & UI](#4-commands--web-interface)

</div>

---

## 1. Why a Mistake Dictionary?

In an emergent semantic network, **noise degrades pattern recognition**. If misspelled words, invented terms, or lookup failures are inserted directly into the primary graph without definitions, they create broken clusters and misleading inferred links.

Rather than silently discarding unknown words, AEGIS routes them into a parallel holding space: the **Mistake Dictionary**.

A word enters the Mistake Dictionary automatically whenever you run `./w$add <word>` and **both** of the following are true:
1. You did not supply a custom definition via the `-d` flag.
2. The online dictionary lookup (Free Dictionary API) returned no definition—either because the word was misspelled, does not exist in standard dictionaries, or the CLI was run offline.

> **Cognitive Parallel:** Just as humans hold unfamiliar or uncertain words in short-term working memory—linking them by sound, spelling, or context until their true meaning is learned—AEGIS isolates undefined entries in their own sandbox network until you define them.

---

## 2. The Mistake Network

Words in the Mistake Dictionary are not simply stored in a flat list; they form their own separate semantic graph (`./w -net`), connected through three mechanisms:

| Connection Type | How It Works |
| :--- | :--- |
| **User-Supplied Relations** | If you added an undefined word with explicit flags (e.g., `./w add florp -s pattern -r system`), those synonyms, antonyms, and associations still link it to related entries. |
| **Spelling Similarity** | AEGIS compares character structure and edit distance between undefined words to group probable typos or morphological variants together. |
| *"Did You Mean?"* **Suggestions** | Every entry in the Mistake Dictionary is compared against your **Main Dictionary** to suggest close spelling matches—helping you immediately spot typos like `emergance` → `emergence`. |

---

## 3. Promoting Words to the Main Dictionary

The Mistake Dictionary is reversible. If a word landed there because of an offline lookup, a neologism (a newly coined term), or a specialized domain concept, you can **promote** it to the main network at any time by giving it a definition:

```bash
# 1. Word added offline or without a definition -> routed to Mistake Dictionary
./w add qualia -r consciousness,perception

# 2. Check the Mistake Dictionary to confirm it is waiting for a definition
./w -dictionary

# 3. Supply a definition -> automatically removes it from Mistakes and promotes it to Main
./w add qualia -d "Internal and subjective component of sense perceptions"
```

Once promoted:
1. The entry is removed from the Mistake Dictionary.
2. It joins the **Main Semantic Network** as a solid defined node.
3. All previously attached synonyms, antonyms, and relations immediately integrate into the primary graph's clustering and Sudoku constraint passes.

---

## 4. Commands & Web Interface

### CLI & Interactive Shell Commands

| Conceptual Command | CLI Short Form | Action |
| :--- | :--- | :--- |
| `./w -dictionary [filter]` | `./w mistakes dictionary [filter]` | Lists all undefined words currently stored in the Mistake Dictionary, along with *"did you mean"* suggestions. |
| `./w -net` | `./w mistakes net` | Displays the network topology, spelling-similarity edges, and relation links among undefined words. |
| `./w$add <word> -d "..."` | `./w add <word> -d "..."` | Defines an existing Mistake Dictionary entry and promotes it to the Main Dictionary. |

### Web Interface Toggle
In the Vercel web application:
1. Locate the **Main / Mistakes** switch directly above the interactive graph canvas.
2. Switch to **Mistakes** to visually inspect undefined words, spelling clusters, and *"did you mean"* matches.
3. Click any mistake node to inspect its links or supply a definition to promote it live in the browser.

---

### Related Wiki Pages
* **[[The Semantic Network]]** — How defined words and hollow bridging nodes behave in the primary graph.
* **[[Command Reference]]** — Full syntax and shell escaping rules for all commands.
* **[[System Architecture & Data Format]]** — How Main and Mistake entries are stored inside `data/aegis.json`.
