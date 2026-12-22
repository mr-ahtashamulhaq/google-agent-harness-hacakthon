# Project story

## 2026-12-22 — Project kickoff

- Goal: build a competitive agent harness for Google's Physical-Engineering's Last Exam (PLE).
- Reviewed the benchmark, submission protocol, and published baselines. Hard engineering constraints and incomplete deliverables are major sources of failure.
- Identified constraint verification and targeted error correction as promising directions to investigate. No harness experiments have run yet.
- Found a public participant project, PE-VeriFlow, using staged verification. Its competitive score remains unverified; further participant research is pending.
- Selected Gemini 4 Hydrogen as an initial free-tier development candidate. Model access and quota still need verification.
- The laptop can support development and smaller tests. Full dev-set evaluation requires more Docker memory than the laptop has, so cloud compute is under consideration.
- Agreed to start with a small set of tasks, establish a baseline, improve it, and expand coverage only after achieving good results on the current set.
- Initialized the project documentation in the existing GitHub repository.
- Added the official Compute Engine MCP endpoint to Codex for potential cloud evaluation. Automatic OAuth registration is unsupported by Google; authentication and project access are still pending. No cloud resources have been created.
- Deferred Google Cloud setup after free-trial activation failed. Local Docker and alternative cloud compute remain options.

## Harness research

- Compared Pi, Hermes, OpenCode, and DeepSeek Harness against Google's published PLE results. With Gemini 4 Hydrogen, Pi and Hermes both score 50.2% on the public dev set, at estimated costs of $3.82 and $7.56 per task respectively.
- Hermes leads on hidden tasks with Gemini 4 Hydrogen (43.7%) and Gemini 4 Neon (52.5%). Pi provides a lower-cost starting point and an official PLE adapter.
- Recommended using the pinned Pi adapter as the initial baseline, then testing engineering-specific verification and context improvements. Google's `custom-openai` and `plan-verify` samples provide reference implementations for orchestration. No comparisons have been run locally yet.

## Research and experiment plan

- Reviewed Google's research paper, blog, task manifest, scoring rules, Pi adapter source, Pi documentation and long-running agent engineering research.
- Identified the primary research opportunity as preventing hard-constraint failures through source-grounded requirements and independent engineering checks, while preserving valid deliverables and optimizing feasible designs.
- Audited Pi's existing agent loop, tools, retries, context management and adapter boundaries. Planned extensions around the existing runtime instead of replacing it.
- Created `PLAN.md` with source-linked findings, proposed architecture, prioritized ablations and incremental task groups. First real evaluation will use two programmatically graded tasks after runtime and data/model access are confirmed.
- Flagged the gated dataset's training-use restriction and free Gemini API data-use terms as an unresolved development prerequisite. Official task runs have not started.
