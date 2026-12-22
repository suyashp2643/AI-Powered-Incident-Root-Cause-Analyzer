# Incident model

An incident groups events sharing a service and correlation key within a five-minute gap. The incident retains event IDs, lifecycle state, a timeline, and remediation outcome.

Diagnosis returns event counts, critical-event count, a hypothesis, runbook ID, retrieval score, recommended action, and evidence event IDs. The hypothesis is not a definitive root-cause claim.

Lifecycle: open → mitigated → resolved, or open → mitigated → investigating if post-action verification fails.
