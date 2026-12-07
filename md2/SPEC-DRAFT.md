# MD² Specification: Draft 0.0

> **Status:** exploratory sketch. Every syntax choice here is a *candidate* to be validated in Phase 1.
> Nothing is stable. Breaking changes are expected.

## 0. Conformance rule (the one rule that is not negotiable)

> **A conforming `.md2` file MUST be valid CommonMark (with GFM extensions), and MUST render as a reasonable document in a renderer that knows nothing about MD².**

Every syntax proposal below is tested against this rule. If a feature cannot satisfy it, the feature is stored in the **model** (sidecar or package), not in the text.

## 1. Encoding tiers

MD² encodes each piece of the document model in the **lowest tier that can hold it losslessly**:

| Tier | Mechanism | Visible in plain viewers? | Used for |
| --- | --- | --- | --- |
| **T1 · Native** | CommonMark + GFM: headings, lists, tables, alerts, `$math$`, fenced code | Yes, rendered natively | Prose, structure, math, admonitions |
| **T2 · Annotation** | HTML comments, link titles, fence info strings, front matter | No, or harmless | IDs, block types, relations, exec flags, metadata |
| **T3 · Model** | Sidecar `doc.md2.json` or package `model.cbor` | Not in text | Anything T1/T2 cannot express losslessly |

## 2. Front matter (T2)

Standard YAML front matter. Keys map to Stencila `Article` properties.

```yaml
---
md2: 0.0                   # MD² version
id: doc:coffee-memory      # stable document ID
title: Coffee and short-term memory
authors:
  - name: Ada Example
    orcid: 0000-0000-0000-0000
keywords: [caffeine, memory]
---
```

## 3. Block annotations (T2)

Typed blocks wrap ordinary Markdown in **paired HTML comments**. Renderers hide comments, so readers see only the content.

```markdown
<!-- md2:figure #fig-recall -->
![Recall by condition](sha256:9f2c3a….png)

Recall rose by 12% in the caffeine group.
<!-- /md2 -->
```

Grammar (candidate):

```text
open  := "<!--" WS "md2:" type ( WS "#" id )? ( WS key "=" value )* WS "-->"
close := "<!--" WS "/md2" ( ":" type )? WS "-->"
```

Candidate block types: `figure`, `table`, `claim`, `hypothesis`, `evidence`, `section`, `include`, `instruction`, `suggestion`, `aside`, `context`, `summary`, `chart`.

**Single-line form** for annotating the *next* block only:

```markdown
<!-- md2:claim #c1 confidence=0.8 -->
Caffeine improves short-term recall in adults.
```

## 4. Relations (T2)

Typed links reuse the CommonMark **link title** slot. Plain renderers show a normal link with a tooltip.

```markdown
This result [supports H1](#h1 "md2:supports") and
[contradicts Smith 2019](doi:10.1234/abcd "md2:refutes").
```

Candidate relation vocabulary (aligned with Stencila Schema / schema.org where possible):
`supports`, `refutes`, `cites`, `derivedFrom`, `partOf`, `sameAs`, `seeAlso`.

Wiki-style links (`[[Note]]`) are **not** used in the canonical text form because they misrender in CommonMark. Tools MAY accept them on input and normalise them.

## 5. Code and computation (T1 + T2)

Fence info strings carry flags. Unknown words in the info string are ignored by renderers, so the block still renders as highlighted code.

````markdown
```python md2:exec #chunk-plot
plot(recall)
```
````

Outputs are **not** inlined as base64. They are content-addressed assets in the package or sidecar, referenced by the node ID.

## 6. Math (T1)

GFM math: `$…$` inline and `$$…$$` display. Optional ID via annotation:

```markdown
<!-- md2:math #eq-1 -->
$$ E = mc^2 $$
```

## 7. Media and assets (T1 + T3)

- Canonical reference: `sha256:<hex>.<ext>`, resolved through the package or a local `assets/` folder.
- **Authoring convenience:** relative paths (`images/fig.png`) are allowed; `md2 pack` rewrites them to hashes.
- Each asset's media type, size, licence and alt text live in the manifest.

## 8. Stable IDs

- Every annotated node MAY carry `#id`; tools MUST assign one when missing (`fig-1`, `c-3`, …) and MUST keep it across reorders.
- IDs are the anchor for links, comments, AI edit operations and provenance records.

## 9. AI context annotations (T2)

See [AI-CONTEXT.md](AI-CONTEXT.md) for the rationale.

```markdown
<!-- md2:context #auth-flow src=repo:src/auth.ts@a1b2c3 trust=internal priority=high tags=auth,api -->
## Login flow
Tokens are refreshed 60 s before expiry.
<!-- /md2 -->

<!-- md2:summary for=#auth-flow -->
Login tokens refresh 60 s before expiry.

<!-- md2:instruction #i1 trust=system -->
Answer only from the provided chunks and cite them by ID.
```

| Attribute | Values | Set by |
| --- | --- | --- |
| `src` | `repo:<path>@<commit>`, `docs:<path>`, `https://…`, `doi:…` | ingest |
| `trust` | `system` · `internal` · `external` · `untrusted` | ingest / author |
| `by` | `human:<id>` · `ai:<model>` · `tool:<name>` | author / ingest |
| `reviewed` | `true` · `false` | reviewer |
| `priority` | `high` · `normal` · `low` | author / rank stage |
| `tokens` | integer (computed, never hand-written) | tooling |
| `updated` | ISO date | ingest |
| `tags` | comma list | author / ingest |

Rules:
1. Tooling MUST NOT render a block as an *instruction* unless it is `md2:instruction` with `trust` at or above the pipeline's threshold.
2. Pipeline stages MUST preserve `src`, `trust`, `by` and `reviewed`.
3. Ingest MUST strip or flag invisible Unicode (tag characters, bidi overrides, zero-width) in `external`/`untrusted` chunks.

## 10. Charts and diagrams (T1 + T3)

Visuals are **declarative** (capability level L1, see [SECURITY.md](SECURITY.md)).

````markdown
```vega-lite md2:chart #fig-recall data=sha256:4be1….csv
{ "mark": "bar",
  "encoding": { "x": {"field": "group", "type": "nominal"},
                "y": {"field": "recall", "type": "quantitative"} } }
```

```mermaid
flowchart LR
  A[Ingest] --> B[Select] --> C[Pack]
```
````

- `data=` MUST reference a hashed asset. Remote `data.url` values are rejected.
- Packages SHOULD carry a pre-rendered SVG fallback (an L2 output) for viewers without a renderer.
- LLM views render charts as **data table + encoding summary**, not as images.

## 11. Package: `.md2z` (T3)

A Zstandard-compressed container. **Candidate** internal layout (format choice open: tar, zip or CBOR stream):

```text
doc.md2z
├─ manifest.jsonld      # RO-Crate-style: files, media types, licences, authors, hashes
├─ doc.md2              # the readable text layer (always present)
├─ model.cbor           # full Stencila Schema node tree (lossless)
├─ assets/
│  └─ sha256-9f2c3a….png
├─ outputs/             # cached execution outputs, by chunk ID
├─ graph.jsonld         # relations exported as linked data (optional)
└─ history/             # provenance / revision log (optional)
```

Invariants:
1. `doc.md2` alone is a useful document.
2. `model.cbor` alone is a complete document.
3. `encode(model.cbor) ≡ doc.md2` for canonical formatting.

## 12. Open questions

| # | Question | Options |
| --- | --- | --- |
| Q1 | Container format | zip (EPUB/ODF-like, ubiquitous) · tar+zstd · pure CBOR stream (Stencila native) |
| Q2 | Where does T3 data live in *flat* (git) form? | sidecar `doc.md2.json` · trailing hidden comment block · `.md2/` directory |
| Q3 | Comment-pair syntax vs. GFM alerts for typed blocks | comments (invisible) · alerts (visible but limited set) |
| Q4 | Extension spelling | `.md2` canonical, `.md²` alias (current proposal) · `.md²` only |
| Q5 | Relation vocabulary | Stencila Schema only · + schema.org · + custom namespaces |
| Q6 | Provenance granularity | per block · per inline span · per character range |
| Q7 | Upstream strategy | new codec `codec-md2` · profile of `codec-markdown` · contribute to `.smd` directly |
| Q8 | Token counts | per-tokenizer map (`tokens.<tokenizer>=…`) · one reference tokenizer · bytes only |
| Q9 | Instruction threshold | fixed `internal` · configurable per pipeline · per-agent policy file |
| Q10 | Chart fallback | always embed SVG fallback · only in `.md2z` · never |
