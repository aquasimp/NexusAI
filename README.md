# NEXUS AI

An incident-investigation lab with nine simulated services. Inject a fault, follow the changes in latency and error rates, and compare the investigator’s diagnosis with the service that actually failed. A human approves an intervention before the simulator applies it.

![NEXUS incident investigation dashboard](docs/images/incident-investigation.png)

## Run the lab

With Docker and Compose installed, run this from the repository root.

```bash
docker compose up --build
```

Open the [dashboard](http://localhost:3000). The [API health endpoint](http://localhost:8000/api/health) is a quick way to check the backend. The default investigation uses local models and retrieval.

## Follow one incident

1. Start a scenario and watch the downstream services as the injected fault propagates.
2. Inspect the anomaly evidence and the ranked list of suspected services. Detection, localisation and fault classification are separate steps.
3. Review the proposed runbook, approve an intervention and watch subsequent telemetry for recovery.

The simulator generates the telemetry and supplies the ground truth. Results describe this environment. The [simulator design](docs/architecture/causal-simulator.md) explains the dependency model, and the [detection notes](docs/architecture/ml-detection.md) describe how the baseline is fitted.

## Reproduce the evaluation

The repository’s recorded run covered **108 simulated episodes**: 12 seeds for each of seven fault scenarios and 24 clean episodes. In 60 localisation cases the true service was among the top three candidates 53 times. Fault classification uses a separate seed-grouped evaluation. The [benchmark guide](docs/evaluation/benchmark-harness.md) explains the denominators and splits.

For local development, use Python 3.11+, Node.js and Make. Run `make setup` once, then `make dev`. With the backend virtual environment active, run these from `backend/`:

```bash
python -m pytest tests
python -m nexus.evaluation.runner --quick
python -m nexus.evaluation.runner --seeds 12 --clean 24
```

[API entry point](backend/nexus/main.py) · [Evaluation runner](backend/nexus/evaluation/runner.py) · [Architecture](docs/architecture/system-overview.md) · [MIT license](LICENSE)
