# SR17 Sentinel — Security and Privacy

## Objectives

Protect access to private monitoring information, preserve event integrity, maintain recoverable checkpoints and avoid unsafe automated actions.

## Controls and design principles

- Authenticated endpoints and session management; access control must be validated for each release.
- Local-first event processing and restricted private connectivity.
- Separate V8.2 development environment and stable V7.1 production baseline.
- Backups, checksums and rollback checkpoints before significant changes.
- No automatic containment or cloud AI in the current isolated development environment.
- No unauthorised network scanning, notifications or production database writes during V8.2 development.
- Explicit labelling of simulated, historical, unavailable and live data.

## Known limitations

- V8.2 has **not** completed production security sign-off.
- Protected endpoints may return 403 until the expected authentication and authorisation flow is satisfied; bypassing protection is not a fix.
- Monitoring coverage cannot guarantee detection of every threat or discovery of every device.
- A historical snapshot is not a continuous live measurement.
- A native Android production release and Pi-hole/JARVIS integration remain future work.
- Independent audit, full recovery exercise and long-duration reliability testing remain outstanding.

## Public repository boundaries

**Do not publish:** secrets, tokens, private hostnames/IPs, MAC addresses, device inventories, incident logs, raw screenshots showing identifiers, databases, backup archives or operational configuration.

This repository contains sanitised documentation only. The absence of public source is intentional and should not be interpreted as a complete open-source release.
