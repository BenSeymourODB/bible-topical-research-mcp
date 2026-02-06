# Bible Topical Research MCP Server — Implementation Plan

## 1. Project Overview

An MCP (Model Context Protocol) server that enables LLM-powered topical research across
biblical scripture, commentaries, concordances, and topical indices. The server provides
structured tools for looking up what the Bible teaches on any topic, evaluating theological
positions against scripture, and performing word studies — all while respecting user
preferences around Bible translations, reference sources, and theological tradition.

### Core Principles

1. **Source transparency** — Every claim is traceable to a specific scripture reference,
   commentary, or topical index entry. No black-box theological conclusions.
2. **Doctrinal fairness** — The tool does not presuppose a theological tradition. It
   presents evidence from the sources the user selects, notes where interpretations
   diverge, and lets the user draw conclusions.
3. **Context over proof-texting** — Scripture citations always include surrounding context
   (configurable window) so that verses are not ripped from their literary and
   argumentative context.
4. **User sovereignty** — Users control which translations, commentaries, and topical
   indices are active. Preferences are passed per-call so the LLM client can manage them
   conversationally.

---

## 2. Architecture

### 2.1 Technology Stack

| Layer | Technology |
|---|---|
| Language | TypeScript (ES2022, Node16 modules) |
| MCP SDK | `@modelcontextprotocol/sdk` (latest) |
| Transport | StdioServerTransport (local CLI / Claude Desktop) |
| Schema Validation | `zod` |
| Reference Parsing | `bible-passage-reference-parser` |
| HTTP Client | Native `fetch` (Node 18+) |
| Local Data | JSON files bundled at build time |
| Caching | In-memory LRU cache (1-hour TTL) |
| Testing | Vitest |
| Linting | ESLint + Prettier |

### 2.2 Project Structure

```
bible-topical-research-mcp/
├── src/
│   ├── index.ts                    # Server entry point, tool/resource registration
│   ├── tools/
│   │   ├── research-topic.ts       # research_topic tool
│   │   ├── evaluate-position.ts    # evaluate_position tool
│   │   ├── get-passage.ts          # get_passage tool
│   │   ├── get-commentary.ts       # get_commentary tool
│   │   ├── get-cross-references.ts # get_cross_references tool
│   │   ├── search-scripture.ts     # search_scripture tool
│   │   └── get-word-study.ts       # get_word_study tool
│   ├── resources/
│   │   ├── available-sources.ts    # MCP resource: list translations, commentaries, indices
│   │   └── source-metadata.ts      # MCP resource: theological tradition tags per source
│   ├── prompts/
│   │   ├── topical-study.ts        # Prompt template for guided topical study
│   │   └── position-evaluation.ts  # Prompt template for position evaluation
│   ├── adapters/
│   │   ├── helloao-bible.ts        # HelloAO Bible text API client
│   │   ├── helloao-commentary.ts   # HelloAO Commentary API client
│   │   └── api-bible.ts            # API.Bible client (optional, for additional translations)
│   ├── data/
│   │   ├── naves-topical.ts        # Loader for bundled Nave's Topical Bible
│   │   ├── torreys-topical.ts      # Loader for bundled Torrey's New Topical Textbook
│   │   ├── strongs-concordance.ts  # Loader for bundled Strong's Concordance
│   │   ├── cross-references.ts     # Loader for bundled TSK cross-references
│   │   └── source-registry.ts      # Source metadata, tradition tags, descriptions
│   ├── services/
│   │   ├── topic-lookup.ts         # Orchestrates topical research across indices
│   │   ├── position-evaluator.ts   # Orchestrates position evaluation with consensus
│   │   ├── passage-service.ts      # Fetches scripture text with configurable context
│   │   ├── commentary-service.ts   # Fetches and aggregates commentary
│   │   ├── word-study-service.ts   # Strong's lookups and related verse gathering
│   │   └── preference-filter.ts    # Applies user include/exclude preferences
│   └── utils/
│       ├── cache.ts                # In-memory LRU cache
│       ├── reference-parser.ts     # Wrapper around bible-passage-reference-parser
│       └── formatting.ts           # Response formatting helpers
├── data/
│   ├── naves-topical.json          # Pre-processed Nave's Topical Bible
│   ├── torreys-topical.json        # Pre-processed Torrey's New Topical Textbook
│   ├── strongs-hebrew.json         # Strong's Hebrew dictionary
│   ├── strongs-greek.json          # Strong's Greek dictionary
│   ├── cross-references.json       # TSK cross-references
│   └── source-metadata.json        # Commentary/translation tradition tags
├── scripts/
│   ├── prepare-naves.ts            # Script to parse Nave's from source into JSON
│   ├── prepare-torreys.ts          # Script to parse Torrey's from source into JSON
│   ├── prepare-strongs.ts          # Script to prepare Strong's data
│   └── prepare-cross-refs.ts       # Script to prepare TSK cross-references
├── tests/
│   ├── tools/                      # Tool-level integration tests
│   ├── services/                   # Service unit tests
│   ├── adapters/                   # API adapter tests (with mocks)
│   └── data/                       # Data loader tests
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── .eslintrc.json
├── .prettierrc
├── .gitignore
├── LICENSE
├── README.md
└── PLAN.md
```

### 2.3 Layered Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    MCP Protocol Layer                    │
│            (Tools, Resources, Prompts, Transport)        │
├─────────────────────────────────────────────────────────┤
│                     Tools Layer                          │
│  research_topic │ evaluate_position │ get_passage │ ...  │
├─────────────────────────────────────────────────────────┤
│                    Services Layer                         │
│  topic-lookup │ position-evaluator │ passage-service │...│
├──────────────────────────┬──────────────────────────────┤
│     Adapters Layer       │       Data Layer              │
│  HelloAO Bible API       │  Nave's (bundled JSON)        │
│  HelloAO Commentary API  │  Torrey's (bundled JSON)      │
│  API.Bible (optional)    │  Strong's (bundled JSON)      │
│                          │  TSK Cross-Refs (bundled JSON) │
├──────────────────────────┴──────────────────────────────┤
│                    Utilities Layer                        │
│         cache │ reference-parser │ formatting             │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Data Sources

### 3.1 Bible Text — HelloAO API (Primary)

- **URL**: `https://bible.helloao.org/api/`
- **Auth**: None required
- **Rate limits**: None
- **License**: MIT
- **Coverage**: 1,000+ translations including all major English versions
- **Endpoints**:
  - `GET /api/available_translations.json` — list translations
  - `GET /api/{translation}/books.json` — list books
  - `GET /api/{translation}/{book}/{chapter}.json` — chapter text

**Public domain translations available without restriction:**
KJV, ASV, WEB, YLT, BBE, DRB, and others.

**Copyrighted translations** (available via API but subject to publisher terms):
ESV, NIV, NASB, NKJV, NLT, CSB, etc. — The server will fetch whatever the API provides
but should document licensing constraints in source metadata.

### 3.2 Commentaries — HelloAO API

Six public domain commentaries available as JSON:

| Commentary | API ID | Theological Leaning | Era |
|---|---|---|---|
| Matthew Henry's Complete Commentary | `matthew-henry` | Broadly Reformed, pastoral | 1706 |
| John Gill's Exposition | `john-gill` | Reformed Baptist / Calvinist | 1746–63 |
| Jamieson, Fausset & Brown | `jamieson-fausset-brown` | Broadly Evangelical | 1871 |
| Adam Clarke's Commentary | `adam-clarke` | Wesleyan / Arminian | 1810–26 |
| Keil & Delitzsch (OT) | `keil-delitzsch` | Conservative Lutheran, academic | 1857–78 |
| Tyndale Open Study Notes | `tyndale` | Modern Evangelical | Contemporary |

### 3.3 Topical Indices — Bundled Local Data

**Nave's Topical Bible** (Orville J. Nave, public domain)
- ~4,200 top-level topics, 20,000+ subtopics, 100,000+ scripture references
- Source: MetaV database (theonize/KJV-bible-database-with-metadata-MetaV-)
- Pre-processed into JSON at build time

**Torrey's New Topical Textbook** (R.A. Torrey, public domain)
- 628 entries, 20,000+ scripture references
- Source: MetaV database
- Pre-processed into JSON at build time

### 3.4 Strong's Concordance — Bundled Local Data

- Source: openscriptures/strongs (public domain)
- 8,674 Hebrew entries + 5,624 Greek entries
- Fields: number, original word, transliteration, pronunciation, definition
- Loaded in-memory at startup (~2 MB)

### 3.5 Cross-References (TSK) — Bundled Local Data

- Source: scrollmapper/bible_databases or OpenBible.info
- ~340,000 cross-reference pairs
- Schema: from_reference → to_reference with optional vote count
- Pre-processed into JSON, indexed by source verse

---

## 4. MCP Tools

### 4.1 `research_topic`

**Purpose**: Primary topical research tool. Given a topic, finds relevant scripture
passages, commentary, and topical index entries.

```typescript
inputSchema: {
  topic: z.string().describe("The topic to research (e.g., 'forgiveness', 'election', 'baptism')"),
  // Source preferences
  translations: z.array(z.string()).optional()
    .describe("Bible translations to use (e.g., ['KJV', 'ESV']). Defaults to ['KJV']"),
  commentaries: z.array(z.string()).optional()
    .describe("Commentaries to include (e.g., ['matthew-henry', 'john-gill']). Defaults to all available"),
  exclude_commentaries: z.array(z.string()).optional()
    .describe("Commentaries to exclude"),
  topical_indices: z.array(z.string()).optional()
    .describe("Topical indices to search (['naves', 'torreys']). Defaults to both"),
  // Context control
  context_verses: z.number().optional()
    .describe("Number of verses of context to include before/after each citation. Default: 2"),
  // Scope control
  testament: z.enum(["old", "new", "both"]).optional()
    .describe("Limit search to Old Testament, New Testament, or both. Default: both"),
  max_passages: z.number().optional()
    .describe("Maximum number of scripture passages to return. Default: 20"),
}
```

**Response structure**:
1. Topic summary from topical indices (Nave's and/or Torrey's entries)
2. Key scripture passages with surrounding context, in requested translation(s)
3. Commentary excerpts on the most relevant passages
4. Cross-references linking related passages
5. Source attribution for every item

### 4.2 `evaluate_position`

**Purpose**: Evaluate whether scripture supports a specific doctrinal or theological
position. Designed for users who want to test a claim against the biblical text.

```typescript
inputSchema: {
  position: z.string()
    .describe("The doctrinal position to evaluate (e.g., 'Baptism is only for believers who have professed faith')"),
  // Source preferences (same as research_topic)
  translations: z.array(z.string()).optional(),
  commentaries: z.array(z.string()).optional(),
  exclude_commentaries: z.array(z.string()).optional(),
  topical_indices: z.array(z.string()).optional(),
  context_verses: z.number().optional(),
}
```

**Response structure**:
1. **Key scriptures** — Passages most commonly cited in relation to this position,
   each with surrounding context in the requested translation(s)
2. **Supporting evidence** — Scriptures and commentary excerpts that support the position,
   with source attribution
3. **Challenging evidence** — Scriptures and commentary excerpts that challenge or
   complicate the position, with source attribution
4. **Interpretive divergences** — Where the selected commentaries disagree on the
   meaning of key passages, presented side-by-side
5. **Contextual analysis** — Notes on whether commonly cited verses are being used
   consistent with their literary/historical context (based on commentary)
6. **Source consensus** — A structured summary:
   - How many of the selected commentaries support the position
   - How many challenge it
   - How many are silent or ambiguous on it
   - Key scripture passages where the position finds its strongest and weakest support

**Design note**: The tool does NOT render a verdict. It structures the evidence so the
LLM (and ultimately the user) can see the weight of the evidence from the sources they
chose. If a user selects only Reformed commentaries, the consensus will reflect that
perspective — and the tool will note which traditions are represented in the active sources.

### 4.3 `get_passage`

**Purpose**: Retrieve scripture text with configurable context window.

```typescript
inputSchema: {
  reference: z.string()
    .describe("Bible reference (e.g., 'John 3:16', 'Romans 8:28-30', 'Genesis 1')"),
  translations: z.array(z.string()).optional()
    .describe("Translations to return. Default: ['KJV']"),
  context_verses: z.number().optional()
    .describe("Verses of context before and after. Default: 0"),
  include_cross_references: z.boolean().optional()
    .describe("Include TSK cross-references. Default: false"),
}
```

### 4.4 `get_commentary`

**Purpose**: Retrieve commentary on a specific passage from selected commentaries.

```typescript
inputSchema: {
  reference: z.string()
    .describe("Bible reference to get commentary on"),
  commentaries: z.array(z.string()).optional()
    .describe("Commentaries to include. Default: all available"),
  exclude_commentaries: z.array(z.string()).optional(),
}
```

**Response**: Commentary excerpts from each selected source, each tagged with the
commentary name and its theological tradition.

### 4.5 `get_cross_references`

**Purpose**: Find passages related to a given reference via TSK cross-references.

```typescript
inputSchema: {
  reference: z.string()
    .describe("Bible reference to find cross-references for"),
  translations: z.array(z.string()).optional()
    .describe("Translations for the cross-referenced verse text. Default: ['KJV']"),
  max_results: z.number().optional()
    .describe("Maximum cross-references to return. Default: 10"),
}
```

### 4.6 `search_scripture`

**Purpose**: Keyword search across scripture text.

```typescript
inputSchema: {
  query: z.string()
    .describe("Search query (keywords or phrase)"),
  translation: z.string().optional()
    .describe("Translation to search in. Default: 'KJV'"),
  testament: z.enum(["old", "new", "both"]).optional(),
  book: z.string().optional()
    .describe("Limit search to a specific book (e.g., 'Romans')"),
  max_results: z.number().optional()
    .describe("Maximum results. Default: 20"),
  context_verses: z.number().optional()
    .describe("Verses of context around each match. Default: 1"),
}
```

**Implementation note**: For keyword search, the tool will use the HelloAO API's chapter
data and perform client-side text matching. If this proves too slow, a future enhancement
could index a local SQLite database for full-text search.

### 4.7 `get_word_study`

**Purpose**: Look up original Hebrew/Greek words via Strong's Concordance.

```typescript
inputSchema: {
  strong_number: z.string().optional()
    .describe("Strong's number (e.g., 'H1234' or 'G26')"),
  english_word: z.string().optional()
    .describe("English word to find in Strong's (e.g., 'love', 'faith')"),
  include_verses: z.boolean().optional()
    .describe("Include sample verses using this word. Default: true"),
  translation: z.string().optional()
    .describe("Translation for sample verses. Default: 'KJV'"),
}
```

---

## 5. MCP Resources

### 5.1 `sources://translations`

Lists all available Bible translations with metadata:
- Translation code (e.g., `KJV`, `ESV`)
- Full name
- License status (public domain vs. copyrighted)
- Language
- Year

### 5.2 `sources://commentaries`

Lists all available commentaries with metadata:
- API ID
- Full name
- Author
- Era/date
- Theological tradition tags (see Section 7)
- Brief description of perspective

### 5.3 `sources://topical-indices`

Lists available topical indices:
- Name, entry count, description

### 5.4 `sources://traditions`

Documents the theological tradition tags used throughout the system and what they mean,
so users can make informed decisions about source selection.

---

## 6. MCP Prompts

### 6.1 `topical-study`

A guided prompt template for conducting a thorough topical study:

```
Given the topic "{topic}", please:
1. Use research_topic to find all relevant scripture and commentary
2. Identify the major themes and sub-topics
3. Note any passages where commentators disagree
4. Summarize what the biblical text teaches on this topic
5. Cite every scripture reference with its context
```

### 6.2 `position-evaluation`

A guided prompt template for evaluating a doctrinal position:

```
Evaluate the following position: "{position}"

1. Use evaluate_position to gather evidence for and against
2. Present the strongest scriptural support for this position
3. Present the strongest scriptural challenges to this position
4. Note where commentators from different traditions diverge
5. Assess whether key proof-texts are used in their proper context
6. Summarize the consensus among the selected sources
```

---

## 7. Accommodating Doctrinal Differences

This is the most critical design consideration. Users of this tool will come from diverse
theological traditions with different presuppositions, hermeneutical methods, and doctrinal
commitments. The system must serve all of them fairly.

### 7.1 Theological Tradition Taxonomy

Each commentary and reference source is tagged with one or more tradition labels.
These are **descriptive, not evaluative** — they help users understand the perspective
of a source, not rank it.

```json
{
  "traditions": {
    "reformed": {
      "label": "Reformed / Calvinist",
      "description": "Emphasizes God's sovereignty in salvation, unconditional election, particular redemption. Rooted in the theology of John Calvin and the Reformed confessions.",
      "sources": ["john-gill"]
    },
    "arminian": {
      "label": "Arminian / Wesleyan",
      "description": "Emphasizes human free will in responding to God's grace, conditional election, universal atonement. Rooted in the theology of Jacobus Arminius and John Wesley.",
      "sources": ["adam-clarke"]
    },
    "broadly-evangelical": {
      "label": "Broadly Evangelical",
      "description": "Protestant, orthodox, without strong alignment to one soteriological system. Emphasizes the authority of scripture and the centrality of the gospel.",
      "sources": ["matthew-henry", "jamieson-fausset-brown", "tyndale"]
    },
    "conservative-lutheran": {
      "label": "Conservative Lutheran",
      "description": "Academic, confessional Lutheran perspective. Strong emphasis on grammatical-historical exegesis of the Old Testament.",
      "sources": ["keil-delitzsch"]
    }
  }
}
```

### 7.2 How Source Selection Affects Results

The plan is **not** to build a system that claims objectivity. Instead, the system is
transparent about how source selection shapes the results:

- If a user includes only `john-gill`, the commentary perspective will be consistently
  Reformed. The system will note: *"Active commentaries represent the Reformed tradition.
  Consider including sources from other traditions for a broader perspective."*

- If a user includes all commentaries, the system will present where they agree and
  where they diverge, attributing each position to its source and tradition.

- The `evaluate_position` tool explicitly tracks how many selected sources support vs.
  challenge a position, making the link between source selection and outcome transparent.

### 7.3 Areas of Known Interpretive Divergence

The source metadata should include a curated (and extensible) list of topics where
significant doctrinal disagreement exists among Christian traditions. When these topics
come up, the tool proactively notes the divergence:

- **Soteriology**: Election, predestination, perseverance of the saints, extent of
  atonement, free will vs. divine sovereignty
- **Ecclesiology**: Church governance (episcopal, presbyterian, congregational), role of
  ordained ministry, church membership
- **Sacraments/Ordinances**: Baptism (mode, subjects), Lord's Supper (real presence,
  memorial, spiritual presence)
- **Eschatology**: Millennium (pre-, a-, post-), rapture timing, interpretation of
  Revelation
- **Pneumatology**: Continuation vs. cessation of spiritual gifts, baptism of the
  Holy Spirit
- **Gender and Ministry**: Complementarian vs. egalitarian views on church leadership
- **Law and Gospel**: Role of the Mosaic law in the Christian life, Sabbath observance
- **Israel and the Church**: Covenant theology vs. dispensationalism, replacement
  theology vs. dual covenant

### 7.4 Preventing Proof-Texting

The most common misuse of biblical reference tools is proof-texting — citing a verse
stripped of its context to support a predetermined conclusion. The system combats this
structurally:

1. **Mandatory context window**: Every scripture citation includes surrounding verses
   (default: 2 before, 2 after). Users can increase this but cannot set it to 0 in
   the `evaluate_position` tool.

2. **Literary context notes**: When a passage is from a specific genre (poetry, prophecy,
   parable, epistle, narrative, apocalyptic), the response notes this so the reader
   understands the interpretive framework.

3. **Commentary as interpretive check**: By including commentary alongside raw text,
   users see how trained exegetes have understood the passage, which provides a check
   against novel or isolated readings.

4. **Cross-references as breadth check**: TSK cross-references show how a passage
   connects to the broader biblical witness, discouraging reading it in isolation.

### 7.5 Catholic, Orthodox, and Jewish Considerations

The initial release focuses on Protestant reference materials (the available public
domain commentaries are all Protestant). This is a limitation to acknowledge:

- **Catholic users**: May want deuterocanonical books (Sirach, Wisdom, Maccabees, etc.).
  The DRB (Douay-Rheims Bible) is available and includes these. Future work could add
  Catholic commentary sources.
- **Orthodox users**: Similarly need deuterocanonical and additional books. Translation
  support varies.
- **Jewish users**: The Hebrew Bible / Tanakh is covered by the OT in available
  translations, but Jewish commentary traditions (Rashi, Maimonides, Talmud) are not
  included. This could be a future expansion.

The system should clearly document its source coverage so users understand what
perspectives are and are not represented.

---

## 8. User Preference System

### 8.1 Per-Call Preferences

Every tool accepts optional preference parameters so the LLM client can pass user
preferences on each call. This keeps the server stateless:

```typescript
// Common preference parameters shared across tools
const preferenceSchema = {
  translations: z.array(z.string()).optional(),
  commentaries: z.array(z.string()).optional(),
  exclude_commentaries: z.array(z.string()).optional(),
  topical_indices: z.array(z.string()).optional(),
  context_verses: z.number().optional(),
};
```

### 8.2 Default Preferences

When no preferences are specified:
- **Translation**: KJV (public domain, universally recognized)
- **Commentaries**: All six available
- **Topical indices**: Both Nave's and Torrey's
- **Context window**: 2 verses before and after
- **Testament**: Both

### 8.3 Preference Guidance via Resources

The MCP resources (`sources://translations`, `sources://commentaries`, etc.) provide
the information users need to make informed preference choices. The LLM client can
query these resources to help users configure their preferences.

---

## 9. Implementation Phases

### Phase 1: Foundation (MVP)

**Goal**: Working MCP server with core lookup capabilities.

1. **Project scaffolding**
   - Initialize package.json, tsconfig.json, .gitignore, ESLint, Prettier
   - Install dependencies: `@modelcontextprotocol/sdk`, `zod`,
     `bible-passage-reference-parser`, `vitest`

2. **Data preparation scripts**
   - Write scripts to download and transform Nave's, Torrey's, Strong's, and TSK
     cross-references into bundled JSON files
   - Source from MetaV database, openscriptures/strongs, scrollmapper/bible_databases

3. **Adapters**
   - HelloAO Bible text adapter (fetch translation list, books, chapter text)
   - HelloAO Commentary adapter (fetch commentary by book/chapter)
   - In-memory cache with 1-hour TTL

4. **Core tools**
   - `get_passage` — scripture lookup with context window
   - `get_commentary` — commentary lookup with source filtering
   - `get_cross_references` — TSK cross-reference lookup
   - `get_word_study` — Strong's concordance lookup

5. **Resources**
   - `sources://translations`
   - `sources://commentaries`

6. **Testing**
   - Unit tests for adapters (with mocked HTTP)
   - Unit tests for data loaders
   - Integration tests for each tool using MCP Inspector

### Phase 2: Topical Research

**Goal**: Full topical research capability.

1. **Data loaders**
   - Nave's Topical Bible loader with topic search (exact + fuzzy matching)
   - Torrey's New Topical Textbook loader with topic search

2. **Topic lookup service**
   - Search across both indices
   - Resolve verse references to full text via passage service
   - Aggregate commentary on key passages

3. **Tools**
   - `research_topic` — full topical research orchestration
   - `search_scripture` — keyword search across scripture text

4. **Resources**
   - `sources://topical-indices`
   - `sources://traditions`

5. **Prompts**
   - `topical-study` template

### Phase 3: Position Evaluation & Doctrinal Accommodation

**Goal**: The `evaluate_position` tool with consensus analysis and doctrinal fairness.

1. **Position evaluator service**
   - Parse position statement into searchable topics/keywords
   - Gather evidence from topical indices, scripture search, and cross-references
   - Classify evidence as supporting, challenging, or ambiguous
   - Aggregate commentary positions per source
   - Generate consensus summary with tradition awareness

2. **Doctrinal metadata**
   - Source tradition tags
   - Known-divergence topic list
   - Automated warnings when results are skewed by source selection

3. **Tools**
   - `evaluate_position` — full position evaluation

4. **Prompts**
   - `position-evaluation` template

5. **Testing**
   - Test with known doctrinal debates (e.g., baptism, election) to verify
     balanced presentation across source selections

### Phase 4: Polish & Distribution

**Goal**: Production-ready, documented, and easy to install.

1. **Performance**
   - Optimize data loading (lazy load large datasets)
   - Tune cache sizes and TTLs
   - Profile and optimize hot paths

2. **Documentation**
   - Comprehensive README with installation, configuration, and usage
   - Source coverage documentation
   - Doctrinal fairness documentation

3. **Distribution**
   - Publish to npm
   - Claude Desktop configuration example
   - MCP Inspector demo

4. **Future work backlog**
   - API.Bible integration for additional copyrighted translations
   - Local SQLite mode for fully offline operation
   - Catholic/Orthodox commentary sources
   - Full-text search indexing
   - User preference persistence (config file)
   - Additional topical indices (Thompson Chain Reference)
   - Parallel passage comparison tool

---

## 10. Key Design Decisions & Rationale

### 10.1 Why HelloAO over other APIs?

- No API key required → simpler setup, no secrets management
- No rate limits → reliable for batch operations in research tools
- MIT licensed → permissive redistribution
- Covers both Bible text and commentaries in one API
- JSON responses → easy to parse in TypeScript

### 10.2 Why bundled local data for topical indices and Strong's?

- These datasets are static and relatively small (a few MB each)
- Local data means instant lookups with no network latency
- No dependency on external APIs for core functionality
- Topical search requires fuzzy matching best done locally

### 10.3 Why per-call preferences instead of persistent config?

- MCP servers are stateless by design
- The LLM client (Claude) maintains conversation state and can pass preferences
  consistently without the server needing to store them
- Avoids filesystem side effects and permission issues
- Users can change preferences mid-conversation

### 10.4 Why not render doctrinal verdicts?

- The tool's value is in structuring evidence, not in theological authority
- Different users come with different presuppositions that affect interpretation
- A tool that claims to settle doctrinal disputes will be distrusted by everyone
- By showing sources, context, and consensus transparently, the tool empowers
  users to reason about the evidence themselves

### 10.5 Why mandate context around citations?

- Proof-texting is the single most common misuse of Bible reference tools
- Surrounding context is often the most effective corrective
- Users doing honest research benefit from context; users proof-texting are
  gently steered toward more careful reading
- The context window is configurable (can be increased) but defaults to a
  meaningful minimum

---

## 11. Risk Considerations

| Risk | Mitigation |
|---|---|
| HelloAO API goes down or changes | Cache aggressively; consider local SQLite fallback in Phase 4 |
| Topical index data has errors or gaps | Use two indices (Nave's + Torrey's) for redundancy; allow user bug reports |
| Commentary data doesn't cover a passage | Gracefully indicate "no commentary available" rather than failing |
| User selects no sources | Validate inputs; return helpful error explaining what sources are needed |
| Copyright concerns with non-PD translations | Document clearly which translations are public domain; let API handle access |
| Tool misused to generate deceptive theological arguments | Context windows, multi-source comparison, and transparency measures all work against this; but ultimately the tool provides evidence, not conclusions |
| Performance with large result sets | Pagination via max_results/max_passages; lazy loading of commentary |

---

## 12. Success Criteria

The MCP server is successful when:

1. A user can ask "What does the Bible teach about X?" and receive a well-sourced,
   multi-commentary, context-rich answer with cited scripture.
2. A user can ask "Does the Bible support Y?" and receive a structured,
   balanced analysis showing both supporting and challenging evidence.
3. A Calvinist user and an Arminian user, each selecting their preferred sources,
   both find the tool useful and fair.
4. No scripture citation is presented without surrounding context.
5. Every claim in a response is traceable to a specific source.
6. The tool works offline for all locally-bundled data (topical indices, Strong's,
   cross-references) and degrades gracefully when the API is unavailable.
