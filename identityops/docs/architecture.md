# Architecture

```mermaid
flowchart LR
 HR[HR / operator] --> API[FastAPI lifecycle API]
 API --> Policy[Allow-listed role policy]
 API --> DB[(Relational database)]
 API --> Audit[Audit event history]
 Admin[Access reviewer] --> Review[Access review endpoint]
 Scheduler[Expiry scan job] --> API
```

The policy catalogue is deterministic; LLMs are not used to authorize access. The demo records expiry metadata only and never stores secrets. Production integration should connect an enterprise IdP/IGA platform, HR source, secrets vault, certificate authority, SIEM and managed database.
