# SRE & IAM Automation Lab

Two focused engineering projects built around operational problems relevant to IAM production support, Site Reliability Engineering, and AIOps.

## Projects

### 1. OpsTrace — Incident Correlation & Controlled Recovery
Root project (`app/`, `tests/`): ingests service events, correlates related symptoms, retrieves runbook guidance, and supports one-time approval-gated simulated remediation with post-action verification. Optional LLM explanation is advisory; deterministic logic controls actions.

### 2. IdentityOps — IAM Lifecycle & Access Governance
See [identityops/README.md](identityops/README.md): employee joiner/mover/leaver workflows, role-based access grants, service identity credential expiry, certificate inventory, access reviews, and audit events.

## Local setup

OpsTrace:
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

IdentityOps (separate terminal):
```bash
cd identityops
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```

API docs: OpsTrace at http://127.0.0.1:8000/docs; IdentityOps at http://127.0.0.1:8001/docs.

## Engineering boundaries

These are local portfolio reference implementations, not production Amex systems. OpsTrace remediation is simulated and allow-listed. IdentityOps records credential/certificate metadata but does not store secrets or connect to a real identity provider. Production use would require authenticated operators, enterprise IdP/IGA integration, ITSM/change controls, hardened execution, managed storage, and operational security review.

## Validation

Run root tests with `python -m pytest -q`. Project-specific tests are included in each project folder. GitHub Actions runs the root test suite on pushes and pull requests.
