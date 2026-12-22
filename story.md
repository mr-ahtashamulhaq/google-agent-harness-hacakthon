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

## Daytona compatibility validation

- Authenticated the Daytona CLI. The account granted $100 in verified-email credits (the actual balance, versus the advertised $200); automatic top-up is disabled. Account limits permit 32 GiB RAM per sandbox.
- Created a temporary x86_64 Linux sandbox using the official `docker:28-dind` image, 4 guaranteed CPU cores, 32 GiB RAM, 100 GiB requested disk and a 45-minute automatic deletion limit. Docker 28, Compose 2.40.3, container execution, `uv`, Python and Harbor 0.20.0 all worked.
- Cloned official PLE at `40357c967e22240509792623c54ffd4a61e044d3`. The evaluator and kit CLI loaded successfully. `kit build` built the unchanged official Pi sample in 17 seconds (139 MiB bundle).
- Ran `kit check` on a temporary protocol-only harness using a local dummy model endpoint: model egress, WebSocket listener, file-write smoke task and task MCP tests all passed. Zero external model calls.
- Ran the official `eval/run.py` with one explicitly synthetic Harbor checks task in a temporary worktree. The first trial completed with no infrastructure errors but scored zero because the synthetic verifier read the wrong artifact path; Harbor restores artifacts to their original paths. Corrected the fixture, reran, and received reward 1.0, status `ok`, complete evaluation, and a captured `HELLO` artifact. This is an infrastructure compatibility result, not a real PLE benchmark score.
- Confirmed Daytona is viable for development and checks-task evaluation. Actual gated PLE tasks, large rubric-world images, and model/judge API connectivity are still untested. No Gemini credits were used.
- Deleted the temporary sandbox and imported image after roughly nine minutes of use; verified no sandboxes are running. The reported remaining free-credit balance was $99.83.

## Step 1 — Local Pi baseline

- Vendored the official Google PLE Pi starter at pinned commit `40357c967e22240509792623c54ffd4a61e044d3` into the repository root, preserving its Apache 2.0 license, harness code, submission manifest and dependency lockfiles. Included upstream LF checkout settings and documented provenance in the README.
- Confirmed the upstream file hashes before the README documentation adjustment, Python syntax, and the pinned Pi 1.1.0 package-lock version. The original model declaration remains in place for the upcoming Hydrogen configuration step.
- Local work is limited to source development and lightweight validation. Cloud dependencies, PLE task data, real model configuration and baseline runs are later steps; no Daytona sandbox or model call was used for this milestone.

## Step 2 — Persistent Daytona development environment

- Provisioned the persistent `ple-dev` Daytona sandbox in `us-east-ash-1` with a fixed 4 cores/8 vCPUs, 32 GiB RAM and 100 GiB disk. Docker 28.5.2 and Compose 2.40.3 are available from the `docker:28-dind` base image.
- Installed Python 3.12.16, uv 0.7.22 and Harbor 0.20.0 with websockets. Cloned the official PLE revision `40357c967e22240509792623c54ffd4a61e044d3` at `/workspace/ple`, resolved its dependency lock locally, and verified the evaluator and kit entry points load.
- Cloned the project at `/workspace/harness` (commit `51be4ac`) and built its Pi submission image using the official kit. Build succeeded in 18 seconds (139 MiB bundle). No smoke or benchmark tasks ran.
- Verified the installed evaluator, dependency environment and built Docker image persisted through a stop/start cycle. Left the sandbox stopped with a 45-minute automatic stop policy for setup sessions; adjust the policy when longer evaluations are authorized. The last reported free balance was $99.72, before any delayed metering. Persistent storage can consume credits while stopped.
- Gemini API settings, dataset access and actual benchmark tests remain for later steps. No model calls were made.

## Step 3 — Gemini Hydrogen configuration

- Configured the local-development model as `gemini/gemini-4-hydrogen` using PLE's native Gemini provider. Added explicit Hydrogen model limits for Pi 1.1.0 (1,048,576 context tokens, 65,536 output tokens, text and image inputs), omitting the unsupported legacy reasoning-budget flag. The sponsored model declaration will be used for the final entry.
- Attached the user's existing Daytona `GEMINI_API_KEY` secret to `ple-dev`. A direct HTTPS model metadata request returned HTTP 200 for `models/gemini-4-hydrogen` and confirmed generation support without generating tokens. No key value was retrieved, printed, or committed. The evaluator's containerized connectivity check remains pending.
- The first container build with the secret attached failed during `npm ci`. Temporarily detaching the secret allowed the official Pi image to rebuild successfully; reattached it for model execution.
- The initial model probe then failed TLS verification because Daytona's outbound secret-substitution CA was trusted by the sandbox host but missing from nested Docker. Added a Daytona-only local patch to `/workspace/ple/kit/stack.py` to mount the host trust bundle and the provider's CA read-only and set Python/Node trust paths. TLS verification remains enabled; the submission code and official task isolation are unaffected. Reapply the host CA mount if recreating the evaluator environment.
- Re-ran the official `kit check --no-smoke`: manifest, files, build, model connectivity through the egress proxy, and WebSocket listener all passed. This used a generic connectivity prompt, without PLE task data. Native Pi tool-calling and real development tasks remain untested; paid/data-use eligibility and model quota still need confirmation before running gated benchmark files.
- Left `ple-dev` stopped with the secret attached; last reported Daytona credit balance was $98.25. No engineering benchmark task was run.
