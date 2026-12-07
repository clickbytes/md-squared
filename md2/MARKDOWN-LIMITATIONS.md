# Markdown's concrete limitations, and MD²'s answer to each

Markdown is excellent at what it was designed for: readable prose that converts to HTML. These are the specific places where it breaks for rich documents, for packaging and for AI context.

"CM" below means the [CommonMark spec](https://spec.commonmark.org/); "GFM" means [GitHub Flavored Markdown](https://github.github.com/gfm/).

**Legend:** T1 = native CommonMark/GFM · T2 = invisible annotation · T3 = model / package (see [SPEC-DRAFT.md](SPEC-DRAFT.md#1-encoding-tiers)).

## A. Structure & identity

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| A1 | **No block IDs** | You cannot give a paragraph, list or table an ID; heading anchors are generated differently by each renderer (GitHub slugs ≠ Pandoc ≠ Obsidian) | `#id` on any block, kept stable across edits | T2 |
| A2 | **No explicit section end** | A section ends only where the next heading of equal or higher level begins | Optional `md2:section` pairs; the model has real `Section` nodes | T2/T3 |
| A3 | **No figures or captions** | `![alt](img.png)` has alt text but no caption, number or label | `md2:figure` wraps image + caption | T2 |
| A4 | **No cross-references** | "See Figure 3" is plain text; renumbering breaks it | `[Figure](#fig-recall)` resolved and numbered by tooling | T1+T2 |
| A5 | **No includes / transclusion** | Re-using a section means copy-paste | `md2:include src=… select=#id` | T2 |

## B. Metadata & semantics

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| B1 | **Front matter is not in CommonMark** | YAML `---` blocks are a convention; CM renders them as a thematic break plus text | Front matter defined in the spec, mapped to the model | T2 |
| B2 | **No per-block metadata** | No way to say "this paragraph came from X, last checked on Y" | Key/value attributes on annotations | T2 |
| B3 | **Untyped links** | A link cannot say whether it *supports*, *refutes* or *cites* | Relation in the link title: `"md2:supports"` | T2 |
| B4 | **No dialect/version declaration** | A file does not say whether it is CM, GFM, MyST or Obsidian | `md2: <version>` in front matter | T2 |
| B5 | **No citations / bibliography** | `[@smith2019]` is Pandoc-only | Citation nodes from Stencila Schema; DOI links | T1+T3 |

## C. Content types

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| C1 | **Tables are GFM-only and minimal** | No merged cells, no multi-paragraph cells, no caption, no column types | Simple tables stay GFM; complex ones are kept in the model with a GFM approximation in text | T1+T3 |
| C2 | **Math is not in CommonMark** | `$…$` works on GitHub (GFM math) but not in many CM renderers, and dialects differ | GFM math in text; canonical MathML/TeX in the model | T1+T3 |
| C3 | **No audio, video or interactive media** | Only via raw HTML `<video>`, which is often stripped | Media nodes in the model; a poster image + link in text | T1+T3 |
| C4 | **Images have no size, credit or licence** | `![alt](x.png)` and nothing more | Asset metadata in the manifest | T3 |
| C5 | **Charts are pictures** | A PNG chart hides its data from search, screen readers and AI | Vega-Lite spec + hashed data (L1) | T1+T3 |
| C6 | **Diagrams need external tools** | Mermaid works on GitHub, elsewhere often not | Mermaid kept as text; pre-rendered SVG fallback in the package | T1+T3 |

## D. Fidelity & interoperability

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| D1 | **Dialect fragmentation** | CM, GFM, MultiMarkdown, Pandoc, MyST, Quarto and Obsidian disagree on extensions | One conformance rule: valid CM+GFM, with extensions only in comments, titles and info strings | T1/T2 |
| D2 | **Many syntaxes for one thing** | `*em*` vs `_em_`, `-` vs `*` lists, setext vs ATX headings cause diff noise | Canonical formatter: `encode(parse(x))` is stable | spec |
| D3 | **Lossy round-trips** | DOCX → MD → DOCX loses styles, comments and table structure | The model keeps everything; text is a projection of it | T3 |
| D4 | **Extensions break other renderers** | `:::` (Pandoc/Quarto/Stencila) and `{directive}` (MyST) show as raw text on GitHub | Extensions are invisible or harmless elsewhere | T2 |

## E. Security

| # | Limitation | Concrete example | MD² answer |
| --- | --- | --- | --- |
| E1 | **Raw HTML pass-through** | CM explicitly allows raw HTML; safety is left to each renderer's sanitiser | No raw HTML in MD²; only `md2:` comments ([SECURITY.md](SECURITY.md) T1) |
| E2 | **Remote images auto-load** | Tracking pixels; prompt-injected image URLs that leak data from AI chats | Hash-pinned local assets only (T2, T3) |
| E3 | **No integrity** | Linked images and includes can change after review | Hashes for every asset + signed manifest (T10) |
| E4 | **Dangerous URI schemes** | `javascript:` links, handled differently by each renderer | Scheme allowlist (T4) |

## F. Packaging

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| F1 | **A Markdown "document" is a folder** | Moving `doc.md` without `images/` breaks it | `.md2z`: one file with text, model and assets | T3 |
| F2 | **Data URIs bloat text** | Base64 images make files huge and diffs useless | Content-addressed assets, deduplicated | T3 |
| F3 | **No manifest** | Nothing lists the parts, their licences or hashes | RO-Crate-style `manifest.jsonld` | T3 |

## G. Computation

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| G1 | **Code blocks are inert** | Safe, but outputs are not linked to code and not reproducible | `md2:exec` flag + L2 outputs linked by chunk ID | T1+T2+T3 |
| G2 | **No execution safety model** | Tools that do execute Markdown code (notebook-style) run it with full user rights | Capability ladder L0–L4; execution last and sandboxed | spec |

## H. AI context

| # | Limitation | Concrete example | MD² answer | Tier |
| --- | --- | --- | --- | --- |
| H1 | **No chunk boundaries** | RAG chunkers split by heading or by N characters, mid-thought | `md2:context` blocks define chunks | T2 |
| H2 | **No verifiable citations** | "According to the docs…" cannot be traced to a specific passage | Answers cite `#id`; `md2 verify` checks them against hashes | T2+T3 |
| H3 | **No provenance** | AI-written text is re-ingested as if a human wrote it | `by=ai:<model>`, `reviewed=` | T2 |
| H4 | **Instructions look like data** | Untrusted text can contain "ignore previous instructions" | `trust` levels; only trusted instruction blocks are instructions | T2 |
| H5 | **No token/priority hints** | Context is truncated, not planned | `tokens=`, `priority=`, summaries | T2 |
| H6 | **No record of what the model saw** | Prompts are assembled and thrown away | `context.md2z` manifest + stage log | T3 |
| H7 | **Visuals are opaque to text models** | A chart PNG says nothing to a text-only model | Chart data + spec in the llm view | T1+T3 |

## Summary

| Area | Limitations listed | Main MD² mechanism |
| --- | :---: | --- |
| A · Structure & identity | 5 | Invisible annotations (IDs, figures, includes) |
| B · Metadata & semantics | 5 | Front matter + annotation attributes + typed links |
| C · Content types | 6 | GFM in text, full fidelity in the model, declarative charts |
| D · Fidelity & interop | 4 | Single conformance rule + canonical formatter + lossless model |
| E · Security | 4 | No raw HTML, hash-pinned assets, scheme allowlist |
| F · Packaging | 3 | `.md2z` container with manifest |
| G · Computation | 2 | Capability ladder, execution last |
| H · AI context | 7 | Chunks, trust, provenance, budgets, auditable bundle |
| **Total** | **36** | |
