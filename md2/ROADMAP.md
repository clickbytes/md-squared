# MD² Roadmap

![MD² roadmap](assets/md2-roadmap.svg)

> Dates are **indicative targets**, not commitments. Each milestone ships only when its **exit criteria** *and* its **security gate** are met.

## Principles

1. **Security is a workstream, not a phase.** It starts on day one and every milestone has a security exit criterion.
2. **Spec before code.** Each workstream starts with a written decision in `md2/`.
3. **Quick wins early.** The `md2` style in **md2-repomix** ships in Phase 1, so the AI-context story is demonstrable before the full model exists.
4. **Upstream stays clean.** `main` in every fork mirrors upstream; MD² work lives on `md2` branches or in new crates/repos.
5. **Execution comes last.** No milestone before **M5** executes document code at all.

## Milestones

| | Target | Milestone | Exit criteria | Security gate |
| --- | --- | --- | --- | --- |
| **M0** ✓ | Dec 2026 | **Concept published** | Vision, spec draft, landscape, Markdown limitations, forks, threat model | Threat model v0 (T1–T17) |
| **M1** | Apr 2027 | **Spec v0.1** | Grammar for annotations; ≥ 100 conformance examples; every example renders sensibly on GitHub | Trust/taint attributes specified; **prompt-injection corpus** (≥ 50 hostile documents) part of the suite |
| **M2** | Jun 2027 | **First AI-context pipeline** | `repomix --style md2` → `md2 select / rank / budget / pack` → `md2 render --view llm`; `md2 verify` checks citations | Untrusted chunks always fenced as data; images/links neutralised in llm views; injection corpus passes |
| **M3** | Jul 2027 | **Lossless round-trip** | `codec-md2`: `model → md2 → model` identity for **every** Stencila Schema node type; `mdformat-md2` passes the same suite | Parser fuzzed (cargo-fuzz) with no crashes; invisible-Unicode handling tested |
| **M4** | Oct 2027 | **`.md2z` package** | `pack` / `unpack` / `verify` / `sign`; RO-Crate-style manifest; benchmarks vs CBOR+Zstd, JSON+Zip, `.ipynb`, `.docx` | Zip-slip and decompression-bomb tests; signature verification; hash-pinned assets only |
| **M5** | Oct 2027 | **Execution gate + sandbox** | G1–G7 implemented for Python; L3 Pyodide sandbox; L2 outputs with run records | **Taint propagation enforced end to end**; red-team exercise: AI agent + poisoned context must not get code past L3 or onto the network |
| **M6** | Dec 2027 | **v1.0 release candidate** | Spec v0.9+, CLI, VS Code preview, MCP server, docs | **External security audit** with no open high/critical findings |

## Workstreams

### 1 · Spec & format · `md2-commonmark-spec`, `mdformat-md2`

- [x] Draft spec v0.0 ([SPEC-DRAFT.md](SPEC-DRAFT.md))
- [ ] Decide open questions Q1–Q10 ([SPEC-DRAFT.md](SPEC-DRAFT.md#12-open-questions))
- [ ] `md2-spec.txt` in CommonMark `spec_tests` format, ≥ 100 examples (**M1**)
- [ ] Canonical formatting rules; `mdformat-md2` plugin (**M3**)
- [ ] Spec v0.9 → 1.0 RC (**M6**)

### 2 · Parser & model · `md2-markdown-rs`, `md-squared`

- [ ] Gap analysis: every Stencila Schema node type vs `.smd` fidelity
- [ ] `md2:` comment pairs, link-title relations and info-string flags parsed with source positions
- [ ] `rust/codec-md2` on top of `codec-markdown`; T3 sidecar for nodes with no text form
- [ ] Property tests + fuzzing (**M3**)

### 3 · Package · `md-squared`

- [ ] Container format decision (zip vs tar+zstd vs CBOR stream)
- [ ] Manifest schema (RO-Crate profile), content-addressed assets and outputs
- [ ] `pack` / `unpack` / `verify` / `sign` (**M4**)

### 4 · AI pipelines · `md2-repomix`, `md2-llms-txt`, `md2-cli`, `md2-mcp`

- [ ] `md2` output style in repomix: one `md2:context` chunk per file with `src`, `hash`, `tokens`
- [ ] `md2-cli` stages: `ingest`, `cat`, `select`, `rank`, `redact`, `budget`, `pack`, `render`, `verify` (**M2**)
- [ ] LLM views: Markdown, XML-tagged, JSON; `llms.txt` view
- [ ] `md2-mcp`: chunks and bundles as MCP resources
- [ ] Pipeline stages as WASM plugins (Extism) with declared capabilities

### 5 · Security · all repos

- [x] Threat model and capability ladder ([SECURITY.md](SECURITY.md))
- [x] Execution gate design G1–G7 and taint rules ([SECURITY.md §2](SECURITY.md#2-execution-gate-code-must-pass-restrictions-before-it-runs))
- [ ] Trust & taint attributes in the spec (**M1**)
- [ ] **Prompt-injection corpus**: hostile documents (hidden Unicode, fake instructions, exfiltration links, poisoned code suggestions) run in CI against every stage (**M1 → ongoing**)
- [ ] L1 renderer hardening: Mermaid strict, `vega-interpreter`, SVG sanitiser
- [ ] `md2-gate`: capability policy, Python AST profile, hash-bound review signatures (**M5**)
- [x] Experiment: hermetic browser cell from existing primitives, verified in Chromium ([experiment](experiments/browser-sandbox/))
- [ ] Repeat the probe in Firefox and Safari; add Pyodide with packages from `.md2z`
- [ ] L3 Pyodide sandbox in the hermetic cell, network off, hard limits, deterministic mode (**M5**)
- [ ] Draft a WICG proposal for a native "hermetic worker"
- [ ] Red-team exercise: poisoned context → AI-written code → must stay in L3 without network (**M5**)
- [ ] External security audit (**M6**)

### 6 · Ecosystem

- [ ] `remark-md2` + VS Code preview (annotation highlighting, trust/ID hovers, taint badges)
- [ ] Upstream PRs to Stencila, markdown-rs, repomix and llms-txt where generally useful
- [ ] Outreach: MyST, Quarto, Obsidian, AGENTS.md communities

```mermaid
gantt
    title MD² roadmap (indicative)
    dateFormat YYYY-MM-DD
    axisFormat %b %y
    section Spec
    Phase 0 research            :active, s0, 2026-12-01, 2027-01-31
    Spec v0.1 + conformance     :s1, 2027-02-01, 2027-04-30
    mdformat-md2                :s2, 2027-05-01, 2027-06-30
    Spec v0.9 to 1.0 RC         :s3, 2027-10-01, 2027-12-31
    section Parser & model
    Parser annotations          :p1, 2027-02-01, 2027-03-31
    codec-md2 round-trip        :p2, 2027-04-01, 2027-07-31
    section Package
    md2z manifest + assets      :k1, 2027-06-01, 2027-08-31
    verify + sign               :k2, 2027-09-01, 2027-10-15
    section AI pipelines
    repomix md2 style           :a1, 2027-02-01, 2027-03-31
    md2 CLI stages              :a2, 2027-04-01, 2027-06-30
    LLM views, llms.txt, MCP    :a3, 2027-07-01, 2027-09-30
    WASM stage plugins          :a4, 2027-10-01, 2027-11-30
    section Security
    Threat model                :done, x0, 2026-12-01, 2027-01-31
    Trust + taint spec          :x1, 2027-02-01, 2027-03-31
    Injection corpus in CI      :x2, 2027-04-01, 2027-05-31
    Execution gate G1-G7        :crit, x3, 2027-06-01, 2027-08-31
    L3 Pyodide sandbox          :crit, x4, 2027-09-01, 2027-10-31
    External audit              :crit, x5, 2027-11-01, 2027-12-31
    section Milestones
    M1 Spec v0.1                :milestone, 2027-04-30, 0d
    M2 AI pipeline demo         :milestone, 2027-06-30, 0d
    M3 Lossless round-trip      :milestone, 2027-07-31, 0d
    M4 md2z package             :milestone, 2027-10-15, 0d
    M5 Execution gate           :milestone, 2027-10-31, 0d
    M6 v1.0 RC                  :milestone, 2027-12-31, 0d
```

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| markdown-rs upstream is slow (last push April 2025) | Parser fixes stall | We own the fork; comrak is the fallback ([FORKS.md](FORKS.md#3-candidates-possible-future-forks)) |
| Two formatters (Rust encoder + mdformat) drift | Non-canonical files, diff noise | Both must pass one conformance suite in CI |
| Stencila changes its schema or codecs | Merge conflicts, breakage | Work in new crates; `main` syncs upstream weekly |
| Prompt-injection techniques evolve | Gate bypass | Corpus grows continuously; the sandbox is the boundary, not detection |
| Review fatigue around G5 | Rubber-stamp approvals | Hash-bound approvals; tainted code capped at L3 even when approved |
| Scope creep | Nothing ships | Milestones are vertical slices; M2 ships an AI pipeline before the full model |
