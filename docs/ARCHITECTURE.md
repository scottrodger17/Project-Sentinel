# Sentinel - Conceptual Architecture

## System layers

| Layer | Responsibility |
|---|---|
| Collection | Network discovery and security event monitoring |
| Storage | Local SQLite databases |
| Analysis | Event correlation, prioritisation and reporting |
| Investigation | Incident management and audit history |
| Presentation | Flask web dashboard |
| Mobile | Native Android application |
| Connectivity | Restricted private remote access |
| Recovery | Encrypted backups and integrity checks |

## Conceptual data flow

    Network and infrastructure
                |
                v
    Monitoring and collection
                |
                v
    Local database storage
                |
                v
    Security intelligence and investigation
                |
                v
    Protected application interfaces
             /     \
            v       v
    Web dashboard   Android application

## Supporting services

- DNS monitoring and filtering through Pi-hole
- Scheduled security reporting
- Infrastructure health monitoring
- Private remote connectivity
- Backup and recovery processes

This diagram represents the conceptual architecture rather than an exact production network topology.

Network addresses, hostnames, credentials and device identifiers are intentionally excluded.