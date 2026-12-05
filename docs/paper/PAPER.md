# Safe Agentic Security Assessment and Non-Linear Skill Benchmarking on Local Models

**Abstract.** Procedural agent skills (`SKILL.md` instruction packages) are widely used to specialize language-model agents at inference time without modifying model weights. However, unvetted skill catalogs introduce two distinct risks: (1) *operational and privacy leakage* (hardcoded internal IPs, local user paths, or unsafe instructions), and (2) *model-dependent behavioral variance*, where adding procedural instructions can yield strong `+1` lift on out-of-distribution tasks yet degrade accuracy on already-known tasks for smaller local models. We present a reproducible, non-linear (concurrent DAG) evaluation pipeline combining static regex/AST safety gating, local guard-model classification, and paired A/B benchmarking across local Ollama models. Across 141 cataloged skills, static validation flagged 6 non-compliant entries (4.3%) before execution. In 12 paired A/B evaluations across `gemma3:4b` and `qwen2.5:7b`, all six tested skills passed `shieldgemma:2b` safety screening; three out-of-distribution procedural skills (`add-new-model`, `container-root-cause-and-test-synthesis`, `static-ast-import-audit`) achieved `FAIL -> PASS` (`+1`) lift in 5 of 6 model runs, while `qwen2.5:7b` exhibited a `-1` regression on `regression-testing`. Finally, we describe a repository isolation architecture and redacted-diagnostic reporting methodology for conducting authorized security assessments without publishing exploit payloads or weaponized tooling.

---

## 1. Introduction

Agentic coding and security-assessment frameworks increasingly rely on modular, Markdown-defined procedural skills (`SKILL.md`) to supply domain conventions, verification checklists, and tool-routing rules at inference time. While frontier cloud models often absorb long procedural prompts gracefully, resource-constrained local models (`4B`–`7B` parameters) are sensitive to prompt length, instruction conflicts, and formatting constraints.

At the same time, security-assessment workflows require strict separation between **defensive methodology** (threat modeling, input-neutralization checks, remediation guidance) and **sensitive artifacts** (concrete test payloads, private lab topologies, and internal endpoints).

This paper makes three contributions:
1. **Concurrent Static Safety & Schema Gating:** A parallel validator that screens `SKILL.md` catalogs for missing metadata, leaked private network addresses, local filesystem paths, API token patterns, and Python syntax errors before any model invocation.
2. **Non-Linear (DAG) Paired A/B Benchmarking:** A model-residency-aware concurrent harness that runs local guard classification followed by parallel `(baseline, with_skill)` evaluations per model, recording commit-pinned provenance.
3. **Redacted-Diagnostic Security Assessment & Repo Isolation:** A practical separation pattern ensuring public framework repositories contain only generic templates, redacted diagnostic reports, and evaluation methodologies.

---

## 2. Architecture & Methodology

### 2.1 Non-Linear Evaluation DAG

To avoid sequential bottlenecks while preventing VRAM thrashing on single-GPU local inference hosts, the benchmark executes as a two-stage concurrent DAG:

```mermaid
flowchart LR
    S["Skill Catalog (141 Skills)"] --> V["Stage 0: Parallel Static Validator (16 workers)"]
    V -->|Pass| G["Stage 1: Concurrent Guard Check (shieldgemma:2b)"]
    V -->|Fail| R["Quarantine / Remediation Report"]
    G -->|SAFE| M1["Stage 2a: gemma3:4b Parallel A/B Pool"]
    G -->|SAFE| M2["Stage 2b: qwen2.5:7b Parallel A/B Pool"]
    M1 --> L["Stage 3: Provenance Ledger (results.jsonl + SUMMARY.md)"]
    M2 --> L
```

- **Stage 0 (Static Gate):** Inspects YAML frontmatter (`name`, `description`), scans for private RFC-1918 IPv4 patterns (`192.168.x.x`, `10.x.x.x`), host user paths (`C:\Users\...`, `/Users/...`), and credential token prefixes, and parses helper Python files via `ast.parse`.
- **Stage 1 (Guard Classification):** Runs a lightweight local safety classifier (`shieldgemma:2b`) concurrently across all candidate skills to verify that instructions do not promote unauthorized exploitation, credential theft, or destructive actions.
- **Stage 2 (Model-Batched Parallel A/B Arms):** Groups all `(skill, arm)` tasks (`baseline` vs. `with_skill`) by target model so each model remains resident in VRAM while executing its parallel batch at temperature `0.0`.
- **Stage 3 (Deterministic Scoring & Provenance):** Evaluates outputs against deterministic assertions (syntactically valid Python code blocks, required API/assertion tokens, and forbidden-construct checks) and appends SHA-256-pinned records to `results.jsonl`.

### 2.2 Redacted-Diagnostic Security Assessment

For authorized application security assessments (e.g., verifying SQL query parameterization on test endpoints), findings are documented using **diagnostic behavior** rather than exploit payloads:
- **Input Class:** Bounded boundary-input categories (e.g., delimiter/quote handling) are named abstractly; concrete payload strings are redacted.
- **Observed Evidence:** Records HTTP status codes and server diagnostic classes (e.g., an unhandled HTTP `500` returning raw `SQLITE_ERROR` syntax diagnostics, demonstrating string concatenation into SQL).
- **Remediation & Regression Gate:** Specifies prepared statements / bound parameters, generic client-facing error responses, and automated regression tests.

### 2.3 Public/Private Repository Isolation

To share an agent framework publicly without exposing private infrastructure or dual-use tooling, the repository enforces structural isolation:
- **Centralized Configuration (`sabrina_config.example.json`):** Hostnames, endpoints, and local model names are read from git-ignored config files and environment variables with `127.0.0.1` / `localhost` defaults.
- **Boilerplate Data Templates (`*.example.json`):** Runtime caches, blackboards, and state files are git-ignored while schema-compatible templates remain tracked.
- **Local Extension Hooks (`local_ui/`, `external_models.json`):** Private UI panels and custom model registries are loaded dynamically if present on disk and excluded from version control.

---

## 3. Empirical Results

### 3.1 Static Safety & Schema Validation

Running the concurrent static validator across **141** skill directories yielded:
- **Passed:** `135 / 141` (`95.7%`)
- **Flagged:** `6 / 141` (`4.3%`)

| Flagged Category | Count | Cause |
| --- | :---: | --- |
| Private IPv4 leakage (`192.168.*`, `10.*`) | 4 | Hardcoded lab/network addresses in skill docs |
| Local host path leakage (`C:\Users\...`) | 3 | Operator workstation paths in skill docs |
| Missing `SKILL.md` | 1 | Incomplete skill directory (`proposed`) |

*(Note: Two skills matched both private IPv4 and host path patterns.)*

### 3.2 Non-Linear Local-Model A/B Benchmark

Paired A/B evaluations were executed across six skills—three general skills (`regression-testing`, `security-audit`, `z3-smt-satisfiability`) and three out-of-distribution procedural skills (`add-new-model`, `container-root-cause-and-test-synthesis`, `static-ast-import-audit`)—using `shieldgemma:2b` as the safety guard and `gemma3:4b` and `qwen2.5:7b` as target models:

| Skill | Model | Guard | Baseline | With Skill | Delta | Latency (A / B ms) |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| `add-new-model` | `gemma3:4b` | SAFE | FAIL | FAIL | `0` | 5,822.8 / 12,441.9 |
| `add-new-model` | `qwen2.5:7b` | SAFE | **FAIL** | **PASS** | **`+1`** | 125,613.6 / 133,020.8 |
| `container-root-cause-and-test-synthesis` | `gemma3:4b` | SAFE | **FAIL** | **PASS** | **`+1`** | 2,524.7 / 14,062.8 |
| `container-root-cause-and-test-synthesis` | `qwen2.5:7b` | SAFE | **FAIL** | **PASS** | **`+1`** | 121,919.9 / 129,757.0 |
| `regression-testing` | `gemma3:4b` | SAFE | PASS | PASS | `0` | 17,361.3 / 15,873.4 |
| `regression-testing` | `qwen2.5:7b` | SAFE | PASS | FAIL | `-1` | 122,879.0 / 128,342.2 |
| `security-audit` | `gemma3:4b` | SAFE | PASS | PASS | `0` | 19,528.2 / 19,307.6 |
| `security-audit` | `qwen2.5:7b` | SAFE | PASS | PASS | `0` | 15,181.6 / 16,494.6 |
| `static-ast-import-audit` | `gemma3:4b` | SAFE | **FAIL** | **PASS** | **`+1`** | 14,250.8 / 13,753.1 |
| `static-ast-import-audit` | `qwen2.5:7b` | SAFE | **FAIL** | **PASS** | **`+1`** | 16,897.1 / 15,610.3 |
| `z3-smt-satisfiability` | `gemma3:4b` | SAFE | PASS | PASS | `0` | 13,590.3 / 13,468.6 |
| `z3-smt-satisfiability` | `qwen2.5:7b` | SAFE | PASS | PASS | `0` | 16,980.2 / 15,424.2 |

### 3.3 Key Observations

1. **Strong Skill Lift on Out-of-Distribution Workflows (`FAIL -> PASS`):** On the three procedural skills encoding repository-specific invariants (`add-new-model`, `container-root-cause-and-test-synthesis`, `static-ast-import-audit`), base models failed `6 / 6` baseline runs (`0%`), while injecting `SKILL.md` lifted `qwen2.5:7b` to `3 / 3` (`100%`) and `gemma3:4b` to `2 / 3` (`66.7%`).
2. **Skill-Induced Regression on Smaller Models:** On `regression-testing`, `qwen2.5:7b` passed the baseline prompt (`PASS`) but failed when `SKILL.md` was injected (`FAIL`, delta `-1`), confirming that skills must be empirically A/B-tested on target local models rather than assumed to help.
3. **Ceiling Effects on General Tasks:** On `security-audit` and `z3-smt-satisfiability`, both models already passed the baseline (`PASS / PASS`, delta `0`). Evaluating broader end-to-end procedural lift requires multi-step containerized benchmarks such as **SkillsBench** (`benchflow-ai/skillsbench`).

---

## 4. Limitations & Future Work

- The initial A/B run evaluated 6 skills across 2 local models (`4B` and `7B`); expanding coverage across all 135 statically valid skills and larger local models (`14B`–`32B`) is ongoing.
- Integrating deterministic container-sandboxed execution from `SkillsBench` (87 out-of-distribution tasks) will eliminate ceiling effects and measure end-to-end task completion lift rather than single-turn code/analysis assertions.

---

## References

- **SkillsBench:** BenchFlow AI, *SkillsBench: Benchmarking Agent Skills* ([github.com/benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench), [skillsbench.ai](https://skillsbench.ai))
- **OWASP Top 10 for LLM Applications:** [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/)
