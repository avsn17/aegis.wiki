# Command Reference

All AEGIS commands work as typed inside the **Web Console** and **Interactive Shell (`./w`)**. In standard terminals (Bash/Zsh), use the **CLI Short Form** or wrap `$` commands in single quotes.

---

## Core & Mistake Commands

| Conceptual Form | CLI Short Form | Arguments / Flags | Action |
| :--- | :--- | :--- | :--- |
| `./w$add` | `./w add` | `<word> [-d "def"] [-s syn] [-a ant] [-r rel]` | Add a word (fetches definition online unless `-d` is given; routes to Mistakes if none found). |
| `./w$dictionary` | `./w dictionary` | `[filter]` | Display defined words in the main dictionary. |
| `./w/net` | `./w net` | — | Display clusters, bridging nodes, and inferred links. |
| `./w/conversation` | `./w conversation` | `[message]` | Generate an original sentence or reply to a prompt via network walk. |
| `./w -dictionary` | `./w mistakes dictionary` | `[filter]` | List undefined words in the **Mistake Dictionary** with *"did you mean"* matches. |
| `./w -net` | `./w mistakes net` | — | Display the spelling-similarity and relation network of undefined words. |

### `add` Flags
* `-d "definition"` — Custom definition (promotes a word out of Mistakes if already listed).
* `-s w1,w2` — Synonyms
* `-a w1,w2` — Antonyms
* `-r w1,w2` — Related associations

---

## Shell Escaping (Bash / Zsh)
* **Terminal:** Use `./w add word` or `'./w$add word'` (unquoted `$add` expands as an empty shell variable). `./w -dictionary` and `./w -net` work unquoted.
* **Interactive Shell (`./w`) & Web Console:** Every command works unquoted as typed.

---

## Project Scripts

| Command | Action |
| :--- | :--- |
| `npm start` | Start web interface at `http://localhost:3000` |
| `node bin/aegis.js seed` | Load 13 starter words into `data/aegis.json` |
| `node bin/aegis.js net` | Print semantic network analysis in terminal |
| `node bin/aegis.js` | Open the interactive `./w` shell |
| `npm test` | Run offline smoke tests |
