# MD² Landscape

MD² does not start from zero. Before writing a new format, we looked at what already exists and asked of each project: **what does it get right, and what should MD² borrow?**

The central question again:

> **New markup language, or new way of storing and organising information?**

Each project below leans to one side. MD² wants a lossless bridge between the two.

```mermaid
quadrantChart
    title Notation vs. storage focus
    x-axis "Plain-text notation" --> "Rich container / model"
    y-axis "Prose and docs" --> "Data, code, semantics"
    quadrant-1 "Rich model, semantic"
    quadrant-2 "Text-first, semantic"
    quadrant-3 "Text-first, prose"
    quadrant-4 "Container, prose"
    Stencila: [0.62, 0.85]
    MyST: [0.35, 0.65]
    Quarto: [0.40, 0.72]
    Pandoc: [0.55, 0.45]
    AsciiDoc: [0.25, 0.35]
    Typst: [0.30, 0.40]
    Jupyter: [0.80, 0.78]
    TiddlyWiki: [0.75, 0.30]
    RO-Crate: [0.88, 0.90]
    Obsidian: [0.15, 0.50]
    EPUB: [0.85, 0.15]
    OpenDocument: [0.92, 0.25]
    MD2 target: [0.50, 0.88]
```

*Positions are qualitative, for discussion only.*

## Comparison

| Project | Main strength | Format | Weakness for MD²'s goal | What MD² takes |
| --- | --- | --- | --- | --- |
| **[Stencila](https://github.com/stencila/stencila)** | Semantics, AI, computation, 200+ schema types | `.smd`, CBOR(+Zstd), JSON(+Zip) | `.smd` extensions misrender elsewhere; some nodes lost in text | **The model, codecs and runtime (we fork it)** |
| **[MyST](https://github.com/jupyter-book/mystmd)** | Rich scientific Markdown, cross-refs | `.md` | `{directive}` syntax shows as raw code in plain viewers | Role/directive concepts, reference resolution |
| **[Quarto](https://github.com/quarto-dev/quarto-cli)** | Computational docs, multi-output publishing | `.qmd` | Pandoc div syntax (`:::`) not CommonMark-native | `{#id .class key=val}` attribute model, publishing profiles |
| **[Pandoc](https://github.com/jgm/pandoc)** | Universal converter and AST | AST / JSON | AST is an interchange format, not a storage format | AST-as-interchange, filter pipeline idea |
| **[AsciiDoc](https://github.com/asciidoctor/asciidoctor)** | Mature docs syntax | `.adoc` | Not Markdown; separate ecosystem | Includes, attributes, conditional content |
| **[Typst](https://github.com/typst/typst)** | Fast, programmable typesetting | `.typ` | Layout-centric, not semantic interchange | Incremental compilation, good error messages |
| **[Jupyter](https://github.com/jupyter/nbformat)** | Code + outputs + embedded media | `.ipynb` | JSON in git is painful; base64 outputs bloat diffs | Outputs travel with source (but as hashed assets) |
| **[TiddlyWiki](https://github.com/TiddlyWiki/TiddlyWiki5)** | Fully self-contained single HTML file | `.html` | Content trapped in app-specific HTML | Single-file portability ideal |
| **[RO-Crate](https://github.com/ResearchObject/ro-crate)** | Semantic packaging of research data | JSON-LD | Metadata only, no authoring notation | **Package manifest model** |
| **[Obsidian](https://obsidian.md/)** | Linked notes, graph view, huge adoption | `.md` | `[[wikilinks]]` non-standard; no typed relations | Bidirectional links, graph as first-class view |
| **[EPUB](https://www.w3.org/TR/epub-33/)** | Standard text + media container | `.epub` | XHTML inside, not author-friendly | OCF container + manifest pattern |
| **[OpenDocument](https://www.oasis-open.org/committees/office/)** | Open office standard | `.odt` / `.fodt` | XML-heavy | **Dual form: flat (`.fodt`) vs packaged (`.odt`)** → `.md2` vs `.md2z` |

## Gap MD² fills

No existing project combines all four:

| Requirement | Stencila | MyST | Quarto | Jupyter | Obsidian | EPUB/ODF | **MD²** |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Renders correctly in *any* Markdown viewer | ◐ | ◐ | ◐ | ✗ | ◐ | ✗ | **✓** |
| Lossless typed model | ✓ | ◐ | ◐ | ◐ | ✗ | ◐ | **✓** |
| Single-file package with media | ◐ | ✗ | ◐ | ◐ | ✗ | ✓ | **✓** |
| Semantic relations / graph | ✓ | ◐ | ✗ | ✗ | ◐ | ✗ | **✓** |

✓ yes · ◐ partial · ✗ no. These are first-pass assessments, to be verified in Phase 0.

## Next research steps

1. Read `rust/codec-markdown` in this fork to see exactly which node types are lost in `.smd`.
2. Build a **"renders on GitHub" corpus**: the same content in `.smd`, MyST, Quarto and MD² draft syntax, screenshotted on GitHub and VS Code.
3. Compare container options (zip vs tar+zstd vs CBOR stream) on size, streaming and tool support.
