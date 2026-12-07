# MD² Roadmap

```mermaid
flowchart LR
    P0["Phase 0<br/>Research"]:::now --> P1["Phase 1<br/>Notation"]
    P1 --> P2["Phase 2<br/>Model mapping"]
    P2 --> P3["Phase 3<br/>Package"]
    P3 --> P4["Phase 4<br/>Tooling"]
    P4 --> P5["Phase 5<br/>Community"]
    classDef now fill:#4f46e5,color:#fff,stroke:#312e81
```

## Phase 0 · Research *(current)*

**Goal:** understand the ground before writing a spec.

- [x] Fork Stencila as the foundation (`clickbytes/md-squared`)
- [x] Write the vision, landscape and draft spec
- [x] Position MD² as an AI-context format ([AI-CONTEXT.md](AI-CONTEXT.md))
- [x] Security model: capability ladder, execution last ([SECURITY.md](SECURITY.md))
- [x] Catalogue Markdown's concrete limitations ([MARKDOWN-LIMITATIONS.md](MARKDOWN-LIMITATIONS.md))
- [x] Fork parser, spec, repomix and llms-txt ([FORKS.md](FORKS.md))
- [ ] Gap analysis: list every Stencila Schema node type and whether `.smd` encodes it losslessly
- [ ] "Renders on GitHub" corpus: the same sample in `.smd`, MyST, Quarto and MD², with screenshots
- [ ] Decide open questions Q1–Q10 in [SPEC-DRAFT.md](SPEC-DRAFT.md#12-open-questions)

**Exit criteria:** a written decision record for each open question.

## Phase 1 · Notation (text layer)

**Goal:** `SPEC-text` v0.1, the `.md2` syntax.

- [ ] Formal grammar for annotations (comments, link titles, info strings)
- [ ] Conformance suite: `input.md2` → expected model JSON → expected GitHub rendering
- [ ] Canonical formatter rules (so `encode(parse(x))` is stable)

**Exit criteria:** 100 % of the suite renders sensibly on GitHub *and* parses to the expected model.

## Phase 2 · Model mapping (lossless bridge)

**Goal:** text ↔ Stencila Schema with zero loss.

- [ ] `rust/codec-md2`, built on `codec-markdown` / `codec-markdown-trait`
- [ ] T3 sidecar for nodes without a text form
- [ ] Property tests: `model → md2 → model` identity across all schema types

**Exit criteria:** round-trip property tests pass for every node type in the schema.

## Phase 3 · Package (`.md2z`)

**Goal:** a single, self-describing, compressed file.

- [ ] Manifest schema (RO-Crate profile)
- [ ] Content-addressed assets and outputs
- [ ] `md2 pack` / `md2 unpack` / `md2 verify`
- [ ] Benchmarks against CBOR+Zstd, JSON+Zip, `.ipynb`, `.docx`

## Phase 4 · AI pipelines & tooling

- [ ] `md2-cli`: `ingest`, `cat`, `select`, `rank`, `redact`, `budget`, `pack`, `render`, `verify`
- [ ] `md2` output style in **md2-repomix** (first real ingest source)
- [ ] `llms.txt` view in **md2-llms-txt**
- [ ] `md2-mcp`: serve chunks and bundles to agents over MCP
- [ ] Pipeline stages as sandboxed WASM plugins (Extism)
- [ ] `stencila convert` support for `md2` / `md2z`
- [ ] VS Code preview and syntax highlighting for annotations
- [ ] LLM view with ID-addressable edit operations and provenance
- [ ] Graph export (JSON-LD / RDF)

## Phase 5 · Community & upstream

- [ ] Propose generally useful changes back to Stencila
- [ ] Publish the spec and conformance suite independently of the implementation
- [ ] Reach out to MyST / Quarto / Obsidian communities for interoperability

## Working agreements

- **Upstream stays clean:** `main` mirrors `stencila/stencila`. MD² work happens on `md2` and in `md2/` or new crates (`rust/codec-md2`, …), so upstream merges stay conflict-free.
- **Spec before code:** each phase starts with a written decision in `md2/`.
- **English** for all code, docs and discussions.
