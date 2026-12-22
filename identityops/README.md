# IdentityOps — IAM lifecycle and access governance automation

A small IAM operations reference service demonstrating employee joiner/mover/leaver workflows, role-based access grants, service-identity credential expiry tracking, certificate inventory, and auditable access reviews.

## Run
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```
Open http://127.0.0.1:8001/docs.

## Workflows
- POST /employees — onboard an employee and grant initial role.
- POST /employees/{id}/grants — grant an allow-listed role.
- POST /employees/{id}/move — revoke old grants and assign new role.
- POST /employees/{id}/offboard — deactivate identity and revoke active grants.
- POST /service-identities and POST /certificates — track non-human identities and certificate metadata.
- GET /operations/expiring — list expiring credentials/certificates.
- GET /access-reviews — review active grants.
- GET /audit-events — inspect audit history.

## Security boundary
This is a local reference implementation, not a production IAM provider. It stores expiry metadata only, never credentials or private keys. Production deployment requires OIDC authentication, authorization enforcement, vault integration, database migrations, and external IdP/IGA integration.
