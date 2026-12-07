# MD² as the format for AI context

> **Markdown is already the lingua franca of AI context.** System prompts, `AGENTS.md`, `CLAUDE.md`, `llms.txt`, READMEs and RAG corpora are all Markdown.
> MD² keeps that, and adds what Markdown is missing for machines: **addressable chunks, metadata, trust boundaries, token budgets and an auditable manifest.**

![MD² AI context pipeline](assets/md2-ai-pipeline.svg)

## 1. Why plain Markdown falls short as AI context

| Need in an AI pipeline | Plain Markdown today | Consequence |
| --- | --- | --- |
| Split content into meaningful chunks | Only headings, and no explicit section end | Chunkers guess by heading level or by character count, which cuts mid-thought |
| Cite *which* chunk an answer used | No stable block IDs; heading slugs differ per renderer | Citations point to "somewhere in this file" and cannot be verified |
| Know where text came from | No per-block metadata | Stale, duplicated or unlicensed content enters the prompt silently |
| Keep instructions apart from data | Everything is the same kind of text | Untrusted web/ticket text can pose as instructions (prompt injection) |
| Fit a token budget | No size or priority hints | Context is truncated from the end, not planned |
| Understand charts and images | Image link + alt text, at best | Text-only models see nothing; vision models see pixels, not the data |
| Reproduce what the model saw | The prompt is assembled ad hoc and discarded | Answers cannot be audited, diffed or replayed |
| Mark AI-generated content | No provenance | AI output gets re-ingested as if a human wrote it |

## 2. What MD² adds

| Capability | MD² mechanism | Degrades on GitHub as |
| --- | --- | --- |
| **Stable chunk IDs** | `<!-- md2:context #auth-flow -->` … `<!-- /md2 -->` | invisible |
| **Source & freshness** | `src=repo:auth.ts@a1b2c3 updated=2026-11-30` | invisible |
| **Trust level** | `trust=system \| internal \| external \| untrusted` | invisible |
| **Priority & size** | `priority=high tokens=420` (tokens computed by tooling) | invisible |
| **Summaries for budgets** | `<!-- md2:summary for=#adr-007 -->` short form used when the full chunk does not fit | shown as a short paragraph |
| **Typed relations** | `[supersedes ADR-003](#adr-003 "md2:supersedes")` | normal link |
| **Charts as data** | Vega-Lite spec + hashed CSV, readable by text models | JSON code block |
| **Provenance** | `by=ai:<model> reviewed=false` on generated blocks | invisible |
| **Auditable bundle** | `context.md2z` manifest: hash of every chunk + stage log | n/a (package) |

Example chunk:

```markdown
<!-- md2:context #auth-flow src=repo:src/auth.ts@a1b2c3 trust=internal priority=high tags=auth,api -->
## Login flow

Tokens are refreshed 60 s before expiry; see [ADR-007](#adr-007 "md2:derivedFrom").
<!-- /md2 -->
```

## 3. Pipelines: composing context like Unix pipes

MD² files are **composable**: every stage reads MD² and writes MD², so stages can be chained, cached and tested in isolation.

> The CLI below is a **design sketch**. Nothing is implemented yet.

```sh
# 1. Ingest: turn sources into MD² chunks (md2-repomix, Stencila codecs)
md2 ingest repo ./src               --trust internal  > code.md2
md2 ingest docs ./docs              --trust internal  > docs.md2
md2 ingest web  https://example.org --trust untrusted > web.md2

# 2. Compose: select → rank → redact → budget → render
md2 cat code.md2 docs.md2 web.md2 \
  | md2 select --tags auth,api --since 2026-11-01 \
  | md2 rank   --query "Why do logins time out after deploy?" \
  | md2 redact --secrets --pii \
  | md2 budget --tokens 32k --prefer priority=high --summarise-rest \
  | md2 pack   -o context.md2z          # manifest + stage log + hashes

# 3. Render for a specific model / harness
md2 render context.md2z --view llm --style xml > prompt.txt

# 4. Store the answer back as MD² with provenance and citations
md2 ingest answer reply.md --by ai:<model> --context context.md2z > answer.md2
md2 verify answer.md2               # every [#id] citation resolves to a hashed chunk
```

### Stage contract

| Rule | Why |
| --- | --- |
| Input and output are MD² (text or `.md2z`) | Any stage can be swapped, cached or run alone |
| Stages never drop provenance or trust metadata | Policy decisions stay possible downstream |
| Every removal is logged in the stage log | You can see *why* a chunk did not reach the model |
| Stages are pure where possible (same input gives same output) | Context is reproducible and cacheable by hash |
| Stages that need code run as sandboxed plugins (WASM) | See [SECURITY.md](SECURITY.md) |

```mermaid
flowchart LR
    subgraph Sources
      R[Repo] & D[Docs] & T[Tickets] & W[Web]
    end
    Sources --> I[ingest] --> C[(MD² chunks)]
    C --> S[select] --> K[rank] --> X[redact] --> B[budget] --> P[pack<br/>context.md2z]
    P --> V[render view] --> M{{Model}}
    M --> A[answer.md2<br/>provenance + citations]
    A -. re-ingest as trust=ai .-> C
```

## 4. Rendering views

The **storage** format (MD²) is separate from the **prompt** format. A view adapter renders the same bundle for the target model:

| View | Output | When |
| --- | --- | --- |
| `llm --style md` | Clean Markdown, IDs as `[#id]` markers | General chat models |
| `llm --style xml` | `<chunk id="auth-flow" trust="internal">…</chunk>` | Harnesses that use XML-tagged prompts |
| `llm --style json` | JSON array of chunks | Tool / function-calling pipelines |
| `index` | `llms.txt`-style link index | Discovery: let the agent fetch chunks on demand |
| `mcp` | Chunks served as MCP resources | Agents that pull context lazily (planned `md2-mcp`) |

## 5. Trust boundaries and prompt injection

MD² **cannot make prompt injection impossible**: a model can still be persuaded by text it reads. What it does is make trust **explicit and machine-enforceable** at the pipeline level:

1. Only `md2:instruction` blocks with `trust ≥ internal` are rendered *as instructions*. All other blocks are rendered *as quoted data*.
2. `untrusted` chunks are wrapped in explicit data delimiters in every view, and have links and images neutralised (no remote fetches, so nothing can be exfiltrated through image URLs).
3. Invisible Unicode (tag characters, bidi overrides, zero-width) is stripped or flagged at ingest.
4. Policy is configurable per pipeline, for example "drop `untrusted` chunks entirely for tool-using agents".
5. **Taint follows AI output.** Anything an AI writes inherits the lowest trust level of its context. Code written after reading `untrusted` chunks can only run in the L3 sandbox, without network, after human review ([SECURITY.md §2](SECURITY.md#2-execution-gate-code-must-pass-restrictions-before-it-runs)).

## 6. Why not just XML, JSON or `llms.txt`?

| Format | Good at | Missing for AI context |
| --- | --- | --- |
| Plain Markdown | Readable, token-efficient, models handle it well | IDs, metadata, trust, budgets, manifest |
| XML-tagged prompts | Clear boundaries for models | Not a storage or authoring format; no tooling for humans |
| JSON | Machine-parseable | Escaping noise and token overhead; poor for prose and diffs |
| `llms.txt` | Site-level index for LLMs | Only an index: no chunk metadata, trust or packaging |
| `AGENTS.md` / `CLAUDE.md` | Agent instructions per repo | Instructions only; no structure for data or provenance |
| **MD²** | **Stores** like Markdown, **ships** like a package | Renders to any of the above as a *view* |

MD² is meant to sit **underneath** these formats: author and store once, then render Markdown, XML, JSON, `llms.txt` or MCP resources as needed.
