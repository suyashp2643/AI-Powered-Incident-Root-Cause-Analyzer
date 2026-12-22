# Architecture

```mermaid
flowchart LR
  M[Monitoring / log forwarder] --> I[FastAPI event ingestion]
  I --> C[Deterministic correlation]
  C --> S[(Incident state)]
  S --> D[Evidence-based diagnosis]
  D --> R[Runbook retrieval]
  O[Operator] --> A[Approval gate]
  A --> X[Allow-listed recovery simulator]
  X --> V[Health verification]
  V --> S
  D -. optional advisory .-> L[LLM explanation adapter]
```

Correlation uses service + correlation key and a five-minute event gap. Runbook matching is deterministic keyword overlap. The optional LLM explains collected evidence only; it cannot authorize or execute actions. Remediation is simulated and allow-listed. Production use requires durable storage, authenticated operators, ITSM/change integration, and a hardened execution runner.
