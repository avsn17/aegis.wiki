# Linguistic Personality & Conversation Engine

**How AEGIS derives an evolving voice from its semantic graph and turns network walks into original sentences.**

---

## 1. Emergent Linguistic Personality

Rather than relying on hardcoded persona prompts, AEGIS computes a live **linguistic profile** directly from the structure of your personal dictionary. As your vocabulary grows, AEGIS's conversational style evolves with it.

### Personality Metrics

| Graph Signal | What It Measures | Behavioral Effect |
| :--- | :--- | :--- |
| **Vocabulary Size** | Total number of defined words in the main network | Determines overall expressiveness and lexical range. |
| **Average Word Length** | Mean character length across stored vocabulary | Shifts tone from concise and direct to abstract and complex. |
| **Recurring Definition Themes** | High-frequency tokens appearing across multiple definitions | Establishes core conceptual motifs AEGIS gravitates toward. |
| **Synonym / Antonym Contrast** | Ratio of reinforcing synonyms vs. opposing antonyms | Balances harmonizing statements against dialectical/contrasting phrasing. |
| **Network Density** | Ratio of active connections to total possible node pairs | Controls how often AEGIS asks **inquisitive questions** (sparse graphs prompt more curiosity) vs. making declarative statements (dense graphs). |

---

## 2. The Conversation Engine (Network Walks)

When you run `./w/conversation [message]`, AEGIS generates language by **walking through its semantic network** rather than pulling canned templates:

1. **Entry Point Selection:**
   * **With a message:** AEGIS tokenizes your prompt, matches words against nodes in your dictionary, and selects the strongest matching word as its starting node.
   * **Without a message:** AEGIS picks a high-weight or newly connected node to initiate an unprompted thought.
2. **Weighted Traversal:**
   * Guided by its personality weights, AEGIS steps across adjacent edges—choosing among **synonyms**, **antonyms**, **associations**, **shared definition links**, and **dashed inferred links**.
3. **Sentence Synthesis:**
   * Each edge traversed translates into a relational clause, weaving traversed nodes and their definition fragments into an original sentence—and appending a follow-up question when the personality's curiosity threshold triggers.

---

## 3. Usage Examples

```bash
# Spontaneous thought generated from the current network
./w conversation

# Prompted reply anchored to words in your message
./w conversation "How do patterns connect to emergence?"
```

---

### Related Wiki Pages
* **[[The Semantic Network]]** — How explicit, implicit, and bridging edges are weighted.
* **[[The Sudoku Model & Pattern Recognition]]** — How dashed inferred links create novel traversal paths.
* **[[Command Reference]]** — Full syntax for `./w/conversation`.
