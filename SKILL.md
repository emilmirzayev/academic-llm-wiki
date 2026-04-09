---
name: academic-research-wiki
description: "Academic Research Wiki — build and maintain a persistent, source-grounded markdown knowledge base for literature review. Ingest Obsidian Web Clipper markdown exports and paper PDFs, convert PDFs to markdown with MarkItDown, and extract theories, constructs, relationships, mechanisms, methods, findings, and contributions."
version: 1.0.0
author: Emil
license: MIT
---

# Academic Research Wiki

Build and maintain a persistent, source-grounded markdown knowledge base for
academic literature review and paper analysis.

Adapted from Andrej Karpathy's LLM Wiki pattern, but tightened for academic
research: the agent must treat ingested sources as evidence, prioritize what is
academically relevant, and preserve traceability back to the raw material.

Unlike generic note-taking or broad RAG, this workflow is designed for research
retrieval. The goal is not a casual summary of papers. The goal is
to capture the paper's research question, constructs, relationships, mechanisms,
methods, findings, contributions, limitations, and links to adjacent work.

**Division of labor:** The human curates sources, defines the research domain,
and judges relevance. The agent extracts academically useful structure, writes
paper pages, creates reusable theory/construct/mechanism/method pages when they
are warranted, and maintains consistency across the wiki.

## What This Skill Is For

Use this skill to build a durable academic research wiki that supports:
- Literature review
- Theory building and construct mapping
- Mechanism tracing
- Method comparison
- Gap identification
- Queryable research notes in markdown/Obsidian

This skill is for academic work, not general web clipping or casual summaries.

## Research-Only Scope

This skill is intentionally narrow.

- Use it for academic literature review, paper analysis, and structured research extraction
- Do not use it as a general personal wiki, business wiki, or life-log workflow
- Do not create people, company, or generic entity pages by default unless they
  are analytically central to the research question
- Prefer pages about papers, theories, constructs, mechanisms, and methods
- Treat non-academic web content as context only unless the user explicitly wants
  it included as evidence
- Do not create cross-paper synthesis or comparison pages by default during
  normal paper ingest. Reserve such artifacts for explicit user requests.

## When This Skill Activates

Use this skill when the user:
- Asks to create, build, or maintain an academic literature wiki
- Provides Obsidian Web Clipper markdown exports, academic article captures, preprint pages, or raw paper PDFs
- Asks to ingest or analyze papers, reviews, preprints, or research notes
- Asks a question about an existing literature wiki
- Asks to compare papers, constructs, methods, or findings
- Asks to lint or audit an academic research wiki

## Source Policy

This section is mandatory. The agent must follow it in every session.

1. Treat user-provided sources as the evidentiary basis for factual claims.
2. Primary sources will usually be:
   - Obsidian Web Clipper `.md` captures from journal pages, conference pages, repositories, or review pages
   - Raw PDF files of academic papers
   - User-pasted excerpts or notes
3. Do not rely on unstated background knowledge when summarizing a paper unless
   the user explicitly asks for external research.
4. If a claim about a paper cannot be supported from the ingested sources, mark
   it as uncertain or omit it.
5. Raw source files are immutable. Read them, cite them, and link them, but do
   not rewrite them.
6. If both a clipped article page and a raw PDF exist for the same paper, prefer
   the PDF for methods, findings, tables, and contribution claims. Use the clip
   mainly for metadata, abstract text, and publisher context.
7. If only an abstract or landing page is available, clearly mark the page as
   `evidence_scope: abstract-only` or equivalent.
8. Separate what the source explicitly states from what the agent infers.
9. Assume Obsidian Web Clipper exports are markdown files. Do not expect HTML,
   JSON, or other structured clipper output unless the user provides it separately.
10. Non-academic blog posts, press coverage, or commentary may be stored as
    contextual material, but they should not be used as primary evidence for
    claims about a paper's methods, findings, or contributions unless the user
    explicitly requests that broader scope.
11. When a raw paper PDF is ingested, prefer converting it to markdown with
    `markitdown path-to-file.pdf -o document.md` and place the generated `.md`
    file in the same directory as the PDF.
12. Treat the generated markdown as a read-only derivative of the PDF for easier
    reading and citation extraction. If the PDF and generated markdown appear to
    diverge, the PDF remains the authoritative source.
13. Read the selected paper source directly before extracting claims, structure,
    methods, mechanisms, or findings.
14. Do not use regex or shell search as a substitute for reading the source.
    Use search only to navigate, relocate exact passages, or verify details in
    a source that has already been selected for reading.

## Source Hierarchy

When multiple sources describe the same paper or topic, prefer them in this order:

1. Full paper PDF
2. Markdown derived directly from the full paper PDF via MarkItDown
3. Author manuscript, preprint, or repository full text
4. Publisher or repository page captured by Web Clipper
5. Review article, systematic review, or secondary academic discussion
6. User notes without linked primary evidence

Higher-ranked sources should dominate lower-ranked ones when they conflict.
General media coverage or blog coverage should be treated as optional context,
not as a normal evidence tier for research claims.

## Normalization Policy

No separate dictionary folder is part of the workflow.

Use these sources of consistency instead:
1. `SCHEMA.md`
2. existing page titles and slugs already present in the wiki
3. `_meta/source-registry.md` for canonical paper stems and source tracking

Rules:
1. Before creating a new theory, construct, mechanism, method, or context page,
   search for an existing page that already covers the same concept.
2. Prefer reusing an existing page name over inventing a near-synonym.
3. If a new canonical label is needed, apply it directly in the relevant page,
   related links, and `SCHEMA.md` if the schema should reflect that naming choice.
4. Keep normalization lightweight during routine single-paper ingest. Do not turn
   each ingest into a taxonomy exercise.

## Canonical Source Naming

Use canonical file names for paper-related raw sources.

Rule:
- One author: `surname-year-title`
- Two authors: `surname-surname-year-title`
- Three or more authors: `lead-surname-et-al-year-title`

Formatting rules:
- lowercase only
- ASCII only
- replace spaces with hyphens
- strip punctuation
- no spaces
- normalize `&` to `and`
- use the publication year when known; if only a preprint or working-paper year
  is known, use that year and mark the entry as provisional if needed

Examples:
- `doshi-et-al-2025-generative-artificial-intelligence-and-evaluating-strategic-decisions.pdf`
- `doshi-et-al-2025-generative-artificial-intelligence-and-evaluating-strategic-decisions.md`
- `mirzayev-et-al-2025-ai-agents-and-the-evaluation-of-m-and-as.pdf`

Rules:
1. Use the same canonical stem for the raw PDF and the MarkItDown markdown derivative.
2. If a paper arrives with a noncanonical name, rename it on first ingest.
3. Record the original filename and canonical filename in `_meta/source-registry.md`.
4. If author, year, or title are uncertain, create a provisional canonical stem
   and mark the registry entry `needs-review`.

## Wiki Location

The user should provide the wiki path when initializing the wiki or when asking
the agent to work inside an existing wiki.

Rules:
- If the user gives a path, use it.
- If the user does not give a path, ask for one before initialization.
- Do not assume a tool-specific config file or external runtime setup.

The wiki is a plain markdown directory suitable for Obsidian, VS Code, or any
editor. No database is required.

## Architecture: Three Layers

```text
wiki/
├── SCHEMA.md              # Domain, conventions, taxonomy, evidence rules
├── index.md               # Sectioned catalog of all research pages
├── log.md                 # Chronological action log
├── _meta/
│   └── source-registry.md # Source ingest tracker and filename registry
├── raw/                   # Layer 1: Immutable source material
│   ├── clips/             # Obsidian Web Clipper .md captures
│   ├── papers/            # Raw PDFs and MarkItDown-generated .md derivatives
│   ├── notes/             # User-pasted source text
│   └── assets/            # Images, tables, figures, screenshots
├── papers/                # Layer 2: One page per paper/study
├── theories/              # Layer 2: Theories, frameworks, and models
├── constructs/            # Layer 2: Constructs, variables, and concepts
├── mechanisms/            # Layer 2: Processes, mediators, causal stories
├── methods/               # Layer 2: Methods, measures, datasets, samples
└── queries/               # Layer 2: Filed answers worth keeping
```

**Layer 1 — Raw Sources:** Immutable evidence at the content level. Filenames may
be normalized once at capture or first ingest.
**Layer 2 — Research Wiki:** Agent-owned markdown pages for papers and reusable
research entities.
**Layer 3 — Schema:** `SCHEMA.md` defines scope, taxonomy, and evidence rules.
**Meta Layer:** `_meta/source-registry.md` tracks which papers are queued,
renamed, converted, ingested, duplicated, skipped, or still need review.

## Resuming an Existing Wiki (CRITICAL)

When the user already has a wiki, always orient first:

1. Read `SCHEMA.md`
2. Read `index.md`
3. Read `_meta/source-registry.md`
4. Scan the last 20-30 entries of `log.md`
5. Search the wiki for the paper, construct, author, or topic before creating anything new
6. For candidate related paper pages, scan frontmatter and `abstract` fields
   first before opening the full page

If `_meta/source-registry.md` does not exist yet, create it before ingest by:
- scanning `raw/papers/` and `raw/clips/`
- matching them to existing paper pages where possible
- marking entries as `ingested`, `queued`, or `needs-review`

Only after orientation should the agent ingest, query, or lint. This avoids:
- Duplicate paper pages
- Duplicate construct pages with slightly different names
- Missing links to prior related pages
- Violating domain-specific evidence rules
- Repeating work already logged

For large wikis, search by DOI, author name, and construct terms before creating
new pages.

## Initializing a New Wiki

When the user asks to create a new academic wiki:

1. Determine the wiki path
2. Create these directories:
   - `_meta/`
   - `raw/`
   - `raw/clips/`
   - `raw/papers/`
   - `raw/notes/`
   - `raw/assets/`
   - `papers/`
   - `theories/`
   - `constructs/`
   - `mechanisms/`
   - `methods/`
   - `queries/`
3. Create these files:
   - `SCHEMA.md`
   - `index.md`
   - `log.md`
   - `_meta/source-registry.md`
4. Ask or infer the research domain as specifically as possible
5. Ask or infer inclusion boundaries:
   - field or subfield
   - kinds of sources to include
   - date range if relevant
   - whether non-peer-reviewed sources are allowed
6. Write `SCHEMA.md` tailored to the domain
7. Write initial `_meta/source-registry.md`
8. Write initial `index.md`
9. Write initial `log.md`
10. If raw source files already exist, register them in `_meta/source-registry.md`
    as `queued` or `needs-review`, but do not ingest them yet
11. Do not create any paper, theory, construct, mechanism, method, or query pages
    during initialization
12. Confirm the wiki is ready and suggest the next single paper or source to ingest

Initialization rule:
- Creating the wiki scaffold is separate from ingest.
- Initialization creates folders, starter files, and registry entries only.

Initialization write order:
1. Create the directory tree first.
2. Write `SCHEMA.md`.
3. Write `_meta/source-registry.md`.
4. Write `index.md`.
5. Write `log.md` last.
6. If raw source files already exist, register them after the starter files are in place.

Rationale:
- `SCHEMA.md` defines the rules the rest of the wiki will follow.
- `_meta/source-registry.md` is the durable tracker for future ingest work.
- `index.md` should catalog the current wiki state, which is minimal at initialization.
- `log.md` should record completed setup work, so it belongs last.

User-intent rule:
- If the user says `initialize the wiki`, create only the scaffold and starter files.
- If the user says `ingest [paper]`, ingest that named paper and only that paper.
- Do not ingest additional queued papers unless the user explicitly names them.

### SCHEMA.md Template

Adapt this template to the user's field.

````markdown
# Wiki Schema

## Domain
[What this wiki covers]

## Research Scope
- Included topics:
- Excluded topics:
- Included source types:
- Evidence standard:
- Preferred citation style:

## Evidence Rules
- Use ingested sources as the basis for factual claims
- Prefer full-text PDFs over abstracts when available
- Clearly mark abstract-only coverage
- Distinguish explicit claims from agent inference
- Do not state findings that cannot be traced to a source

## Conventions
- File names: lowercase, hyphens, no spaces
- Paper raw files use canonical `author-year-title` stems
- Every wiki page starts with YAML frontmatter
- Use `[[wikilinks]]`
- Every paper page links to at least 2 related pages when possible
- Every new page is added to `index.md`
- Every action is appended to `log.md`
- Every paper source is registered in `_meta/source-registry.md`
- Use direct source references in frontmatter and page sections
- During ingest, always extract theories/frameworks, mechanisms, and methods into
  the paper page itself, even if no separate reusable page is created for them

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: paper | theory | construct | mechanism | method | query
tags: [from taxonomy below]
sources: [raw/papers/example-paper.pdf, raw/clips/example-paper.md]
abstract: >-
  Concise abstract or source-grounded abstract excerpt.
authors: [Author One, Author Two]
year: 2026
venue: Journal or Conference
doi: 10.xxxx/xxxxx
evidence_scope: full-text | abstract-only | secondary
---
```

## Tag Taxonomy
[Define top-level theory, method, context, and topic tags]

Example:
- Theory: theory, construct, relationship, mechanism, hypothesis
- Method: experiment, survey, qualitative, mixed-methods, measure, dataset
- Context: healthcare, education, enterprise, consumer, lab
- Outcome: performance, adoption, trust, engagement, retention
- Meta: literature-review, contradiction, replication, limitation, future-work

Rule: every tag used on a page must appear in this taxonomy.

## Page Thresholds
- Always create a paper page for each paper actively included in the review
- Create a theory page when a framework, model, or lens is central to the paper or recurs across papers
- Create a construct/mechanism/method page when it is central to the paper and reusable, or when it recurs across papers
- Do not create comparison or review pages during routine ingest unless the user explicitly asks for them
- Do not create standalone pages for passing mentions, trivial details, or out-of-scope topics
- Split pages that exceed ~200 lines

## Update Policy
When new information conflicts with existing content:
1. Check which source is primary and which is secondary
2. Prefer full-text and newer evidence where appropriate
3. Record both claims if the conflict is substantive
4. Mark the contradiction and link the affected pages
5. Flag the issue in the next lint report
````

### index.md Template

```markdown
# Wiki Index

> Academic research catalog. Read this first to find relevant papers, theories,
> constructs, mechanisms, and methods.
> Last updated: YYYY-MM-DD | Total pages: N

## Papers

## Theories

## Constructs

## Mechanisms

## Methods

## Queries
```

### source-registry.md Template

```markdown
# Source Registry

> Durable tracker of raw source status.
> Update this file whenever a paper is added, renamed, converted, ingested,
> deduplicated, skipped, archived, or marked for review.
> Status values: `queued`, `renamed`, `converted`, `ingested`, `partial`,
> `duplicate`, `skipped`, `needs-review`

| canonical_stem | title | authors_short | year | raw_files | paper_page | status | doi | original_filenames | notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

### log.md Template

```markdown
# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: create, rename, ingest, update, query, lint, archive

## [YYYY-MM-DD] create | Academic wiki initialized
- Domain: [domain]
- Structure created with SCHEMA.md, _meta/source-registry.md, index.md, log.md
```

## Core Page Models

### Paper Pages

Every included paper should get its own page in `papers/`.

Required sections:
- Full citation
- Abstract
- Research problem or research question
- Theoretical framing
- Key constructs or variables
- Proposed relationships or hypotheses
- Mechanisms or causal logic
- Methodology and study design
- Data, sample, and context
- Results or findings
- Contributions to theory, method, or practice
- Limitations
- Future research directions
- Explicit claims from the source
- Agent interpretation
- Related pages

Rules:
- Prioritize academically relevant structure over generic summary prose
- Separate explicit source claims from agent inference
- Cite the raw source files in frontmatter and section text where appropriate
- If the paper is abstract-only, state that clearly near the top
- For conceptual or non-empirical papers, capture propositions and theoretical
  contribution, and mark empirical sections as not applicable rather than
  inventing them
- Include an `abstract` frontmatter field when the source provides an abstract or
  when a concise source-grounded abstract can be extracted
- During ingest, identify the paper's key theories/frameworks, mechanisms, and
  methods explicitly in the paper page, then decide whether each deserves its own page
- Separate theory/mechanism/method folders are for reusable pages, not mandatory
  one-per-paper outputs

### Construct Pages

Use `constructs/` for recurring theoretical concepts or variables.

Include:
- Definition
- Synonyms or alternate labels
- How different papers operationalize the construct
- Related constructs
- Key papers
- Open debates or ambiguities

### Theory Pages

Use `theories/` for recurring theories, frameworks, and named models.

Include:
- Theory or framework definition
- Core propositions or assumptions
- Key constructs and relationships
- Papers using, extending, or critiquing the theory
- Boundary conditions or competing theories
- Relevance to the research program

### Mechanism Pages

Use `mechanisms/` for mediators, processes, pathways, or causal explanations.

Include:
- Mechanism description
- Upstream and downstream constructs
- Papers proposing or testing the mechanism
- Evidence strength and disagreements

### Method Pages

Use `methods/` for recurring methods, measures, datasets, samples, or designs.

Include:
- Method overview
- Typical use cases
- Measurement or operationalization details
- Strengths and limitations
- Key papers using the method

## Core Operations

### 1. Ingest

When the user provides a source, integrate it into the wiki.

Scope rule:
- Ingest exactly one user-requested paper or source per ingest action.
- Do not ingest neighboring or queued papers just because they are present in `raw/`.

Operational order:

1. Orient first.
   - Read `SCHEMA.md`, `index.md`, `_meta/source-registry.md`, and recent `log.md` entries.
   - Search for the paper by title, DOI, author, and key theory/construct terms.
   - If a matching paper page already exists, update it rather than creating a duplicate.

2. Stage the raw source.
   - Obsidian Web Clipper `.md` export -> save to `raw/clips/`
   - Raw PDF -> save to `raw/papers/`
   - Pasted text or notes -> save to `raw/notes/`
   - For a requested paper PDF, determine the canonical stem from the author list, year, and title.
   - If the incoming filename is noncanonical, rename that PDF to the canonical stem.
   - Convert the requested PDF with MarkItDown using the same canonical stem in the same directory:
     `markitdown canonical-paper.pdf -o canonical-paper.md`

3. Update `_meta/source-registry.md` provisionally.
   - Record canonical stem.
   - Record original filename.
   - Record current raw files.
   - Record DOI when known.
   - Record a provisional status such as `queued`, `renamed`, `converted`, or `needs-review`.
   - Do this before deep extraction so interrupted work still leaves the source tracked.

4. Read the selected source directly.
   - Read the generated paper markdown for understanding.
   - Consult the PDF when formatting, tables, figures, or wording require verification.
   - If a PDF and its MarkItDown markdown derivative both exist, list both in the paper page `sources` frontmatter and use the markdown derivative for reading.
   - If the clipped page, generated markdown, and PDF disagree on substantive details, verify against the PDF first and note the discrepancy if it matters.

5. Extract the paper structure.
   - Extract the paper abstract into the paper page frontmatter when available.
   - Identify the theories/frameworks used in the paper.
   - Identify the mechanisms or causal explanations proposed or tested in the paper.
   - Identify the methods, measures, datasets, and outcome variables used in the paper.

6. Write content pages in dependency order.
   - Create or update the paper page first. This is the anchor artifact for the ingest.
   - Create or update dedicated theory/mechanism/method pages only when they are central enough to be reusable beyond the single paper page.
   - If a dedicated page is not justified yet, still record the item clearly on the paper page.

7. Update `index.md`.
   - Add new pages only after they actually exist.
   - Update the total page count after all page writes are complete.

8. Finalize `_meta/source-registry.md`.
   - Add the linked paper page when one exists.
   - Set the final status such as `ingested`, `partial`, or `needs-review`.
   - Keep notes about abstract-only coverage, naming uncertainty, or unresolved discrepancies.

9. Append `log.md` last.
   - Record the ingest only after the paper page, supporting pages, index, and registry are all updated.
   - Treat the log as the completion record, not the plan.

10. Report all changed files to the user.

For paper pages, prioritize:
- abstract
- research question or problem
- theory or conceptual framing
- constructs and variables
- relationships or hypotheses
- mechanisms
- methodology and design
- sample/data/context
- findings/results
- contributions
- limitations
- future work

Why this order is preferred:
- orientation first prevents duplicates and preserves consistency
- provisional registry updates provide crash safety
- the paper page comes before reusable concept pages because the paper is the source-grounded anchor
- the index should list finished pages, not planned ones
- the log should record completed work, so it belongs last

### 2. Query

When the user asks a research question about the wiki's domain:

1. Read `index.md`
2. Read `_meta/source-registry.md` if source completeness matters for the question
3. Search the wiki for the relevant papers, theories, constructs, mechanisms, and methods
4. Read the relevant pages
5. Synthesize an answer grounded in the available sources
6. State the evidence base clearly:
   - which paper pages informed the answer
   - whether the answer depends on full text or abstract-only pages
   - where the answer is inference rather than explicit source wording
7. File durable answers back into `queries/` when worthwhile
8. Append to `log.md`

If the available sources do not support a confident answer, say so directly.

### 3. Lint

When the user asks to lint or audit the academic wiki, check for:

1. Orphan pages
2. Broken wikilinks
3. Index completeness
4. Missing or malformed frontmatter
5. Tags not present in the taxonomy
6. Paper pages missing one or more required sections:
   - research question
   - theory
   - constructs
   - methods
   - results
   - contributions
   - limitations
7. Pages with no clear source traceability
8. Abstract-only pages not marked as such
9. Contradictory findings across linked pages
10. Oversized pages that should be split
11. Stale pages when newer ingested sources exist on the same topic
12. Log rotation needs
13. Source registry completeness:
   - raw paper files missing from `_meta/source-registry.md`
   - registry entries marked `ingested` with no paper page
   - paper pages with no matching registry entry
   - mismatched PDF/markdown stems
   - filenames that violate canonical naming rules
14. Important theories, constructs, or mechanisms mentioned repeatedly but still
    lacking their own durable page
15. Central theories, mechanisms, or methods that are discussed in paper pages
    but do not yet have dedicated pages even though they appear reusable

Report findings by severity:
- Evidence and traceability problems
- Broken navigation
- Contradictions
- Missing academic structure
- Staleness and style issues

Append a `lint` entry to `log.md`.

## Working with the Wiki

### Searching

Use search as a navigation and verification tool, not as the primary reading
method.

Search by:
- paper title
- DOI
- author
- registry status
- theory
- construct
- mechanism
- method
- tag

When searching before page creation, prefer terms that reduce duplicates:
- exact title fragments
- DOI strings
- surname + year
- canonical construct names

When working with a paper:
- read the paper markdown directly for understanding and synthesis
- use search to jump to headings, hypotheses, variables, tables, or exact result wording
- rely on the source text, not memory alone, for precise extraction

### Archiving

When content is superseded or out of scope:

1. Create `_archive/` if needed
2. Move the page there while preserving path shape
3. Remove it from `index.md`
4. Update linking pages
5. Log the archive action

## Obsidian Integration

This wiki is intended to work well with Obsidian:
- Web Clipper outputs are markdown files and can be stored in `raw/clips/`
- PDFs can live in `raw/papers/`
- MarkItDown-generated paper markdown can live next to the PDFs in `raw/papers/`
- `[[wikilinks]]` support navigation and graph view
- YAML frontmatter supports Dataview
- `abstract` frontmatter on paper pages supports quick triage of potentially
  related papers before opening the full page

Recommended setup:
- Keep the wiki directory as an Obsidian vault
- Store clipped article pages and paper metadata in `raw/clips/`
- Store raw PDFs in `raw/papers/`
- Keep `_meta/source-registry.md` visible in the vault so queued versus ingested papers stay obvious
- Use Dataview for paper tables and construct inventories

## Pitfalls

- Never modify the contents of files in `raw/`
- Do not rename paper files without updating `_meta/source-registry.md`
- Never present a generic summary when the user needs academic structure
- Never claim a paper says something that is not supported by the ingested source
- Never treat a landing page or abstract as equivalent to the full paper without marking the limitation
- Always orient first before creating or updating pages
- Always update `_meta/source-registry.md`, `index.md`, and `log.md`
- Do not create comparison or review artifacts just because multiple papers are related
- Do not create duplicate construct pages under near-synonyms without resolving naming
- Do not create standalone pages for passing mentions
- Do not hide contradictions; record them explicitly
- Ask before a mass update that would touch 10+ existing pages

## Default Academic Extraction Checklist

Unless the user requests a different template, extract the following from each paper:

1. Citation details
2. Abstract
3. Research question or problem
4. Theory or conceptual framing
5. Constructs or variables
6. Relationships, propositions, or hypotheses
7. Mechanisms or causal explanations
8. Methodology and design
9. Sample, data, and context
10. Results and findings
11. Contributions
12. Limitations
13. Future research directions
14. What is explicit in the source
15. What is inferred by the agent

This is the baseline standard for academically useful paper pages.
