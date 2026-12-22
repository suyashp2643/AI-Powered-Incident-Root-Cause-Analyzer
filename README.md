# OpsTrace

Incident correlation and controlled recovery engine for SRE operations.

This repository contains the source for a portfolio reference implementation that ingests structured health events, groups related symptoms, retrieves runbook guidance, and supports approval-gated simulated remediation. Incident correlation and action authorization are deterministic; an optional LLM explanation adapter is advisory only.

## Features
- FastAPI event ingestion and incident timeline
- Service + correlation-key event grouping
- Evidence-backed runbook matching
- Allow-listed remediation with one-time approval token
- Post-remediation health verification
- Prometheus metrics
- Optional OpenAI-compatible LLM explanation endpoint
- Pytest coverage and GitHub Actions CI

## Run
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Open http://127.0.0.1:8000/docs.

## Demo
1. POST /events
2. GET /incidents
3. GET /incidents/{id}/diagnosis
4. POST /incidents/{id}/remediation/approve
5. POST /incidents/{id}/remediation/execute
6. POST /incidents/{id}/verify
7. GET /metrics

## Optional LLM explanation
Set LLM_BASE_URL, LLM_API_KEY and LLM_MODEL, then call GET /incidents/{id}/diagnosis/ai. The LLM cannot authorize or execute remediation.

## Safety boundary
Remediation is simulated and restricted to a fixed allow-list. No arbitrary shell commands or production infrastructure are executed. A production deployment requires authenticated operator identity, ITSM/change integration, durable storage, and a hardened runner.

See docs/architecture.md and docs/incident-model.md.
