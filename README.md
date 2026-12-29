# NEXUS AI

Can you tell a bad deployment from a payment provider outage when both cause checkout failures? NEXUS AI runs a nine-service simulation with known faults, then compares the diagnosis with the injected cause.

[Run locally](#run-it) · [Incident scenarios](backend/nexus/simulation/scenarios.py) · [Benchmark design](docs/evaluation/benchmark-harness.md) · [CI reports](https://github.com/aquasimp/NexusAI/actions/workflows/ci.yml)

![NEXUS incident investigation dashboard](docs/images/incident-investigation.png)

## Try two incidents

1. Start the dashboard and inject **Failed deployment**. Compare the payment service’s error rate and latency around the release marker.
2. Repeat with **Third-party dependency outage**. Check which service fails first. Compare the proposed action and the [payment runbook](backend/nexus/rag/corpus/rb-payment-oncall.md) with the [dependency runbook](backend/nexus/rag/corpus/rb-third-party-outage.md).

Every action runs inside the simulator. An operator must approve remediation.

## Pipeline and components

- **Simulator (`backend/nexus/simulation/`):** 9 services, synthetic logs, deployments, and 7 single-fault scenarios (`db_latency_spike`, `bad_deploy`, `memory_leak`, `traffic_surge`, `dependency_outage`, `api_error_explosion`, `cascading_failure`).
- **Detection and localization (`backend/nexus/ml/`):** Harmonic + AR(1) baseline detector with a k-of-n persistence gate, blame localization over the dependency graph, and **35** extracted incident features (`FEATURE_NAMES` in [backend/nexus/ml/features.py](backend/nexus/ml/features.py)).
- **Tools and orchestration (`backend/nexus/agent/`):** **9** registered read-only tools in [backend/nexus/agent/tools.py](backend/nexus/agent/tools.py), optional LLM narration (`auto | deterministic | openai | anthropic | ollama`), and human-approved simulated remediation.
- **Runbook retrieval (`backend/nexus/rag/`):** BM25 + TF-IDF / TruncatedSVD fused with Reciprocal Rank Fusion over [14 runbooks](backend/nexus/rag/corpus/). A [test](backend/tests/unit/test_engine.py) verifies that every reference document is indexed.
- **Persistence, API, and UI:** FastAPI backend with SQLite persistence and Server-Sent Events (SSE) updates; Next.js / React / TypeScript dashboard under `web/`.

## Run it

With Docker Compose (no API keys required; runs with the deterministic fallback):

```bash
docker compose up --build
```

Dashboard: `http://localhost:3000`. Health check: `http://localhost:8000/api/health`.

For local development (Python 3.11+, Node.js 22, Make):

```bash
make setup
make dev
```

## Reproduce a benchmark

The [27-episode report](docs/evaluation/quick-example.json) from [this CI run](https://github.com/aquasimp/NexusAI/actions/runs/52454749383) shows where the simulator struggled.

| Question | Result |
| --- | --- |
| Did the detector flag the incident? | 15 of 21 incidents |
| Did it raise a false alarm? | 0 of 6 clean episodes |
| Did it detect the fault, identify the correct service and cause, and recommend an accepted action? | 6 of 21 incidents |

The detector scored **0.83 F1**. Six missed incidents and nine incomplete or incorrect investigations left room for improvement. These are synthetic examples with only three seeds per fault.

From the repository root with your Python environment active, install the dependencies and run the checks.

```sh
cd backend
python -m pip install -r requirements-dev.txt
python -m pip install -e .
python -m pytest tests -q
python -m nexus.evaluation.runner --quick
```

The quick run covers three seeds for each of seven faults plus six clean episodes. Open `backend/data/eval_latest.json` to compare detection, localization and diagnosis. The backend workflow also publishes this file as the `quick-benchmark` artifact. For a larger run, use `python -m nexus.evaluation.runner --seeds 12 --clean 24` from `backend/`.

## Scope

Each synthetic incident has a single root cause. The pipeline follows a [fixed sequence of tools](backend/nexus/agent/orchestrator.py). The optional language model narrates findings. Retrieval uses lexical and SVD features. The [impact estimates](backend/nexus/agent/impact.py) assume revenue and session rates, so the results measure the simulator only.

The deterministic mode needs no provider account. Verify provider and model settings before enabling external narration.

## References

[System overview](docs/architecture/system-overview.md) · [Causal simulator](docs/architecture/causal-simulator.md) · [ML detection](docs/architecture/ml-detection.md) · [Benchmark harness](docs/evaluation/benchmark-harness.md) · [API entry point](backend/nexus/main.py) · [MIT license](LICENSE)
