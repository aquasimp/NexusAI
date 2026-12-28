# NEXUS AI

NEXUS AI simulates a nine-service system, injects reproducible faults, and runs a staged incident-investigation pipeline over the resulting telemetry and logs. Detection, service localization, root-cause classification, runbook retrieval, and remediation approval are separated so each step can be inspected against the simulator's ground truth.

![NEXUS incident investigation dashboard](docs/images/incident-investigation.png)

## Design motivation

Evaluating incident-response logic on live production systems is noisy and risky. This lab pairs a causal queueing simulator with statistical anomaly detection, a scikit-learn root-cause ranker, lexical runbook retrieval, and a human-in-the-loop approval gate so operators and developers can trace what fired, why a service was blamed, and whether a simulated action restored health.

## Pipeline and components

- **Simulator (`backend/nexus/simulation/`):** 9 services, synthetic logs, deployments, and 7 single-fault scenarios (`db_latency_spike`, `bad_deploy`, `memory_leak`, `traffic_surge`, `dependency_outage`, `api_error_explosion`, `cascading_failure`).
- **Detection and localization (`backend/nexus/ml/`):** Harmonic + AR(1) baseline detector with a k-of-n persistence gate, blame localization over the dependency graph, and **35** extracted incident features (`FEATURE_NAMES` in [backend/nexus/ml/features.py](backend/nexus/ml/features.py)).
- **Tools and orchestration (`backend/nexus/agent/`):** **9** registered read-only tools in [backend/nexus/agent/tools.py](backend/nexus/agent/tools.py), optional LLM narration (`auto | deterministic | openai | anthropic | ollama`), and human-approved simulated remediation.
- **Runbook retrieval (`backend/nexus/rag/`):** BM25 + TF-IDF / TruncatedSVD fused with Reciprocal Rank Fusion over **10** markdown runbooks in `backend/nexus/rag/corpus/`.
- **Persistence, API, and UI:** FastAPI backend with SQLite persistence and Server-Sent Events (SSE) updates; Next.js / React / TypeScript dashboard under `web/`.

## Run it

With Docker Compose (no API keys required; runs with the deterministic fallback):

```bash
docker compose up --build
```

Dashboard: `http://localhost:3000`. Health check: `http://localhost:8000/api/health`.

For local development (Python 3.11+, Node.js, Make):

```bash
make setup
make dev
```

From the repository root with your Python environment active, or inside `backend/`:

```bash
python -m pytest backend/tests -q
cd backend && python -m nexus.evaluation.runner --quick
cd backend && python -m nexus.evaluation.runner --seeds 12 --clean 24
```

`make eval` runs the 12-seeds-per-scenario + 24-clean-episode benchmark locally (`--quick` is a smoke check matching CI).

## Limitations

- **Simulated data only:** Telemetry, logs, and ground-truth labels come from the built-in simulator. Results reflect this synthetic environment, not production outages.
- **One fault at a time:** Scenarios inject a single root fault per episode (`scenarios.py`), without overlapping incidents.
- **Fixed tool sequence:** Although [backend/nexus/agent/llm.py](backend/nexus/agent/llm.py) includes provider adapters, [backend/nexus/agent/orchestrator.py](backend/nexus/agent/orchestrator.py) executes a deterministic sequence of 7 tool calls (`search_logs` twice, `get_deployments`, `get_topology`, `query_metrics`, `search_runbooks`, `compare_windows`) rather than letting an LLM drive a tool-calling loop.
- **Missing corpus runbooks:** `scenarios.py` lists 14 `gold_docs`, but 4 are absent from `backend/nexus/rag/corpus/`: `rb-cascade-containment`, `rb-config-rollback`, `rb-jvm-gc`, and `rb-payment-oncall`.
- **Lexical retrieval only:** Runbook search uses BM25 + TF-IDF/SVD (no embeddings or vector database).
- **Assumed dollar impact:** Revenue-at-risk and affected-user numbers in [backend/nexus/agent/impact.py](backend/nexus/agent/impact.py) rely on hardcoded constants (`REVENUE_PER_REQ`, `ASSUMED_SESSION_REQS = 7.5`) rather than measured business data.
- **No committed benchmark artifact:** No saved evaluation JSON is checked into git; run `make eval` to generate metrics for the current commit.
- **Unverified default Anthropic model ID:** [backend/nexus/config/settings.py](backend/nexus/config/settings.py) defaults `anthropic_model` to `claude-sonnet-5`; without API keys `llm_provider = "auto"` uses the deterministic analyst fallback.

## References

[System overview](docs/architecture/system-overview.md) · [Causal simulator](docs/architecture/causal-simulator.md) · [ML detection](docs/architecture/ml-detection.md) · [Benchmark harness](docs/evaluation/benchmark-harness.md) · [API entry point](backend/nexus/main.py) · [MIT license](LICENSE)
