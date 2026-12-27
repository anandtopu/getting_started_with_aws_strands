# Strands Agents Course: Build AI Agents on AWS with Python

[![CI](https://github.com/anandtopu/getting_started_with_aws_strands/actions/workflows/ci.yml/badge.svg)](https://github.com/anandtopu/getting_started_with_aws_strands/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A hands-on course for Python learners building their first AI agent. You will build the **Nimbus assistant** for a fictional travel company, then add tools, retrieval, memory, approvals, evaluation and AWS deployment.

The 22 core modules and four bonus modules include 130 focused examples, 26 use cases, 78 exercise/solution pairs, 26 notebooks, quizzes and tests. Five checkpoints lead to five complete [capstone reference projects](capstones/README.md). Ten optional CDK apps accompany the AWS labs. See the [verification record](docs/VERIFICATION_NOTES.md) and [definition of done](docs/DEFINITION_OF_DONE.md) for executed checks and remaining live-service verification.

```mermaid
flowchart LR
  F[00–06 Foundations] --> K[07–09 Knowledge and memory]
  K --> C[10–14 Control and safety]
  C --> M[15–18 Multi-agent systems]
  M --> P[19–21 Production on AWS]
  P --> N[Nimbus Support Copilot]
```

## Start Tier 1

- [00 — Setup and orientation](modules/00_setup/README.md)
- [01 — Your first agent](modules/01_first_agent/README.md)
- [02 — Model providers](modules/02_model_providers/README.md)
- [03 — Conversations, messages and multimodal input](modules/03_conversations/README.md)
- [04 — Structured output](modules/04_structured_output/README.md)
- [05 — Building tools](modules/05_building_tools/README.md)
- [06 — Community and vended tools](modules/06_community_tools/README.md)

Run the scripts from the repository root. To open the interactive lessons:

```text
uv sync --group notebooks
uv run --group notebooks jupyter lab
```

Each notebook defaults to offline replay and is saved with outputs cleared. Use the full-course commands below to execute all 26 notebooks after installing the optional Python and TypeScript dependencies.

## Continue with Tier 2

- [07 — Retrieval-augmented generation](modules/07_rag/README.md)
- [08 — Advanced retrieval and evaluation](modules/08_advanced_rag/README.md)
- [09 — Memory, state and sessions](modules/09_memory/README.md)
- [Policy & Preferences checkpoint](checkpoints/02_policy_preferences/README.md)

Install the optional lesson groups before running every delivered notebook or script:

```text
uv sync --frozen --all-groups
npm ci --ignore-scripts --prefix modules/bonus/B2_typescript
uv run --frozen --all-groups python scripts/check_notebooks.py
uv run --frozen --all-groups python scripts/run_all_examples.py --require-all
```

Default-group checks report optional lessons as skipped. The [AWS labs](infra/README.md) provide synthesizable templates, costs and teardown instructions; deploying them is optional and billable.

## Continue with Tier 3

- [10 — Streaming and async](modules/10_streaming/README.md)
- [11 — Hooks and lifecycle](modules/11_hooks/README.md)
- [12 — Human approval](modules/12_interrupts/README.md)
- [13 — Guardrails and safety](modules/13_guardrails/README.md)
- [14 — Model Context Protocol](modules/14_mcp/README.md)
- [Safe Support Agent checkpoint](checkpoints/03_safe_support/README.md)

Use `--mock` for offline model replay. The local MCP lessons still run actual child
servers and authenticated loopback HTTP. Install the `apps` group for FastAPI and
Streamlit. Approvals and reservations change only synthetic local databases.
The [optional Guardrails lab](infra/13_guardrails/README.md) includes synthesis,
deployment costs and explicit teardown; no AWS deployment is required.

## Continue with Tier 4

- [15 — Agents as tools](modules/15_agents_as_tools/README.md)
- [16 — Swarms](modules/16_swarms/README.md)
- [17 — Graphs and workflows](modules/17_graphs/README.md)
- [18 — Agent-to-Agent](modules/18_a2a/README.md)
- [Trip Planning Crew checkpoint](checkpoints/04_trip_planning_crew/README.md)

```text
uv sync --frozen --group multiagent --group partner
uv run python checkpoints/04_trip_planning_crew/solution.py --mock --decision approve
uv run --group multiagent --group partner python modules/18_a2a/examples/04_framework_interop.py --mock
```

Graph and Swarm work with the default install. A2A uses the optional groups and
real authenticated loopback processes, including an actual LangGraph partner.
All examples are finite; the checkpoint produces a reviewed draft without sending
email or purchasing travel. No cloud infrastructure is created in this tier.

## Quick start

Install Python 3.12, Git and [uv](https://docs.astral.sh/uv/getting-started/installation/). Clone the [public repository](https://github.com/anandtopu/getting_started_with_aws_strands), then run the same commands in PowerShell, macOS or Linux:

```text
git clone https://github.com/anandtopu/getting_started_with_aws_strands.git
cd getting_started_with_aws_strands
uv sync
uv run python -c "from pathlib import Path; p=Path('.env'); p.exists() or p.write_text(Path('.env.example').read_text(), encoding='utf-8')"
uv run python scripts/check_env.py
uv run python scripts/foundation_demo.py --mock
uv run pytest
```

The mock run uses the real Strands agent loop and a scripted model. It needs no AWS account, model download, API key or network connection after dependency installation. Expect a tool call that loads the Nimbus refund policy, an answer about its 24-hour window, and usage metrics. Scripted answers demonstrate application plumbing; they do not measure model intelligence.

### Free local model

Install [Ollama](https://ollama.com/download), start its service, and download a model:

```text
ollama pull qwen3:4b-instruct
```

Edit just `MODEL_PROVIDER=ollama` in `.env`, leaving `MODEL_ID` blank. Then:

```text
uv run python scripts/check_env.py --ollama
uv run python scripts/foundation_demo.py
```

This has no hosted-model charge. Model download time and inference speed depend on your connection and hardware. Image lessons later need a vision model, such as the separately downloaded `qwen3-vl:4b`.

### Amazon Bedrock

Complete [AWS setup](docs/AWS_SETUP.md), including SSO and a budget alert, before a billable call. Set `MODEL_PROVIDER=bedrock`, `AWS_PROFILE`, and `AWS_REGION` in `.env`. The default model ID is in `.env.example`.

```text
aws sso login --profile nimbus-course
uv run python scripts/check_env.py --aws
uv run python scripts/check_env.py --probe --accept-cost
uv run python scripts/foundation_demo.py
```

The demo creates no AWS resources. Bedrock charges for inference. The readiness check is read-only; the probe makes one short billable request. An account with pending model activation or SSO provisioning may need more than 20 minutes to become ready.

### pip and venv fallback

Create the environment with `python -m venv .venv`. On Windows, run `.venv\Scripts\Activate.ps1`; on macOS/Linux, run `source .venv/bin/activate`. Then run `python -m pip install -e . --group dev`. This uses pip with dependency-group support; upgrade pip first if `--group` is unavailable. Replace `uv run python` with `python`, and `uv run pytest` with `python -m pytest`. uv is recommended because it uses the committed lockfile.

## Choose a route

1. Work through the [learning path](LEARNING_PATH.md) in order when each tier is delivered.
2. Find a specific concept in the [feature map](docs/FEATURE_MAP.md).
3. Use the capstones as acceptance targets: CloudOps, trip planning, document intelligence, support, or partner agents.

| Tier | Core time | Local inference | Hosted route |
|---|---:|---|---|
| Foundations | 10 h | No hosted-model charge | Token charges |
| Knowledge and memory | 10 h | No hosted-model charge | Tokens; optional storage/embedding charges |
| Control and safety | 12 h | No hosted-model charge | Tokens; optional Guardrails charges |
| Multi-agent systems | 12 h | No hosted-model charge | More calls per task; token charges |
| Production on AWS | 14 h | Local design/testing available | Compute, storage, logging and service charges |

See [cost assumptions and cleanup](docs/COSTS.md). Capstones add roughly 6–12 hours each, often more for the flagship. A budget alert is a notification, not a spending cap.

Use the [ecosystem map](docs/MENTAL_MODEL.md) to understand the parts, the [pattern guide](docs/CHOOSING_THE_RIGHT_PATTERN.md) to choose a design, and the [dataset guide](docs/SYNTHETIC_DATA.md) to explore Nimbus's synthetic inputs.

## Install only what you need

`uv sync` installs the core and developer checks. Add groups with `uv sync --group rag`, `--group providers`, `--group multiagent`, `--group apps`, `--group aws`, `--group memory`, `--group evals`, `--group observability`, `--group notebooks`, or `--group partner`. Multiple flags can be combined. Python 3.12 and 3.13 are the intended supported versions; see the verification notes for checks actually run.

## FAQ

**Is the data real?** No. Every person, booking, airline, hotel, receipt and transaction is synthetic. Destination names are real places; policies are invented teaching rules, not legal, visa or health advice.

**Is AWS required?** Not for the core of Tiers 1–4. AWS-specific labs are optional branches with their own lifecycle instructions.

**Why not just install the newest version of everything?** Some current Strands adapters cap their dependencies. The [verification notes](docs/VERIFICATION_NOTES.md) explain the selected versions and API replacements.

**Where are generated outputs?** Committed source data lives in `data/`. Mutable databases, sessions and reports go in ignored `.nimbus/`. The generator refuses to overwrite existing files without `--overwrite`.

**What is checked without keys?** Model/tool contracts, fixture integrity, mock agent runs, link targets, secret-like samples, and IAM policies. These checks do not prove a cloud deployment works.

See [contributing](CONTRIBUTING.md), the [code of conduct](CODE_OF_CONDUCT.md), and the [MIT license](LICENSE).

## Bonus lessons and final projects

- [B1 Voice and barge-in](modules/bonus/B1_voice/README.md)
- [B2 TypeScript](modules/bonus/B2_typescript/README.md)
- [B3 Reviewed tool generation](modules/bonus/B3_self_extending/README.md)
- [B4 Current release features](modules/bonus/B4_whats_new/README.md)
- [Five capstones](capstones/README.md), including the Nimbus Support Copilot
- [Printable tier references](cheatsheets/README.md), [glossary](docs/GLOSSARY.md) and [troubleshooting](docs/TROUBLESHOOTING.md)

## Related projects

- [MCP course](https://github.com/anandtopu/getting_started_with_mcp): build Model Context Protocol servers, clients and hosts
- [Agent2Agent (A2A) course](https://github.com/anandtopu/getting_started_with_Agent2AgentProtocol): connect independent agents
- [LangGraph course](https://github.com/anandtopu/getting_started_with_langgraph): stateful agent workflows with 486 graded tasks
- [Vector database course](https://github.com/anandtopu/getting_started_with_vector_databases): embeddings, semantic search and RAG
