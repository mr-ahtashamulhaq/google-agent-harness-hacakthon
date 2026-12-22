# PLE harness research and development plan

**Date:** 2026-12-22

**Status:** Research and proposed experiments. No harness has been implemented or evaluated locally yet.

## 1. Decision and research objective

Build on Google's open-source Pi competition adapter, pinned to Pi 1.1.0. Keep Pi's model integration and tool-calling runtime, and develop a PLE-specific extension and supervisor that turn project requirements into verifiable engineering deliverables.

The research question is whether structured requirements, grounded evidence, deterministic verification and selective repair can raise engineering scores at a comparable inference cost. Every proposed improvement must be evaluated against the same model and the previous accepted harness version.

The plan prioritizes instrumentation, evidence ingestion, verification and context management. Add more orchestration only if measured failures justify it.

Development model candidate: Gemini 4 Hydrogen. Alternative screening model: Gemini 3.8 Flash. Final sponsored-model candidates: Gemini 4 Neon and Hydrogen, subject to the current supported model list and measured score/cost trade-offs.

## 2. Why PLE is difficult

### 2.1 Published evidence

| Finding | Consequence for our harness |
|---|---|
| 23.2% of runs in the original study received zero. Among those zero-score runs, 70.4% produced rejected files, 25.3% lacked a gradable deliverable and 4.3% ended with time or agent errors. | Improving file production alone leaves the largest source of failures unresolved. Prioritize correct engineering outputs and completion checks together. |
| Claude Opus 5.5 with Claude Code met 91% of constraints on average, yet only 41.3% of co-authored deliverable items passed every hard constraint. | Track and check each applicable requirement independently. A plausible final design can still lose much of its available score. |
| The original study found an average task-level score range of 15.4 percentage points across three runs for its strongest model. | Repeat promising experiments and retain per-task results. One lucky run is weak evidence. |

Source: [PLE paper, Sections 5.2 and 5.3](https://arxiv.org/html/2610.30537v2#S5).

Google and Mercor constructed 44 expert-authored and 41 co-authored tasks. A case contains around 61 project files on average, and may require work across drawings, spreadsheets, correspondence, specifications and local applications. The original benchmark was deliberately constructed to challenge agents on full assignments involving physical feasibility. [Google's benchmark announcement](https://cloud.google.com/blog/products/ai-machine-learning/introducing-physical-engineerings-last-exam-for-agents).

### 2.2 Understand the scoring mechanism

For the standard co-authored design scoring formula in the paper, the objective component carries 60% of the per-item score and becomes zero when any hard requirement fails. The remaining 40% rewards the fraction of satisfied requirements. Some specialized geometry tasks have separate scoring rules, including zero for certain routing failures. Expert-authored work uses weighted rubric criteria. [PLE paper, Section 3.2 and Section 5.1](https://arxiv.org/html/2610.30537v2#S3.SS2).

Illustrative calculation (invented values for explanation): with 90% compliance and an objective quality of 0.8, a feasible design scores 0.84. If a hard check fails, the same compliance fraction yields 0.36. This explains the potential value of finding and fixing a single overlooked hard requirement.

There are two different costs to control:

- Engineering design cost or another physical objective specified in the task, such as material cost or route length. First find a compliant solution, then improve its objective while maintaining compliance.
- Model inference cost across the run. Track spending separately from engineering design cost so that extra reasoning is used where it raises the score.

The local agent receives the problem and environment. The official grader operates separately after the run. The harness must derive its own checks from the task, supplied references and general engineering principles. [Official evaluation guide](https://github.com/google-research/ple/blob/main/eval/README.md#how-grading-works).

### 2.3 Where our selected model and harness have room to improve

Official leaderboard snapshot (29 public tasks and 56 hidden tasks, three runs per configuration):

| Configuration | Public score | Hidden score | Public cost/task |
|---|---:|---:|---:|
| Pi + Gemini 4 Hydrogen | 0.502 | 0.388 | $3.82 |
| Hermes + Gemini 4 Hydrogen | 0.502 | 0.437 | $7.56 |
| OpenCode + Gemini 4 Hydrogen | 0.501 | 0.406 | $3.64 |
| Pi + Gemini 4 Neon | 0.563 | 0.484 | ~$8.78 |
| Hermes + Gemini 4 Neon | 0.599 | 0.525 | $13.01 |

These are published benchmark runs, with inference cost estimated at list prices. They are reference points for the research, not reproduced results for our repository. [Public leaderboard](https://ple-bench.com/leaderboard?set=dev) · [Hidden leaderboard](https://ple-bench.com/leaderboard).

Pi + Hydrogen's public scores by discipline are 0.270 structural, 0.665 civil, 0.553 electrical and 0.361 mechanical. These figures make structural calculation and mechanical workflows attractive early research areas. Electrical and mechanical together account for 41 of the 56 hidden tasks, so later evaluation must cover both thoroughly. [Public leaderboard, discipline breakdown](https://ple-bench.com/leaderboard?set=dev) · [Task distribution](https://ple-bench.com/tasks).

### 2.4 Understand the failure mechanisms before implementing

The paper quantifies failure outcomes but does not publish a per-failure causal breakdown for our specific Pi + Hydrogen configuration. The table below therefore identifies mechanisms to investigate. The evidence establishes their relevance to the task design. The proposed changes remain hypotheses until we reproduce failures and conduct controlled comparisons.

| Potential root cause | Evidence or engineering mechanism | How we will diagnose it | Proposed response |
|---|---|---|---|
| Incorrect or incomplete source grounding | Project information is distributed among files and conflicting revisions. | Compare a value in the output with the actual authoritative sheet, cell or clause. Identify missing or contradictory inputs. | File inventory, cross-document search, source references, revision reconciliation. |
| Hard constraints missed or misapplied | Published results show a large gap between satisfying individual checks and satisfying all required checks. | Inspect a failed design and reconstruct the missing check or incorrectly applied condition. | Structured constraint register, independent numerical and geometry checks, targeted repair. |
| Engineering calculation errors | Many tasks require applying interacting physical and regulatory limits. | Independently reproduce the disputed result with explicit quantities and units; isolate formula, assumption, input or logic errors. | Calculation scripts, units and invariants, alternative methods, feasibility-first search. |
| Geometry interpretation or routing errors | MEP/site problems depend on coordinate systems, elevations, obstacles, connectivity and clearance. | Inspect coordinates, dimensions, transforms, service coverage and geometry intersections. | Native CAD/BIM inspection, structured spatial data, collision/clearance checks and bounded route search. |
| Missing work products or wrong file format | A measurable share of zero-score runs lacks gradeable output. | Record whether the requested files exist at the correct destinations, open correctly and contain required sections or rows. | Acceptance checklist, valid early output, final artifact inspection. |
| Weak planning or premature completion | Multi-artifact and multi-step work can leave dependent steps unfinished. | Compare declared output requirements with actions and generated artifacts. | Task decomposition, milestone tracking and completion gates. |
| Context overload or lost evidence | Long documents and tool outputs accumulate. Context research documents degraded recall and reasoning as context grows. | Measure context length, compactions, repeated reads, unresolved evidence and contradictions introduced after compaction. | Bounded retrieval, structured working state, source-aware compaction and fresh handoffs when required. |
| Tool and runtime failures | Project applications may be available through MCP. Long calls, truncation, proxy errors and agent limits can interrupt work. | Count tool errors, timeouts, retries, repeated commands and termination reasons. | Reuse Pi's reliability mechanisms, improve error classification, deadline awareness and recovery. |
| Feasible solutions remain expensive or inefficient | A compliant baseline can receive limited objective credit under the PLE design formula. | Evaluate objective values of the agent's feasible candidates using the input costs and constraints. | Preserve a verified incumbent and use constrained candidate search to improve it. |

Evidence: [PLE data curation](https://arxiv.org/html/2610.30537v2#S3), [Google's evaluation protocol](https://github.com/google-research/ple/blob/main/docs/protocol.md), [Chroma context-rot experiments](https://www.trychroma.com/research/context-rot). Context degradation and planning failures are research hypotheses for PLE, with no published estimate of their share of Pi failures.

### 2.5 Concrete task archetypes

| Archetype | Public example | General capability to develop |
|---|---|---|
| Mechanical spatial design | MEP coordination in equipment halls | Reconcile plan coordinates and elevations, verify each required connection, detect forbidden overlaps and clearance violations, minimize routing length on feasible candidates. |
| Structural calculation | Wind and seismic diaphragm shear, roof deck design | Extract loads and design limits, preserve units and load cases, independently check equilibrium and capacities, package calculations and schedule. |
| Electrical design | Medium-voltage conveyance and low-voltage cable sizing | Reconcile equipment and circuit schedules, evaluate all relevant electrical sizing constraints and discrete catalog choices, validate costs and spreadsheet totals. |
| Civil engineering design | Foundation strategy, site IFC model | Reconcile geotechnical or planning restrictions, check design assumptions and site geometry, document selected alternatives. |
| Cross-document technical review | Engineer's estimate, fire-test memo, utility responses | Find the governing revision, reconcile quantities and correspondence, substantiate conclusions, satisfy the requested document and local application state. |

Each example is drawn from the published task list. The checks above are generic research directions and do not assert individual task requirements or grader thresholds. [PLE task descriptions](https://ple-bench.com/tasks) · [Public task manifest](https://github.com/google-research/ple/blob/main/eval/dev_set.yaml).

## 3. What Pi and Google's adapter already implement

### 3.1 Inspected code

The competition starter under `sample_submissions/pi-opus` installs `@earendil-works/pi-coding-agent` version `1.1.0`. Its main files are:

| File | Current responsibilities | Planned use |
|---|---|---|
| `serve.py` | Thin WebSocket entry point calling `taskbridge.run(harness.solve)`. | Reuse as the protocol entry point. |
| `harness.py` | Creates an isolated scratch directory per task, configures providers and MCP servers, launches Pi in headless JSON mode and forwards usage. Uses a short engineering prompt and deadline cutoff, with a fallback final message. | Extend task initialization, run state, metrics, stopping and bounded remediation. |
| `task-tools.ts` | Replaces Pi's read, write, edit and bash operations with task-container relay calls. Supports image reads and reports truncated results. | Reuse remote execution. Add engineering interfaces and lifecycle hooks through an explicit extension. |
| `taskbridge.py` | Implements the competition connection, tool operations, relay, timing and cancellation. | Reuse the official protocol layer. |
| `submission.yaml`, `package.json`, lockfile and requirements | Model configuration and reproducible installation. | Pin dependencies, declare model and approved feature flags. |

Source inspection: [baseline entry point](https://github.com/google-research/ple/blob/main/sample_submissions/pi-opus/serve.py), [Python adapter](https://github.com/google-research/ple/blob/main/sample_submissions/pi-opus/harness.py), [tool extension](https://github.com/google-research/ple/blob/main/sample_submissions/pi-opus/task-tools.ts), [dependency pin](https://github.com/google-research/ple/blob/main/sample_submissions/pi-opus/package.json) and [starter documentation](https://github.com/google-research/ple/blob/main/sample_submissions/pi-opus/README.md).

The adapter sets up Pi's standard agent runtime with its native Gemini or Claude connection where available. It sets retry and cache behavior, bridges task MCP services, disables ordinary persistent sessions and project resource discovery, and returns the latest assistant message. The source does not show a PLE-specific evidence inventory, constraint tracker, independent engineering checker, score-aware optimization or final artifact audit. These are our primary extension points. The paper's earlier Pi integration differs from the current adapter, so verify the actual pinned version during implementation.

### 3.2 Harness component audit

| Component | Existing capability | Proposed PLE-specific extension |
|---|---|---|
| Agent loop | Pi's standard tool-calling loop, stream events, retries and automatic compaction. | Explicit milestone state, detect no-progress loops, bounded repair and a completion decision based on required artifacts. |
| Instructions/skills | Pi supports custom prompts, context files and skills. The starter disables auto-discovery and appends a short task-specific instruction. | Add a concise engineering policy, explicit bundled skills and output contracts. Use task instructions as the authoritative scope. |
| Context management | Automatic compaction, session/context APIs, tool output truncation and temporary offloading. | Preserve live requirements and evidence during compaction. Retrieve relevant sections, reduce duplicate output, monitor tool results and budget. |
| Memory | Pi supports session history. The PLE starter runs in scratch with `--no-session`. | Maintain ephemeral working state for the current task. Develop reusable rules and tools between experiments using sanitized lessons. |
| Ingestion | File/binary-image read support, bash, task MCP; general navigation via tools. | Format-aware inventory, provenance-linked PDF, spreadsheet, CAD and application retrieval. |
| Tools | Shell and file primitives through the relay, per-task MCP configuration. Pi docs expose custom tools and MCP discovery. | Compact tool queries for engineering data, calculations, format validation and geometry. Probe existing task libraries before adding dependencies. |
| Planning | The model may plan within its existing session. | Persist a testable acceptance checklist and dependencies, then update status from evidence. |
| Orchestration | Single headless Pi run per task. | First improve the same session. Later test separate reviewer or planner calls with bounded handoffs and one declared model. |
| Verification | Baseline prompt requests a check, with no domain-specific deterministic check layer in the adapter. | File gates, source-backed hard-constraint register, independent calculations and geometry checks. |
| Guardrails | Evaluator isolation and restricted networking, Pi offline mode, disabled untrusted project discovery. | Keep tool access inside the relay, protect input files, classify document content as evidence and sanitize diagnostics. |
| Error recovery | Retry configuration, task deadline and subprocess cancellation. | Checkpoint valid artifacts, classify failures, recover idempotently and reserve finishing time. |
| Output | Tools write outputs and the wrapper forwards the final model response. | Verify actual files, paths, archive contents and consistency. Save an initial valid deliverable early. |
| Observability/cost | Pi JSON events, token usage reporting, basic tool-start and retry/compaction logs. | Structured metrics for success, timing, context, failures, output audit, repair and provider usage. |
| Evaluation | Google's official kit, public grader and artifacts validation. | Fixed subsets, repeated controlled runs, failure classification, ablations and progressively expanded regression tests. |

Pi extension, SDK, compaction, skills, command-line and MCP documentation describe the capabilities available for integration. Confirm exact hook signatures and tool-discovery features against the pinned 1.1.0 package before coding. [Extensions](https://docs.earendil.com/pi/latest/extensions) · [JSON events](https://docs.earendil.com/pi/latest/json) · [Compaction](https://docs.earendil.com/pi/latest/compaction) · [Skills](https://docs.earendil.com/pi/latest/skills) · [MCP](https://docs.earendil.com/pi/latest/mcp) · [CLI](https://docs.earendil.com/pi/latest/cli).

## 4. Research-backed design choices

| Research | Applicable design choice |
|---|---|
| Anthropic's long-running agent experiments use explicit requirements, checkpoints and incremental verification to maintain progress across contexts. | Introduce durable, task-local requirements and progress records. [Research](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) |
| Anthropic's later planner/generator/evaluator workflow evaluates implementation against an explicit contract. | Test a fresh reviewer with a compact contract and real artifacts once the single-agent version is measured. [Research](https://www.anthropic.com/research/harness-design-long-running-apps) |
| Context-engineering work advocates selective retrieval and structured memory. Chroma measures performance deterioration over longer contexts. | Prefer scoped searches and evidence references to indiscriminate context loading. Preserve important state through compaction. [Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [Chroma](https://www.trychroma.com/research/context-rot) |
| Tool search and programmatic calls can reduce the context overhead of extensive catalogs and intermediate results. | Use Pi's existing capabilities where supported. Otherwise provide a stable, compact discovery interface through the PLE MCP bridge. [Anthropic](https://www.anthropic.com/research/advanced-tool-use) |
| Research on unsupervised self-correction found limitations when models critique reasoning without new evidence. | Feed concrete contradictions, recalculations and failed local validators into repair rounds. Evaluate an independent reviewer as an additional capability. [Huang et al.](https://arxiv.org/abs/2310.01798) |
| Harness engineering literature advocates codifying observed failure modes and using regression checks. | Turn repeatable errors into reusable tests. Measure every new subsystem and remove ineffective changes. [Addy Osmani](https://addyosmani.com/blog/agent-harness-engineering/) · [Reading index](https://github.com/ai-boost/awesome-harness-engineering) |

The organizers also supply a `plan-verify` sample with separate planner, worker and reviewer conversations, and `custom-openai` offers tool discovery and deadline-aware recovery. Both are useful implementation references. Their existence does not establish an improvement over our Pi baseline. [Official sample overview](https://github.com/google-research/ple/blob/main/sample_submissions/README.md) · [plan-verify](https://github.com/google-research/ple/blob/main/sample_submissions/plan-verify/README.md) · [custom-openai](https://github.com/google-research/ple/blob/main/sample_submissions/custom-openai/README.md).

### Participant research

- The public PE-VeriFlow entry describes staged requirement checking, independent calculation and a deterministic artifact auditor built around Pi. It provides a useful comparison for our intended verification experiments. Its competitive effectiveness has not been independently established in the materials available to us. [Participant repository](https://github.com/RobinaMirbahar/ple-veriflow-harness).
- Kaggle's discussion page did not expose readable posts to the web research tool. We have no verified participant trajectory reports or discussion-based success claims yet. Review any discussions the participant shares later and identify whether they supply evidence, a reproducible method or only a proposal. [Discussion page](https://www.kaggle.com/competitions/physical-engineerings-last-exam/discussion).

## 5. Proposed architecture

```mermaid
flowchart TD
    A[PLE task instruction and task workspace] --> B[Pi adapter and task initialization]
    B --> C[Task requirements and evidence index]
    C --> D[Pi agent loop]
    D <--> E[Taskbridge: files, shell and MCP]
    D <--> F[Engineering tools and local checks]
    D --> G[Initial deliverables]
    G --> H[Artifact and engineering verification]
    H -->|Actionable failure| I[Targeted repair]
    I --> D
    H -->|Feasible design with optimization objective| J[Bounded candidate search]
    J --> H
    H -->|Ready or wrap-up reserve reached| K[Finalize verified outputs and summary]
```

Use one Pi session as the default executor. Its supervisor tracks the state of the task and the remaining time. Hooks and tools run deterministic checks. A later optional reviewer starts with concise evidence and output requirements, then passes specific issues to the same executor.

### Proposed runtime files and responsibilities

These paths are a design for implementation after approval. They do not exist yet, with the exception of existing repository documentation.

| Path | Responsibility |
|---|---|
| `serve.py`, `taskbridge.py`, `harness.py`, `task-tools.ts` | Adapt the official starter. Keep the thin entry and relay. Add initialization, supervision and event handling to the adapter. |
| `extensions/engineering.ts` | Pi lifecycle hooks, task-specific tools, retrieval interfaces, progress and completion notifications. |
| `prompts/engineering.md`, `skills/` | Small shared policy and optional domain-specific playbooks loaded explicitly through trusted paths. |
| `engineering/` | Small independent Python helpers for extraction, unit checks, numerical evaluation, file validation and optional geometry. Add files only as needed. |
| `tests/` | Synthetic regression fixtures and protocol/unit checks that do not need paid model calls. |
| `submission.yaml`, pinned dependencies | Versioned model and configuration with individual experimental toggles. |
| Local evaluation run directory outside the entry | Official runner results, diagnostics and comparison summaries. |

Keep working state per task, in transient memory or task-local scratch. Keep the entry's installation read-only at runtime. Ensure temporary state and intermediate files are outside the requested output directories where supported.

### Runtime state contract

The first implementable version can use a small JSON state object maintained by an extension or supervisor. Add complexity only when useful.

| State | Fields |
|---|---|
| Deliverables | Requested path, required format, required sections/rows/entities, source instruction, completion status, revision/checkpoint. |
| Evidence | Identifier, source path or MCP record, page/sheet/cell/entity, revision, value, unit, confidence and any conflict. |
| Requirements | Identifier, plain-language requirement, source evidence, scope/load case, comparator/limit, unit, hard/soft/unknown classification, applicable check and status. |
| Calculations | Inputs with evidence IDs, units, governing method/assumptions, result, independent check and output location. |
| Verification | Check name, requirement ID, observed value/status, actionable discrepancy, severity and affected artifacts. |
| Progress | Current milestone, remaining work, last successful checkpoint, attempts and deadline. |

`pass`, `fail`, `unknown` and `not_applicable` must carry distinct meanings. A missing source, unsupported check or unresolved contradiction is `unknown`. A passing check requires actual evidence. For a rubric task, the checklist may contain narrative requirements that need human-like review, while numerical checks remain deterministic whenever applicable.

## 6. Implementation and experiment sequence

Each milestone is an independently testable change. A small first-stage set must be established and improved before increasing the number of benchmark tasks. Details and outcomes go into `story.md`.

### V0 — Freeze the official Pi baseline

**Goal:** establish a reproducible comparison under our actual model quota, kit and hardware.

- Copy the official Pi adapter into the standalone entry when implementation is authorized. Pin the upstream Git commit, the existing Node lockfile, Python requirements, model identifier and reasoning level. Keep upstream licensing and attribution.
- Verify the adapter can connect to the declared model and task MCP. Check the model catalog's effective context limit, maximum output, reasoning support and image capability, since unknown-model defaults may be restrictive. Record the actual provider path and reported settings.
- Run `kit check` and the first selected dev tasks in section 8. Record scores, errors, file status, time and model usage at the baseline configuration. Use one trial for a cheap initial check, repeat before claiming reliable improvement.
- For the first baseline, preserve the default prompt and agent behavior. Instrumentation is the only intentional modification in V1.

**Success:** the baseline starts, writes smoke outputs through the task relay and exits cleanly. We obtain credible measurements of at least the initial task subset.

### V1 — Instrumentation and failure analysis

**Hypothesis:** we can identify repeated failure mechanisms using existing Pi and kit events, avoiding expensive speculative changes.

- Extend `Run.on_event` or a Pi extension to capture model call counts, billed token categories, cache reads/writes, tool latency, error category, repeated action count, compaction events, remaining time, final exit status and whether output validation succeeded. Include any compaction/reviewer model usage that is currently omitted. Verify provider-specific usage semantics before computing cost.
- Record numeric/boolean summaries, opaque ephemeral IDs and error types. Avoid raw command arguments, model responses, input file content and secrets in harness telemetry. Use official local-dev verifier results and permitted private artifact inspection for analysis. Never log or retain hidden task content.
- Tag a failed run by observed symptoms and root cause. Allow multiple contributing causes and mark ambiguous attribution as unknown. Suggested tags: `SOURCE_MISSING`, `REVISION_CONFLICT`, `UNITS`, `METHOD`, `HARD_CONSTRAINT`, `GEOMETRY`, `OBJECTIVE`, `MISSING_OUTPUT`, `FORMAT`, `MCP_STATE`, `CONTEXT_LOSS`, `NO_PROGRESS`, `MODEL_API`, `DEADLINE` and `INFRASTRUCTURE`.
- Evaluate read/write/exec/HTTP result codes, stderr classification and error recovery using synthetic tests before spending real task tokens.

**Experiment:** compare instrumentation-enabled and baseline configurations on identical tasks. Confirm unchanged functional behavior and acceptable overhead. Produce a per-task incident summary with concrete observed causes before selecting engineering changes.

### V2 — Task ingestion and provenance

**Hypothesis:** selective evidence extraction and revision reconciliation reduce wrong design inputs and repeated document inspection.

1. Initialize a lightweight file manifest and discover declared MCP applications. Collect path, extension, size and useful header metadata. Exclude temporary scratch and generated outputs from source searches.
2. Add scoped search, pagination and selective document reading. Search exact titles, sheet IDs, equipment IDs, standard clauses, revision markers and relevant engineering terms. Build a small lexical index where necessary, preferably using existing `grep`/SQLite FTS or BM25. Use path, document type and revision as retrieval filters.
3. Extract evidence with stable locations. Keep authoritative references linked to each derived value, including unit and source revision. Flag amendments, duplicate conflicting values, missing inputs and unsupported assumptions.
4. Load compact summaries and relevant rows/pages as needed. Route image-heavy drawings to rendering and cropping tools, preserve orientation and scale, and provide text evidence alongside image regions.
5. For MCP-based tasks, inspect available local application resources/tools and preserve the required document/application identifiers. Use the existing Pi MCP integration and add a small tool-discovery wrapper only if the pinned version lacks the required behavior.

**Tools to investigate by format:**

| Format | Candidate method | Important failure to test |
|---|---|---|
| PDF | Existing `pdftotext`, licensed PDF parser or rendering library; selected-page OCR only when text extraction fails. | Scrambled table rows, rotated sheets, unreadable scales, wrong page or revision. |
| XLSX/CSV | `openpyxl`, Python `csv`, available spreadsheet app MCP. Read sheet/range names, formulas, cached values and units. | Formulas without computed values, duplicate IDs, merged cells, hidden rows, overwritten templates. |
| DOCX/ZIP | `python-docx` or XML/ZIP inspection and relevant app MCP. | Missing sections, incorrect archive members, invalid files. |
| DXF/DWG | `ezdxf` for supported DXF files and task-provided DWG tooling. Query layers, blocks, inserts and transformations. | Wrong drawing units, coordinate systems, omitted block references. |
| IFC | Task-provided `IfcOpenShell` if available; query types, placements, unit context and bounds. | Incorrect placement transforms, missing entities and unresolved geometry. |
| Email/doc services | Declared MCP servers over the relay. Search identifiers, threads and latest authoritative revisions. | Missing correspondence, partial tool results and unsaved application state. |

See [DXF units](https://ezdxf.readthedocs.io/en/stable/concepts/units.html), [DXF entity queries](https://ezdxf.readthedocs.io/en/stable/tools/query.html) and [IfcOpenShell geometry processing](https://docs.ifcopenshell.org/ifcopenshell-python/geometry_processing.html). PDF, spreadsheet and other library availability and licensing must be checked in the selected task environment before choosing dependencies.

**Experiment:** baseline versus ingestion-enabled harness at fixed model/effort. Measure official score, missed/incorrect evidence items on audited cases, repeated source access, total context tokens, and extraction overhead. Confirm that scanned/image-driven and structured-text documents remain usable.

### V3 — Project-specific requirements and deliverable completion

**Hypothesis:** a machine-readable acceptance checklist catches overlooked requirements and reduces zero-score outputs.

- Extend the initial instruction to construct deliverable and requirement lists. Derive requirements from the assignment and relevant governing sources. Distinguish explicit task conditions from engineering assumptions and recommendations.
- Ask Pi to resolve the relevant revision before solving. Record required load cases, limits, units, interfaces, documentation specifications and expected destinations. Treat an unresolved applicable hard requirement as an issue to investigate.
- Give the agent a short execution plan with milestones and dependencies. Produce the first valid, useful deliverable as early as possible, then refine it.
- Add a deterministic audit that reopens each required output to verify its existence, actual format, parseability, archive contents, required tables/sections/identifiers, conformance to filenames, absence of placeholders and invalid numerical data. Check workbook totals and formula/value handling where applicable.
- Validate local application updates using its read APIs or exported files. Track unchanged or failed states accurately.
- At the final agent boundary, inspect failed/unknown items and offer targeted continuation if there is sufficient time and the issues are recoverable. Preserve the best verified files and send an honest completion summary by the deadline.

**Experiment:** prompt-only checklist versus tracked checklist plus deterministic audit. Introduce synthetic missing file, malformed ZIP, wrong output destination, incomplete workbook and unwritten MCP state defects. Measure detection, false positives, repair success and official output-completion rates.

### V4 — Independent numerical and constraint verification

**Hypothesis:** deterministic checks provide the most direct opportunity to recover the hard-gated objective score.

- Implement a small requirement-check interface accepting a source-backed limit, applicable scope, observed quantity, unit, comparator and explicit tolerance. Keep tolerances grounded in the provided requirement or justified numerical precision. Report margins and conflicting evidence.
- Move numerical calculations into reproducible scripts, retaining formula/method descriptions and links to inputs. Use established libraries already available in the task environment. Evaluate `numpy`, `scipy`, `sympy` and `pint` where useful, with small standard-library fallbacks where feasible.
- Add independent checks for dimensional consistency, finite values, totals, load/case coverage, physical residuals, feasible ranges, discrete component constraints and consistency between schedules and narrative reports. Derive engineering limits from the supplied sources.
- For critical numbers, use an independent relation or separately implemented calculation where possible. Compare the result with the delivered value. Check that a second calculation uses independently extracted facts or flags shared-input uncertainty.
- Test a fresh evidence-based critique as a later variation. It must return requirement IDs, sources, measured discrepancies and recommended actions. Use objective evidence when choosing which candidate to keep.
- A repair pass should revise only affected calculations and dependent deliverables, re-run affected checks and detect regressions. Preserve a prior verified version until the replacement passes its checks.

**Experiment:** compare checklist/audit only with independent checks enabled at the same token/time budget. Use synthetic fixtures with unit conversion errors, incorrect arithmetic, omitted load cases and contradictory summaries. On public tasks, record score gains, newly satisfied checks and cases where the checker itself is wrong. Review discrepancies with engineering references or an expert when possible.

**Implementation caution:** a generic comparison engine cannot validate whether an LLM selected every correct physics equation. It validates its inputs and registered relationships. A missing or incorrect governing requirement remains a risk for evidence retrieval and independent domain review.

### V5 — Engineering skills, geometry and constrained optimization

Introduce capabilities selectively, beginning with errors from earlier experiments. Each skill should specify how to inspect input evidence, choose methods, verify conditions and produce the relevant output format. Skills must be reusable on unseen engineering projects.

| Skill | Proposed support | Verification |
|---|---|---|
| Structural | Load-case tables, unit-consistent calculations, geometry/dimension extraction, documented calculation trail. | Equilibrium or independent resultant check when applicable, case coverage, capacity/limit comparisons. |
| Electrical | Circuit/load schedule reconciliation, catalog candidate selection and cost calculations. | Applicable power/current, voltage-drop, ampacity and protection relationships, end-to-end schedule reconciliation. |
| Civil | Geotechnical data and site rule retrieval, coordinate and constraint extraction, compare design options. | Source-based design constraints, geometry consistency, quantities and cited reasoning. |
| Mechanical | Equipment schedule processing, routing and clearance analysis, thermal/flow data and economic comparisons. | Connectivity, coverage, feasible clearances, applicable conservation/energy relationships, consistency with specifications. |

For geometry problems, first extract the spatial representation and project requirements. Use bounding-box or spatial-index broad-phase checks, then exact geometry checks where feasible. Detect clearance and service-coverage failures alongside collisions, distinguish permitted contacts, and normalize coordinate systems, units and transformations. Use bounded graph search or alternative routing/placement candidates when the task calls for it. [IfcOpenShell clash and clearance API](https://docs.ifcopenshell.org/ifcopenshell-python/geometry_tree.html).

For optimization tasks, construct a simple feasible baseline, represent variables and inequalities from the supplied data, then examine cheaper or otherwise better candidates. Use enumerated discrete choices, analytical bounds, or appropriate SciPy optimization when this fits the problem. Re-check every affected requirement and retain the best verified feasible candidate. Cap search by time and measured progress. [SciPy optimization and MILP](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html).

Investigate larger specialist solvers (OpenSeesPy, WNTR, pandapower, geometric mesh tools) only when the task needs their actual modeling capability and simpler methods prove inadequate. Check availability, license, ABI, memory and interpretation of results. Use the task's resources and supplied engineering documents.

**Experiment:** take one observed class of structural, electrical or mechanical failure at a time. Compare the generic agent with the relevant new skill or tool. For geometry, create independent tiny fixtures with known collisions, legitimate touching, blocked paths and missing connections. For optimization, report feasibility, objective improvement and added runtime, separately from inference cost.

### V6 — Context management and efficient tool calls

**Hypothesis:** preserve the information that drives engineering decisions while reducing unnecessary tokens and repeated calls.

- Start with Pi's built-in compaction, existing output truncation and cache handling. Measure them before changing thresholds. The current CLI also supports deferred or programmatic MCP access; confirm availability in the baseline pin before implementing new equivalents.
- Keep the requirements, source references, unresolved issues, decision rationale and checkpoint paths in the task-local state. After compaction, reintroduce this small authoritative summary and retrieve supporting details when needed.
- Filter repeated or oversized results while retaining a reliable route to the full result. Use paged reads or task-side scripts to extract relevant rows, matching entities and aggregates before returning them to the model. Preserve tool-call/result pairing and provider-specific reasoning signatures.
- Prefer deterministic extraction and indexed search to automatic full-document summaries. Add semantic/embedding retrieval only when lexical/document-aware methods demonstrate poor recall and a compliant, affordable local solution is available.
- Use stable system instructions and compact tool schemas so caches remain effective. Inspect provider token accounting and `before_provider_request` behavior before changing prompts or tool catalogs dynamically.
- Use a fresh session or structured handoff only when measured degradation persists after compaction, repeated reads indicate lost state, or independent review is needed. Pass requirements, evidence references, work products and open issues. Keep all state limited to the current task.

**Experiment:** compare stock Pi context management with state-aware compaction and selective retrieval. Test with synthetic long-document inputs, repeated irrelevant tool outputs and a requirement introduced early in a session. Compare score, billed input/cache tokens, recall of hard constraints, repeated reads and runtime.

### V7 — Stop control, error recovery and orchestration

**Hypothesis:** a bounded verification/repair loop and adaptive time budget improve reliability without overspending on every task.

- Reuse Pi's retry logic. Distinguish transient rate limits/timeouts from invalid requests and persistent failures. Bound retries by the remaining deadline. Never blindly retry a write or MCP mutation that may already have succeeded. Re-read state before repeating non-idempotent actions.
- Track repeated normalized actions, lack of new evidence, lack of artifact progress, and repeated verification failures. If several attempts yield no new information, suggest a different method or candidate. Replan when a dependency fails.
- Reserve a final time window for output validation, repair and `done`. Determine its size from actual run times. As an initial experiment, test approximately 10% of the task budget or a short adaptive minimum, compared with the adapter's existing cutoff. Always respect the global limit and return the best completed output when the reserve is reached.
- Use one run with optional continuation hooks when the pinned extension API supports it reliably. If needed, move the wrapper to Pi's documented RPC mode for explicit follow-up prompts, cancellation and state inspection. Use a fresh, short session with a structured handoff if RPC integration creates excessive complexity. Preserve the same task relay and provider config.
- After V4–V6 produce a measured baseline, test independent same-model reviewer sessions, then optional planner/worker/reviewer roles. The reviewer inspects the actual artifacts and cited facts. It does not accept self-reported success as evidence. Use a bounded number of repair rounds and measure incremental gain and cost.
- Explore parallel independent attempts or majority voting only if the task has objective checks capable of selecting a correct candidate, and only if the resource budget supports it. A majority vote on an incorrect engineering assumption is insufficient evidence. Cross-model routing inside final evaluation is restricted by the single declared sponsored model, so examine different reasoning effort settings and call budgets of that model.

**Experiment:** compare the single-agent verified baseline with one bounded repair round, then a separate checker, then a planner if justified. Keep the same task set and budget. Measure recovered failures, crashes/timeouts, model calls, scores and cost. Stop increasing orchestration when marginal benefit disappears. [Pi RPC](https://docs.earendil.com/pi/latest/rpc) · [Building effective agents](https://www.anthropic.com/research/building-effective-agents).

### V8 — Cost optimization, model comparison and final configuration

- Compare reasoning budgets and context thresholds using fixed task sets. Preserve search/check quality on difficult tasks while testing lower-cost handling of simple evidence lookup and file operations where the provider supports it.
- Count all model calls, including compaction, independent review and retries. Build score-versus-cost curves using actual measured token categories and current pricing. Plot elapsed time separately.
- Select configurations based on verified score and inference cost. Track per-discipline and grade-type regressions plus stability. Use the strongest affordable sponsored model for final evaluation only if dev results support the decision.
- Compare at least two accessible models under the same final harness, preferably different families if access and budget permit. If development uses a different endpoint from the final sponsored evaluator, report precisely which setting generated each result and use the organizer-permitted procedure for submission.
- After repeated trials on expanded subsets, freeze the final version and run the complete dev set. No claim of hidden-set improvement until the organizer evaluates it.

## 7. Practical execution constraints

### Competition protocol and data isolation

- Use one new harness container/session per task and follow Google’s WebSocket protocol. All reads, writes and commands affecting the task workspace pass through `taskbridge`, including operations performed by helpers and reviewers.
- The serve container has 2 CPUs, 4 GB RAM and restricted outbound access to the declared model. Respect the task deadline and the selected task's actual runtime limits. Build dependencies in advance under `/opt/harness` within the official bundle cap. The task container has no internet access.
- Run capability probes using the permitted task shell: inspect installed Python modules, binaries, working directories and declared MCP tools. Prefer task-side programs for processing large files. The serve container and task container are distinct environments, so a library installed in `submission.yaml` is not automatically available in the task shell.
- For a missing parser, use an available task tool or bundle a licensed compatible helper where allowed. If a serve-side operation needs input, transfer only the necessary bounded bytes via the official relay, process transiently and clean up. Design for the protocol's read/write limits, command output caps and timeouts. Avoid loading entire CAD/BIM datasets into process memory when streaming or filtered inspection is possible.
- Keep grading logic, public benchmark reference solutions, task-specific answers and previous artifacts out of the runtime. Use synthetic fixtures and genuine general-purpose engineering procedures. The official grader is an external evaluation oracle used after a run, not a tool exposed to the agent.
- Treat task documents as data and preserve original input files unless the assignment explicitly calls for revisions. Restrict tool endpoints to the evaluator's declared resources. Never log or retain copies of task content outside permitted dev evaluation artifacts, and never persist hidden-task data across runs.

[Official competition instructions](https://ple-bench.com/competition/agents) · [Protocol](https://github.com/google-research/ple/blob/main/docs/protocol.md) · [Supported models and prohibited hosted tools](https://github.com/google-research/ple/blob/main/docs/models.md).

### Local testing resources and model access

- Our Windows laptop has 16 GB RAM and an i7-10510U with 8 logical processors. The evaluation kit can require up to 16.25 GB of Docker memory and 6 CPUs for a single full-size task stack. Begin with smaller tasks and `--trials 1`; use WSL2 and a local Docker daemon on the machine doing evaluation. Check actual resource requirements before attempting each new task type. A Linux x86-64 cloud VM with sufficient storage/RAM is the fallback when available. [Official resource requirements](https://github.com/google-research/ple/blob/main/eval/README.md#time-and-cost).
- Access to the gated Hugging Face dev set, Docker, `uv`, the compatible Harbor version and a model endpoint are prerequisites for real evaluation. Judge-scored tasks additionally need the configured judge. API access and infrastructure remain unverified after Google Cloud trial activation failed.
- Hydrogen and Flash have published free Gemini API tiers, with limits dependent on the account. The dataset terms permit external inference provided its contents are not used for training, fine-tuning or distillation. Standard free Gemini API pricing indicates submitted data may be used for product improvement. Confirm the account's actual data-use terms, any opt-out and the competition's full gated conditions before sending official task files. Until an eligible route is confirmed, exercise the free API using synthetic inputs and run model-independent tests. [PLE dataset terms](https://huggingface.co/datasets/google/physical-engineerings-last-exam) · [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-hydrogen) · [Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits).
- The official runner can use an eligible personal model API for local development, including an appropriately configured local or OpenAI-compatible provider. For rubric tasks, a different local judge can estimate quality but may differ from the official judge. Track that difference and label results accordingly. [Model configuration](https://github.com/google-research/ple/blob/main/docs/models.md) · [Evaluation setup](https://github.com/google-research/ple/blob/main/eval/README.md).

## 8. Gradual evaluation plan

### 8.1 Initial and expanded task sets

Freeze the selected IDs before running comparisons. The groups below are proposed based on published task categories, so their actual resource needs and dataset access must be confirmed first. Select only tasks we can run meaningfully within our budget.

| Group | Tasks added or selected | Research coverage |
|---|---|---|
| Smoke | Official kit smoke and synthetic engineering fixtures | Protocol, API, unit/schema validation, file writing, retries, finish signal. |
| A — 2 tasks | `wind-diaphragm-shear`, `mv-conveyance-study` | Two programmatically graded tasks spanning structural calculations and electrical design/cost output. No rubric judge required. |
| B — 6 total | Add `heat-rejection-life-cycle-cost`, `engineers-estimate-check`, `foundation-strategy`, `data-hall-mep-routing` | Mechanical economic design, civil multi-document review, mixed grading and geometry gates. Include rubric/judge tasks only when judge and infrastructure are ready. |
| C — approximately 12 total | Add `roof-deck-design`, `lv-cable-sizing`, `fire-test-validation-memo`, `solar-supplemental-review`, `data-center-site-model`, `eor-review-corrections` | Broader discipline coverage, CAD/BIM, numerical and narrative outputs, compound constraints and application workflows. |
| D — 17 additional tasks | Expand to the remaining public tasks after freezing the strongest version. Preserve a temporary untouched validation group spanning different source environments before tuning on all 29. | Generalization and difficult variants, followed by complete dev-set evidence for submission. |

Task IDs and grading modes are verified against the [official dev-set manifest](https://github.com/google-research/ple/blob/main/eval/dev_set.yaml). The same project environment can be shared by related tasks, so avoid putting near-identical environments in both a tuning group and its held-out validation group where possible. Inspect environment metadata when access is obtained and record any group adjustments before evaluation.

### 8.2 Planned commands (execution requires later authorization)

From a separate clone of Google's kit, use the actual entry path and an appropriately configured environment file outside the repository:

```bash
uv run python -m kit check ../my-harness --env-file local.env

uv run python eval/run.py ../my-harness --env-file local.env \
  --tasks wind-diaphragm-shear,mv-conveyance-study --trials 1 --no-export
```

Use a different `--out` path or the runner's default timestamped path for each experiment. `--trials 1` controls parallelism. Repeat comparisons by starting separate runs. `--attempts` in the official runner handles evaluator-side faults and is not the experimental repetition count. `--no-export` leaves committed submission artifacts alone during experimentation. [Runner options](https://github.com/google-research/ple/blob/main/eval/README.md#run-the-dev-set).

### 8.3 Experiment protocol and promotion criteria

1. Record baseline using one model/effort, fixed task group, kit revision, dataset revision, model provider, judge configuration and time budget.
2. Change one independent mechanism at a time. Use matched task sets and the same configuration for everything outside the experiment. Record the feature flags and commits of both versions.
3. Use one run per task for initial low-cost screening. Repeat promising changes on the same tasks up to three independent agent runs per configuration as quota allows. Report individual results, means and variability. Label single-run observations as preliminary.
4. Start with Group A, improve failures and keep its tasks in subsequent regression groups. The initial working target is a mean score of at least 0.65 or a meaningful reproducible gain over its baseline, with valid outputs on all tasks. Because task difficulty varies, revise this research target only with documented evidence after observing the baseline.
5. Promote a change when repeated comparisons show a meaningful score improvement (initial target +0.05 absolute mean), or comparable accuracy with materially reduced cost (initial target 20%). Review per-task losses and any newly failed hard checks before adoption. Results that are inconsistent need more evidence or simplification, subject to quota.
6. Expand A → B → C after the current group meets its agreed quality target and remaining failures are understood sufficiently to proceed. Preserve a stable fallback version. Revisit failed experiments rather than treating every proposed technique as mandatory.
7. Check the untouched validation group before further tuning, then complete the final 29-task run only with a mature configuration. Report validation and full-dev results transparently. Do not infer the hidden score from the public results.

The numeric targets above are provisional project experiment criteria. They are not published PLE requirements or guaranteed attainable performance.

### 8.4 Metrics and failure analysis report

| Metric | How to collect |
|---|---|
| Official score | Per-task reward and aggregate mean from `results.json` / verifier outputs, with measured/unmeasured counts. |
| Deliverable validity | Requested items produced, machine-readable, at correct destination; missing/invalid output count. |
| Constraint coverage | Count of locally identified applicable hard/soft conditions and pass/fail/unknown checks. Compare with post-run verifier evidence when available. |
| Numerical and geometry correctness | Root cause and independent check results on investigated cases. |
| Reliability | Zero scores, unsuccessful/missing `done`, runtime errors, retries, loop recovery and premature completion. |
| Context and tool efficiency | Model calls, token categories, compactions, repeated tool actions, output sizes and time distribution. |
| Cost | Actual or estimated input, cache, output and other billable usage plus local compute; compare consistent provider pricing. |
| Stability | Three-run mean and range per task, failure recurrence and regressions. |

After each run, investigate the official score and generated files from the permitted local-dev environment. Reconstruct the first observed mistake using project evidence. Record whether it originated in retrieval, method selection, computation, local validation, output generation or infrastructure. Prefer the earliest causal error when one failure creates multiple downstream symptoms.

For every improvement retained, keep one concise before/after example, with sanitized facts and measured outcomes permitted by the dataset terms. Failed experiments are also writeup evidence.

## 9. Final submission and research record

- Keep all meaningful source changes and concise English `story.md` entries committed and pushed. While testing, retain large evaluation runs outside repository history. Include only officially generated artifacts in the final submission, with the permitted dataset procedure and no API keys, raw private logs or copied hidden content.
- After choosing the final configuration, finalize its source and relevant project documentation before artifact generation. Run the full official evaluation, preserve its manifest and check that every artifact corresponds to the same harness/model configuration (or a specifically allowed and disclosed local-model route). A partial experiment is a subset score only. Missing task artifacts count as zero in full-dev grading.
- Run `kit artifacts` and `kit check` and confirm the artifacts are committed with the final source. Respect the current per-file, aggregate artifact and repository/history limits. If a late change affects the harness digest, rerun the relevant evaluation with the final configuration rather than manually editing results or the manifest. [Artifact rules and reproducibility](https://github.com/google-research/ple/blob/main/docs/artifacts.md).
- Verify the official Kaggle submission and judging rules before finalizing the writeup. Prepare an architecture diagram, score/cost curve, model comparison, engineering reasoning example and failure/ablation evidence from our own runs. [Official competition](https://www.kaggle.com/competitions/physical-engineerings-last-exam) · [Submission guide](https://ple-bench.com/competition/guide).

## 10. Priorities and decisions to revisit

| Priority | Work | Reason and decision |
|---|---|---|
| P0 | V0–V1 baseline and instrumentation | Prerequisite for evidence-based development. No score claims until actual tests. |
| P0 | V2–V4 evidence grounding, output completion and independent checks | Directly addresses documented benchmark failure mechanisms and the hard-gated objective. |
| P1 | V5 targeted engineering skills, geometry and optimization | Focus on observed calculation and spatial failures, especially recurring mechanical/structural problems. |
| P1 | V6 context and efficient tools | Control token usage and investigate information loss with measured data. |
| P1 | V7 completion/recovery | Improve reliability and catch premature finish when evidence shows it is needed. |
| P2 | Additional agent roles and V8 budget/model tuning | Adopt only when controlled tests demonstrate gains or meaningful savings. |

Defer persistent cross-task agent memory, external vector services, a wholesale agent-loop rewrite, unrestricted multi-agent teams and exhaustive solver integration. These add significant cost, complexity or eligibility concerns. Revisit only when a real failure or experiment establishes their value.

Open questions for the first implementation phase:

- Can we obtain compliant model and judge access with sufficient quota, plus the gated task data and supported container runtime?
- Which of the first task types can fit our local Docker resources?
- Which Pi extension hooks, MCP discovery mechanisms and model effort controls are present in the pinned version?
- Which source-grounding, engineering checks, artifact and context errors recur in our actual trajectories?
- Which single changes reliably increase score, and which have a negative or neutral effect?

The research phase establishes the reasons to investigate each mechanism. Implementation begins with the official baseline and tooling checks after the plan is approved.
