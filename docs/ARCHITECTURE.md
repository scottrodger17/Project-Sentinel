# SR17 Sentinel — Conceptual Architecture

> Portfolio diagram only. This is not a map of the real production network.

## Layers

| Layer | Responsibility | V8.2 status |
|---|---|---|
| Data collection | Authorised device discovery, event ingestion and host measurements | Production baseline exists; V8.2 active scanning disabled in isolated development |
| Storage | Local event and investigation records | Development data includes simulations |
| Intelligence | Event correlation, investigation and daily reports | Integration and access validation ongoing |
| API | Authenticated, restricted application endpoints | Protected routes may return HTTP 403 without appropriate authorisation |
| Presentation | Desktop web dashboard and native Kotlin Android app | Samsung walkthrough passed, broader layout testing pending |
| Private connectivity | Restricted remote dashboard access | Existing Tailscale-based homelab approach |
| Recovery | Backups, validation and rollback | Required before production promotion |
| Additional sources | Pi-hole DNS data and JARVIS assistant | Manual DNS snapshots available. JARVIS integration remains separate |

## Conceptual flow

```mermaid
flowchart TD
  A[Saved inventory] --> D[Authenticated Flask APIs]
  B[Read-only monitoring bridge] --> D
  C[Manual DNS snapshot] --> D
  E[Event records] --> F[Local analysis and briefings]
  F --> D
  D --> G[Desktop dashboard]
  D --> H[Native Android app]
```

## Development isolation

V8.2 is being validated separately from the stable V7.1 production deployment. Development restrictions prevent unapproved production writes, scanning, notifications, cloud AI and automatic containment.

This description intentionally excludes hostnames, addresses, credentials, private device inventories and operational deployment instructions.
