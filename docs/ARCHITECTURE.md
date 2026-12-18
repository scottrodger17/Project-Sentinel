# SR17 Sentinel — Conceptual Architecture

> Portfolio diagram only. This is not a map of the real production network.

## Layers

| Layer | Responsibility | V8.2 status |
|---|---|---|
| Data collection | Authorised device discovery, event ingestion and host measurements | Production baseline exists; V8.2 active scanning disabled in isolated development |
| Storage | Local event and investigation records | Development data includes simulations |
| Intelligence | Event correlation, investigation and daily reports | Integration and access validation ongoing |
| API | Authenticated, restricted application endpoints | Protected routes may return HTTP 403 without appropriate authorisation |
| Presentation | Desktop web dashboard and responsive Samsung view | SR17 rebrand and layout testing ongoing |
| Private connectivity | Restricted remote dashboard access | Existing Tailscale-based homelab approach |
| Recovery | Backups, validation and rollback | Required before production promotion |
| Future integration | Pi-hole DNS data and JARVIS assistant | Not connected to V8.2 |

## Conceptual flow

```text
Authorised homelab devices / Raspberry Pi
                |
       Monitoring and snapshots
                |
        Local event storage
                |
       Correlation and reports
                |
     Authenticated Flask APIs
                |
      Desktop + mobile web UI

Future: Pi-hole DNS intelligence + JARVIS
```

## Development isolation

V8.2 is being validated separately from the stable V7.1 production deployment. Development restrictions prevent unapproved production writes, scanning, notifications, cloud AI and automatic containment.

This description intentionally excludes hostnames, addresses, credentials, private device inventories and operational deployment instructions.
