# INVESTIGATE-PKM (draft of this readme, will be improved)

- Based on LLM-Wiki and OKF 0.3, this project builds a Python investigation tool with AI API calls and a dashboard for an Obsidian knowledge base.
- Instead of brute-force reading the entire `INDEX.md`, a token-saving recursive approach is used.
- The problematic duality of *Entity/Concept* is abandoned in favor of a broad palette of types and forms (for templates).
- The role of the *Human-in-the-Loop* is explicitly required.

See **Deviations from LLM-Wiki / OKF**

| File | Description |
| :--- | :--- |
| `Taxonomy.md` | Enclosed taxonomy of the YAML frontmatter, extended by keywords & synonyms |
| `AGENT.md` | Will follow... |
| `template_example.md` | WIP |
| `investigate.py` | Under construction / AI-Terminal, Dashboard, Tools |

---

## Intention of My PKM

In an information landscape saturated with disinformation, ideology, and propaganda, this PKM aims for evidence-based knowledge curation beyond personal bias. Working without an editorial team, an LLM handles the editorial groundwork—despite known risks such as hallucinations, sycophancy, and training biases.

The knowledge base covers both scientific questions (e.g., anthropogenic climate change) and complex political topics (e.g., degrowth, resource entropy). To avoid fallacies and echo chambers, the LLM is bound to strict fact-checking, source criticism, author background checks, and a dedicated **Devil's Advocate (Advocatus Diaboli)** role. The core lies in sharpened LLM roles, agentic-recursive verification, and the systematic scrutiny of entire chains of argumentation.

**Means of Research:**
- **AI Interviews:** Exploratory screening of topics, clarifying concepts through discussion, searching for proofs of concept, and developing follow-up questions; a Devil's Advocate specifically challenges personal echo chambers.
- **Specialized Research APIs:** Automated queries to external knowledge and fact-checking services.
- **Multimodal Ingest:** Integrating web clips, snapshots, screenshots, scans (books, newspapers), other media, feeds, and self-authored texts.

All raw material is initially stored unchanged as a resource; the LLM generates a linked wiki from it.  
**Evolution Loop:** Write –> Lint –> Devil's Advocate –> Dashboard –> Review

---

## Deviations from LLM-Wiki / OKF

- The `Index.md` is not used as a central file for the wiki-linter process, removing the limitation of roughly 100 articles.

### Language Conventions & Type Taxonomy

- An Obsidian note is referred to here as an **Article** (`filename` -> Frontmatter + Body/Content).
- The strict *Entity–Concept* duality is problematic, abandoned, and uniformly treated as an **Entry** (a new article in the knowledge base). Differentiation is achieved via:
- **Types (combinable):** Actor (`Akteur`), Source (`Quelle`), Fact (`Fakt`), Definition (`Definition`), Rule (`Regel`), Idea (`Idee`), Concept (`Konzept`), Theory (`Theorie`), Method (`Methode`), Thesis (`These`), Narrative (`Narrativ`), Critique (`Kritik`), Synthesis (`Synthese`), Practice (`Praxis`), Documentation (`Dokumentation`)

---

## From Raw to Wiki

**Dataflow:** `raw` -> `pre linter` -> `LLM-curated wiki` -> `Dashboard (Human Review)`

- **Ingest & Python Pre-Linter:** A new raw source is first stripped of artifacts (meta-talk, Base64 images, excess whitespace, etc.). Questioner and respondent roles are marked with symbols (❓, 🔹). Because AI dialogue partners follow strict instructions for standardized glossary formatting, the Python parser reliably extracts glossary entries, creates dedicated articles for them, and leaves wikilinks in the text. The cleaned raw source is stored in `resources` without altering its content.
- **Condensation:** The cleaned raw source is categorized by the LLM using `type`, core terms, and their synonyms. The content of `raw` is condensed.
- **Backlink Matching:** A Python parser identifies `[[Backlinks]]` to existing articles and integrates them into the body text or lists them in the `sources` appendix. A simple search-and-replace based on full strings (word boundaries) in Python suffices for this step.
- **Internal Linting:** Next, an LLM linter run detects and logs internal content contradictions and potential additions.
- **Devil's Advocate & Layer Separation:** A Devil's Advocate LLM role leverages its broad world knowledge to add further contradictions, additions, and new questions.
    - *Devil's Advocate Role Profile (Short):* Act as a strict, evidence-based critic. Specifically identify blind spots, logical fallacies, counterpositions, and methodological weaknesses without diluting the core text.
    - *Layer Separation:* To prevent over-linting, knowledge layers in the wiki are strictly separated using dedicated, granular templates (e.g., separating primary statements/facts from meta-critique).
- **Link Validation & Human-in-the-Loop:** The edited article is written to the dashboard as a task, creating a structured *LLM – Human-in-the-Loop* workflow. Since research services can yield dozens of links, technical link validation (HTTP status checks) is offloaded asynchronously to the dashboard task (with the conscious trade-off that potential dead links temporarily enter the wiki synthesis until human review).
- **Cross-Model Revision:** A revision using a different AI as Devil's Advocate helps further improve content quality.

---

## Architecture of the Python App and Pipeline (raw Draft)

### Mode Workbench

#### New Research
Select from list:

| Type | AI | Role | Form (Template) | CSS Classes |
| :--- | :--- | :--- | :--- | :--- |
| Research | | exploratory, ... | Research | |
| ... | | | | |

#### Session History (hosted in `resources/sessions`)
- Filter: Topic, own articles, synthesis concepts, glossary...

#### Audit
- 2nd Linter, Devil's Advocate by Mistral or another AI

#### Dashboard (Tasks hosted in hidden archive)
- Current Tasks -> Jump to Mode Dashboard
- Log filter with...

#### Other Tools

### Mode Dashboard
- Fullscreen edit of the selected task (including link validation report)

### Mode AI Terminal
- Fullscreen AI dialogue (with system prompt for standardized glossary formatting)

---

### Token & Context Management

To keep token consumption and latency low, the Python pipeline should not keep the cycle (AI interview – evaluation – critique by a Devil's Advocate) persistently inside a single context window. Instead, it should compress intermediate results and regularly reset the context. The resulting separate API calls also allow different models to be used per instance and enable clear role switching via dedicated system prompts.

---

## Appendix: Part of Taxonomy

### `form`
`collection`, `guide`, `recipe`, `lyrics`, `list`, `research`, `interview`, `snippet`, `webClip`, `protocol`, `consultation`, `essay`  
*(Original German terms: Sammlung, Anleitung, Rezept, Lyrik, Liste, Recherche, Interview, Snippet, WebClip, Protokoll, Beratung, Essay)*

- **Remark:** Template follows form follows content.
- **Later improvement of the script:** Might be moved to general properties.
