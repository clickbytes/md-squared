# MD² Vision

> **Markdown, squared** = Markdown × Model.
> A notation people can read anywhere, and a document model that never loses information.

## 1. The problem

Markdown won because it is *just text*: readable raw, diffable, portable, and editable in any tool. But modern documents are more than prose. They hold:

- **multimedia**: images, audio, video, interactive figures
- **structured data**: tables, datasets, typed metadata
- **mathematics**: inline and display equations
- **code**: executable chunks *and* their outputs
- **semantics**: claims, hypotheses, evidence, citations, cross-document links
- **provenance**: who (or which AI) wrote what, when, and from which source
- **instructions for AI**: prompts, constraints, review tasks

Every attempt to fit all of that into Markdown hits the same wall. Either:

1. **New syntax** (`:::`, `{directive}`, `[[…]]`): the file stops rendering correctly anywhere except the one tool that understands it; or
2. **New container** (`.ipynb`, `.docx`, CBOR): the content is complete but no longer human-readable or diff-friendly.

## 2. The key insight: two problems, not one

> **Do we need a new markup language, or a new way of storing and organising information?**

The answer is: **both, as separate layers.**

| | Notation (text layer) | Storage & organisation (model + package) |
| --- | --- | --- |
| Optimised for | Humans, `git`, code review | Tools, archives, AI agents |
| Must be | Readable everywhere, minimal | Complete, typed, lossless |
| Failure mode if mixed | Syntax soup, broken rendering | Opaque blobs, unreviewable diffs |

MD² refuses the trade-off by giving each problem its own layer and a **lossless bridge** between them.

## 3. The three layers (+ views)

![MD² architecture](assets/md2-architecture.svg)

### ① Text layer: `doc.md2`
- 100 % valid **CommonMark + GFM**.
- Extensions live where renderers already ignore them or show them harmlessly: **HTML comments**, **link titles**, **fence info strings**, **front matter**.
- Opened in GitHub, VS Code, Obsidian or any Markdown viewer, it looks like a well-written Markdown document.

### ② Document model: Stencila Schema
- One typed tree (Article → Section → Figure → ImageObject …).
- Every addressable node has a **stable ID**, **provenance**, and **typed relations** (`supports`, `refutes`, `cites`, `derivedFrom`, …).
- It is the **single source of truth**: text, package and every view are projections of it.

### ③ Package layer: `doc.md2z`
- One file: **manifest** (JSON-LD, RO-Crate-like) + **the readable `.md2` text** + **CBOR model** + **content-addressed assets** + optional outputs, graph and history.
- Zstandard-compressed, streamable, signable.
- Unpacking always gives you a plain Markdown file back. **No lock-in.**

### ④ Views
The same model renders for different audiences:
- **People**: Markdown viewers, HTML, PDF, DOCX, slides (via Stencila codecs).
- **AI agents**: a token-lean LLM view with stable IDs so edits are precise and attributable.
- **Knowledge graphs**: claims, evidence and links exported as linked data.
- **Computation**: executable chunks with cached, reproducible outputs.

### Why this matters most for AI

The same properties that make documents lossless for tools make them **the best raw material for AI context**: chunks with IDs, provenance and trust levels, token-aware summaries, charts as data, and a hash manifest of exactly what a model was shown. MD² files compose through **pipelines** (ingest → select → rank → redact → budget → pack → render), so context becomes engineered, reproducible and auditable. See [AI-CONTEXT.md](AI-CONTEXT.md).

## 4. What success looks like

1. A researcher writes `paper.md2` in any editor. It renders correctly on GitHub with **zero** MD² tooling.
2. `md2 pack paper.md2` produces `paper.md2z`: one file with all figures, data, outputs and metadata.
3. A colleague opens `paper.md2z` in any MD²-aware tool, *or* simply unzips it and reads the Markdown.
4. An AI agent proposes edits by node ID. Provenance records exactly which paragraphs it touched.
5. Converting to DOCX, JATS, LaTeX or HTML and back **loses nothing** that the model knows.
6. A pipeline assembles a 32k-token context from repo, docs and web pages; the answer cites chunk IDs, and `md2 verify` proves every citation.
7. Nothing executes on open. Charts are declarative; Python runs only when someone asks, in a sandbox ([SECURITY.md](SECURITY.md)).

## 5. Non-goals (for now)

- Replacing LaTeX/Typst for precision typesetting.
- A WYSIWYG editor. We reuse existing editors and Stencila's tooling.
- A new schema. We extend Stencila Schema only where strictly necessary, and propose changes upstream.
- Breaking CommonMark. If a feature cannot degrade gracefully, it goes to the model, not the syntax.

## 6. Why build on Stencila

Stencila already solved the hardest part, **the model**: 200+ schema types, 40+ codecs, lossless CBOR/CBOR+Zstd and JSON+Zip, executable documents and AI instructions. Its own docs name the gap MD² targets:

> *“Some Stencila node types still have no Markdown representation and are lost when encoding to Stencila Markdown.”*
> *“The `:::` and `[[ … ]]` extension syntax is specific to Stencila and will not render correctly in other Markdown processors.”*
> (from `site/docs/formats/smd.smd`)

MD² = Stencila's model + a **gracefully degrading notation** + a **self-describing package**.
