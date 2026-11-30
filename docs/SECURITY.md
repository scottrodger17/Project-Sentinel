# Sentinel - Security Design

## Security objectives

- Protect access to monitoring information.
- Restrict administrative actions.
- Reduce unnecessary exposure of services.
- Preserve security event and investigation history.
- Maintain recoverable development checkpoints.

## Implemented controls

| Control | Purpose |
|---|---|
| Authentication | Restrict protected application access |
| Session expiry | Reduce unattended session exposure |
| CSRF protection | Protect supported administrative actions |
| Private connectivity | Restrict remote network access |
| Local processing | Reduce unnecessary external data transfer |
| Encrypted archives | Protect recovery packages |
| Integrity checks | Detect backup corruption or unexpected changes |

## Operational restrictions

Automatic network containment is disabled.

Cloud AI analysis is disabled.

The platform is intended for authorised monitoring within a personal laboratory.

## Known limitations

- The system has not undergone an independent security audit.
- Full disaster recovery has not been demonstrated end to end.
- Session management has limitations associated with signed client cookies.
- The Android release is a development build.
- Network discovery does not guarantee complete device visibility.
- Monitoring cannot guarantee detection of every security threat.

## Public disclosure policy

Production credentials, private network information, security databases, logs and recovery archives are excluded from this public showcase.