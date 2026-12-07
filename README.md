<div align="center">
  <img src="md2/assets/md2-logo.svg" alt="MD²" width="260">

  <h3>Markdown, squared.</h3>
  <p><strong>A notation people can read anywhere + a document model that never loses information.</strong></p>

  <p>
    <img alt="status" src="https://img.shields.io/badge/status-concept-8b5cf6">
    <img alt="phase" src="https://img.shields.io/badge/phase-0%20·%20research-0891b2">
    <img alt="upstream" src="https://img.shields.io/badge/fork%20of-stencila%2Fstencila-4f46e5">
    <img alt="license" src="https://img.shields.io/badge/license-Apache--2.0-64748b">
  </p>

  <a href="md2/VISION.md">Vision</a> •
  <a href="md2/SPEC-DRAFT.md">Spec draft</a> •
  <a href="md2/LANDSCAPE.md">Landscape</a> •
  <a href="md2/ROADMAP.md">Roadmap</a> •
  <a href="md2/examples/hello.md2">Example</a> •
  <a href="UPSTREAM_README.md">Upstream README</a>
</div>

---

> [!IMPORTANT]
> **MD² is a concept-stage fork of [Stencila](https://github.com/stencila/stencila).**
> Nothing here is a stable format yet. The `md2` branch (default) holds the MD² vision and specs;
> `main` tracks upstream Stencila unchanged so we can keep pulling their work.

## The question

Before designing yet another Markdown flavour, MD² starts with one question:

> **Do we need a new _markup language_, or a new way of _storing and organising_ information?**

These are **two different problems**, and most existing formats mix them up:

| Problem | What it is about | Who it serves |
| --- | --- | --- |
| **Notation** | How a document is *written and read* as text | People: authors, reviewers, `git diff` |
| **Storage & organisation** | How a document is *kept, linked, packaged and computed* | Machines: tools, archives, AI agents |

MD² answers **both**, but **keeps them as separate layers**: a plain-text notation that degrades gracefully, and a typed model plus package that carries everything else.

## The concept at a glance

<p align="center">
  <img src="md2/assets/md2-architecture.svg" alt="MD² architecture: text layer, document model, package layer and views" width="100%">
</p>

```mermaid
flowchart LR
    T["① doc.md2<br/><i>text layer</i><br/>CommonMark-compatible"]
    M["② Document model<br/><i>Stencila Schema</i><br/>typed node tree + stable IDs"]
    P["③ doc.md2z<br/><i>package layer</i><br/>CBOR + assets + manifest, Zstd"]
    V1["👤 Markdown viewers<br/>HTML · PDF · DOCX"]
    V2["🤖 LLM view<br/>token-lean, ID-addressable"]
    V3["🕸 Knowledge graph<br/>claims · evidence · links"]

    T <-- "parse / encode" --> M
    M <-- "pack / unpack" --> P
    M --> V1 & V2 & V3
```

| Layer | File | Purpose | Key property |
| --- | --- | --- | --- |
| ① **Text** | `doc.md2` (`.md²`) | Author, review, diff, version in git | **Valid CommonMark.** Renders sensibly on GitHub, VS Code, Obsidian *without* MD² tooling |
| ② **Model** | in memory / `doc.md2.json` | Single source of truth for tools & AI | **Typed, lossless**, stable node IDs, provenance, relations |
| ③ **Package** | `doc.md2z` (`.md²z`) | Share, archive, sign, ship | **One file** with text + model + content-addressed media + manifest, Zstd-compressed |

## Design principles

1. **Graceful degradation first.** Any `.md2` file must look right in a plain Markdown viewer. Extensions hide in places CommonMark already ignores or shows harmlessly: HTML comments, link titles, fence info strings, front matter.
2. **Lossless by construction.** Anything the text cannot express goes to the model, never into the void. `model → text → model` must round-trip.
3. **Separate notation from storage.** The text layer is optimised for humans; the package layer for machines. Neither compromises the other.
4. **Stable identity.** Every addressable node (figure, claim, section, code chunk) has an ID that survives edits and reorders, so links, comments and AI edits stay anchored.
5. **Content-addressed media.** Images, data and outputs are referenced by hash (`sha256:…`), deduplicated and verifiable.
6. **AI-native, not AI-dependent.** Documents carry provenance (who/what wrote this), an LLM-friendly view, and precise edit targets, while staying 100 % usable without AI.
7. **Reuse, don't reinvent.** The model *is* Stencila Schema; the codecs (DOCX, JATS, LaTeX, ipynb, MyST, Quarto, …) come from Stencila.

## Why fork Stencila?

[Stencila](https://github.com/stencila/stencila) already has most of the *model* MD² needs: a typed schema for articles, media, math, executable code, claims, evidence, citations and AI instructions, plus lossless CBOR/CBOR+Zstd and JSON+Zip serialisations and 40+ codecs.

What it does **not** solve, and Stencila's own docs say so, is the **notation** gap:

| Stencila Markdown (`.smd`) today | MD² goal |
| --- | --- |
| Uses `:::` blocks and `[[ … ]]` inlines that **misrender on GitHub / VS Code** | Extensions are **invisible or harmless** in any CommonMark renderer |
| *"Some node types have no Markdown representation and are **lost**"* | **No loss:** unrepresentable parts live in the model / package |
| Binary CBOR+Zstd is compact but **not human-inspectable** | Package always contains the **readable `.md2` text** next to the binary model |
| A single file *or* a binary blob | **Dual form**: flat text for git, packed `.md2z` for distribution (like ODF's flat vs zipped) |

Same syntax goal, side by side:

<table>
<tr><th>Stencila Markdown</th><th>MD² (draft)</th></tr>
<tr><td>

```markdown
::: figure

![](images/recall.png)

Recall rose by 12%.

:::
```

</td><td>

```markdown
<!-- md2:figure #fig-recall -->
![Recall](sha256:9f2c….png)

Recall rose by 12%.
<!-- /md2 -->
```

</td></tr>
<tr><td>On GitHub: stray <code>:::</code> lines appear in the text.</td><td>On GitHub: a normal image and caption; markers are invisible.</td></tr>
</table>

See the full proposal in **[md2/SPEC-DRAFT.md](md2/SPEC-DRAFT.md)**.

## Landscape

MD² stands on the shoulders of many projects. What we borrow from each is in **[md2/LANDSCAPE.md](md2/LANDSCAPE.md)**.

| Project | Strength | Format | What MD² takes |
| --- | --- | --- | --- |
| [Stencila](https://github.com/stencila/stencila) | Semantics, AI, computation | `.smd` | **The model + codecs (upstream)** |
| [MyST](https://github.com/jupyter-book/mystmd) | Scientific Markdown | `.md` | Roles/directives, cross-references |
| [Quarto](https://github.com/quarto-dev/quarto-cli) | Computational documents | `.qmd` | Attribute syntax, multi-format publishing |
| [Pandoc](https://github.com/jgm/pandoc) | Universal document model | AST / JSON | AST as interchange, filters |
| [AsciiDoc](https://github.com/asciidoctor/asciidoctor) | Rich docs syntax | `.adoc` | Includes, attributes, conditionals |
| [Typst](https://github.com/typst/typst) | Modern LaTeX alternative | `.typ` | Incremental compilation, programmable layout |
| [Jupyter](https://github.com/jupyter/nbformat) | Code + outputs + images | `.ipynb` | Outputs stored with source (but not JSON-in-git pain) |
| [TiddlyWiki](https://github.com/TiddlyWiki/TiddlyWiki5) | Self-contained single file | `.html` | Single-file portability |
| [RO-Crate](https://github.com/ResearchObject/ro-crate) | Semantic research packages | JSON-LD | Package manifest |
| [Obsidian](https://obsidian.md/) | Linked notes, knowledge graph | `.md` | Bidirectional links, graph view |
| [EPUB](https://www.w3.org/TR/epub-33/) | Text + media container | `.epub` | Container + manifest (OCF) |
| [OpenDocument](https://www.oasis-open.org/committees/office/) | Office container standard | `.odt` / `.fodt` | Dual form: flat vs packaged |

## Roadmap

| Phase | Goal | Deliverables |
| --- | --- | --- |
| **0 · Research** *(now)* | Understand the ground | Vision, landscape, gap analysis of Stencila's `codec-markdown` |
| **1 · Notation** | Text layer spec | `SPEC-text` v0.1, conformance examples, “renders on GitHub” test corpus |
| **2 · Model mapping** | Lossless text ↔ model | MD² codec in `rust/codec-md2` (built on `codec-markdown`), round-trip tests |
| **3 · Package** | `.md2z` container | Manifest schema, content-addressed assets, pack/unpack CLI |
| **4 · Tooling** | Make it usable | `stencila convert` support, VS Code preview, LLM view, graph export |
| **5 · Community** | Upstream & standardise | Propose changes back to Stencila, public spec, test suite |

Details and open questions: **[md2/ROADMAP.md](md2/ROADMAP.md)**.

## Repository layout

```text
md-squared/            (fork of stencila/stencila)
├─ README.md           ← you are here (MD² vision)
├─ UPSTREAM_README.md  ← original Stencila README
├─ NOTICE.md           ← fork & attribution notice
├─ md2/                ← everything MD²-specific
│  ├─ VISION.md
│  ├─ SPEC-DRAFT.md
│  ├─ LANDSCAPE.md
│  ├─ ROADMAP.md
│  ├─ assets/          ← diagrams, logo
│  └─ examples/        ← sample .md2 documents
└─ rust/ ts/ schema/ … ← upstream Stencila (unchanged)
```

**Branches:** `md2` (default) holds MD² work · `main` mirrors upstream `stencila/stencila`.

## Naming

- **MD²** is the project name, read “MD squared”.
- `.md²` is the *display* extension; **`.md2`** is the canonical on-disk extension, because `²` is awkward in shells, URLs and some file systems. Tools must accept both.
- `.md2z` / `.md²z` is the packaged form.
- The repository is `md-squared` because GitHub repository names cannot contain `²`.

## License & credits

MD² is a fork of **[Stencila](https://github.com/stencila/stencila)** by Stencila Labs Limited and contributors, licensed under the **Apache License 2.0**. The upstream code is unchanged; MD² additions live in `md2/` and this README. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
