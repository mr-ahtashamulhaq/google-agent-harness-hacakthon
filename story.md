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
## Cloud compute research

- PLE's largest development task stack requires 6 CPUs and 16.25 GB of container memory; large rubric-world images add substantial disk and setup time. The existing 16 GB laptop is unsuitable for the full evaluator while other applications are running.
- Shortlisted Daytona as the primary remote-compute candidate: advertised $200 one-time free compute without a card, configurable x86 Linux sandboxes, Docker Engine support, 24-hour sessions, and an official MCP server. A 4-core/8-thread, 32 GiB sandbox at base on-demand rates would cost about $0.92/hour, giving roughly 217 compute hours before storage and regional adjustments. Actual account credits and PLE compatibility remain untested. Sources: https://www.daytona.com/pricing, https://www.daytona.com/docs/docker, https://www.daytona.com/changelog/daytona-mcp-server-and-desktop-environments.
- GitHub Codespaces is a fallback for short runs (120 core-hours monthly); public GitHub Actions runners have limited disk, memory, and a six-hour job cutoff. Oracle Always Free is currently ARM with 12 GB RAM; Azure trial requires card verification. AWS Free Plan restricts eligible EC2 sizes. No cloud account or sandbox was created in this research step.
- Compute credits are separate from Gemini API quota and judge costs. Prioritize validating the remote environment with model-free checks before spending any model calls.
- Installed and checksum-verified the official Daytona Windows CLI v2.18.0, and registered Daytona's official hosted MCP endpoint in Codex. OAuth authorization is pending; no sandbox or model call has run. PLE compatibility must still be demonstrated on an authenticated x86 sandbox.
- Daytona MCP OAuth sign-in succeeded and Codex reports the connection as enabled and authenticated. The current session has not loaded the new server's tools. CLI device authorization is pending for an immediate runtime test; PLE compatibility is not yet verified.
