# SR17 Sentinel — Testing and Release Assurance

## January 2027 development checkpoint

| Check | Evidence | Scope |
|---|---|---|
| Shared device register | The owner confirmed matching links on the PC and Samsung phone after the Android update | One household and one handset |
| Android 204 | 27 JVM tests passed. An emulator accepted the update over 203 and started at sign-in | Post-login emulator screens used synthetic data |
| Dashboard 205 | Candidate and preview checks confirmed shared register continuity. The owner subsequently confirmed R2 was working | Isolated development only |
| Refresh handling | Browser fixtures exercised separate SOC and hardware timestamps, missing results and logout | Browser-local refresh time does not establish the age of the underlying measurement |
| Recovery | Verified software archive and private server snapshot. Simulated failures restored the dashboard file | A complete restore rehearsal remains outstanding |

## December 2026 development checkpoint

| Check | Evidence | Scope |
|---|---|---|
| Android helper logic | 23 JUnit tests passed | Includes missing metrics, invalid totals, freshness and logout response handling |
| Samsung walkthrough | Sign-in, manual lock, idle lock and background lock passed | One physical phone |
| Session invalidation | Original test session returned signed out after logout | Separate authenticated development session |
| Inactivity | Signed out after 35.1 seconds idle | Configured timeout 30 seconds. Exact boundary unmeasured |
| Recovery | Source and APK checksums verified | Full restore rehearsal pending |

The mobile tests and server checks were independent. Remaining work includes offline recovery, landscape layout, large text and reconciling individual device records.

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
