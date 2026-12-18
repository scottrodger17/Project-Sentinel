# SR17 Sentinel — Testing and Release Assurance

## Prior development evidence

Earlier checkpoints included endpoint access tests, anonymous access rejection, syntax and asset checks, incident workflow checks, database validation, mobile acceptance checks and backup/checksum verification.

These are **historical development results**, not proof that V8.2 is production-ready.

## Current V8.2 validation

- Development is isolated from the V7.1 production baseline.
- Frontend CSS and layout changes require **rendered desktop and Samsung visual verification**, not just successful file writes or HTTP responses.
- Check navigation/hamburger menu, responsive width, card layout, map visibility and table overflow.
- Check authenticated API responses and avoid bypassing 403 protections.
- Confirm simulated investigations are labelled and unavailable metrics are not represented as zero or live.
- Confirm interactive network topology and threat map continue to work.
- Verify backup/rollback procedures before any release change.

## Production promotion gates

1. Approve SR17 branding and visual layouts on desktop and mobile.
2. Validate real monitoring data, event sources, incident workflows and daily briefings.
3. Test authentication, session expiry, API permissions and error states.
4. Run regression and security checks; verify network/notification safety settings.
5. Create and verify V7.1 and V8.2 backups with rollback plan.
6. Obtain explicit approval before switching production traffic or services.
7. Perform post-release desktop, mobile and alert acceptance checks.

## Evidence

Detailed test logs and operational screenshots are kept private. Public evidence will use reviewed, sanitised screenshots and clear timestamps. No production release claim is made for V8.2.
