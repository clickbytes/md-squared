# MD² Forks & Ecosystem

MD² is assembled from existing open-source work. We **fork** only what we expect to change. Everything else is a **dependency** or a **reference**.

```mermaid
flowchart TB
    subgraph Forked["Forked under clickbytes/"]
      S["md-squared<br/>(stencila/stencila)<br/>model · codecs · hub"]
      P["md2-markdown-rs<br/>(wooorm/markdown-rs)<br/>parser"]
      C["md2-commonmark-spec<br/>(commonmark/commonmark-spec)<br/>spec + conformance"]
      R["md2-repomix<br/>(yamadashy/repomix)<br/>repo → MD² ingest"]
      L["md2-llms-txt<br/>(AnswerDotAI/llms-txt)<br/>AI index profile"]
    end
    subgraph Deps["Dependencies (no fork)"]
      F[mdformat + mdformat-md2]
      V[Vega-Lite / vega-interpreter]
      M[Mermaid]
      K[KaTeX]
      D[DOMPurify]
      Y[Pyodide]
      W[wasmtime / Extism]
    end
    P --> S
    C -. conformance tests .-> P
    R -->|chunks| S
    S -->|llms view| L
    S --> V & M & K & D
    S -->|L3 compute| Y & W
```

## 1. Forks created

| Fork | Upstream | License | Why we fork it | First task |
| --- | --- | --- | --- | --- |
| **[clickbytes/md-squared](https://github.com/clickbytes/md-squared)** | [stencila/stencila](https://github.com/stencila/stencila) | Apache-2.0 | Document model, 40+ codecs, CBOR/Zstd, execution. **The MD² hub.** | Gap analysis of `rust/codec-markdown` |
| **[clickbytes/md2-markdown-rs](https://github.com/clickbytes/md2-markdown-rs)** | [wooorm/markdown-rs](https://github.com/wooorm/markdown-rs) | MIT | The exact parser Stencila uses (`markdown = "1.0"` in `codec-markdown`). We need MD² annotations parsed **with source positions** (comment pairs, link-title relations, info-string flags). Upstream activity is slow (last push April 2025), so a fork gives us control. | Prototype `md2:` comment-pair recognition as an mdast extension |
| **[clickbytes/md2-commonmark-spec](https://github.com/clickbytes/md2-commonmark-spec)** | [commonmark/commonmark-spec](https://github.com/commonmark/commonmark-spec) | Spec: CC-BY-SA 4.0 · tools: BSD-2 | Its `spec.txt` + `spec_tests.py` format is the industry standard for executable specs. MD²'s spec will be written the same way, so every rule ships with tests. *A derived spec text must also be CC-BY-SA 4.0.* | Add an `md2-spec.txt` with the first 20 conformance examples |
| **[clickbytes/md2-repomix](https://github.com/clickbytes/md2-repomix)** | [yamadashy/repomix](https://github.com/yamadashy/repomix) | MIT | The most used "pack a repo for an LLM" tool. It already has `markdown`, `xml` and `plain` output styles; adding an **`md2` style** gives us the ingest stage of the AI pipeline with real users. | Add `md2Style.ts`: one `md2:context` chunk per file with `src`, `hash`, `tokens` |
| **[clickbytes/md2-llms-txt](https://github.com/clickbytes/md2-llms-txt)** | [AnswerDotAI/llms-txt](https://github.com/AnswerDotAI/llms-txt) | Apache-2.0 | `llms.txt` is the emerging site index for LLMs. MD² can *generate* it as a view, and propose an optional extension with chunk IDs, trust and hashes. | Draft an "MD² profile" section and a generator from `.md2z` |

**Fork hygiene:** each fork keeps upstream `main` untouched. MD² work goes on an `md2` branch, and generally useful fixes are offered back upstream as PRs.

## 2. Candidates: dependencies (use, don't fork)

| Project | License | Role in MD² | Ladder level |
| --- | --- | --- | --- |
| [vega/vega-lite](https://github.com/vega/vega-lite) + [vega-interpreter](https://github.com/vega/vega/tree/main/packages/vega-interpreter) | BSD-3 | Declarative charts; CSP-safe expression evaluation | L1 |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | MIT | Diagrams; renders natively on GitHub | L1 |
| [KaTeX/KaTeX](https://github.com/KaTeX/KaTeX) | MIT | Fast, safe math rendering (`trust: false`) | L1 |
| [cure53/DOMPurify](https://github.com/cure53/DOMPurify) | Apache-2.0 / MPL-2.0 | HTML and SVG sanitising | L0–L1 |
| [pyodide/pyodide](https://github.com/pyodide/pyodide) | MPL-2.0 | Python in WASM: the default sandboxed compute | L3 |
| [bytecodealliance/wasmtime](https://github.com/bytecodealliance/wasmtime) | Apache-2.0 | WASM runtime for sandboxed stages | L3 |
| [extism/extism](https://github.com/extism/extism) | BSD-3 | Plugin framework: pipeline stages as WASM plugins | L3 |
| [micromark/micromark](https://github.com/micromark/micromark) + [remarkjs/remark](https://github.com/remarkjs/remark) | MIT | JS side (VS Code preview, web viewer) via a new `remark-md2` plugin | L0–L1 |
| [hukkin/mdformat](https://github.com/hukkin/mdformat) | MIT | **Canonical formatter** for authors without Stencila (pre-commit). It checks that formatting does not change the rendered HTML. Extended with a new `mdformat-md2` plugin, not a fork. Stencila does not use or fork it. | n/a |

## 3. Candidates: possible future forks

Fork these only when there is a concrete change to make:

| Project | License | Trigger to fork |
| --- | --- | --- |
| [ResearchObject/ro-crate](https://github.com/ResearchObject/ro-crate) | Apache-2.0 | When the MD² manifest is ready to be proposed as an official RO-Crate profile |
| [coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest) | MIT | If we want a Python ingest path alongside repomix |
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | MIT | To propose MD² annotations (trust, IDs) for `AGENTS.md` files |
| [kivikakk/comrak](https://github.com/kivikakk/comrak) | BSD-2 | If markdown-rs proves hard to extend (comrak has GFM + `sourcepos`) |
| [pulldown-cmark/pulldown-cmark](https://github.com/pulldown-cmark/pulldown-cmark) | MIT | Fast streaming parse for large ingest jobs |
| [jupyter/nbformat](https://github.com/jupyter/nbformat) | BSD-3 | `.ipynb ↔ .md2` converter with outputs as L2 assets |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | MIT | Only if we need a hardened "MD² strict" build |

## 4. References (study, don't depend on)

- [jgm/djot](https://github.com/jgm/djot): cleaner light-markup design by the CommonMark author; good ideas on attributes.
- [jupyter-book/mystmd](https://github.com/jupyter-book/mystmd): roles/directives and cross-references.
- [quarto-dev/quarto-cli](https://github.com/quarto-dev/quarto-cli): publishing profiles.
- [modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol): target protocol for a planned `md2-mcp` server.

## 5. New repositories planned (not forks)

| Repo | Purpose |
| --- | --- |
| `md2-cli` | The `md2` pipeline CLI (`ingest`, `select`, `budget`, `pack`, `render`, `verify`) |
| `mdformat-md2` | mdformat plugin: keeps `md2:` annotations, link-title relations and info-string flags canonical; must pass the same conformance suite as `codec-md2` |
| `md2-gate` | Execution gate G1–G7: taint propagation, capability policy, AST profiles, review signatures |
| `remark-md2` | unified/remark plugin for JS tooling and previews |
| `md2-vscode` | Preview, highlighting of annotations, trust and ID hover |
| `md2-mcp` | MCP server exposing MD² chunks and bundles to agents |
