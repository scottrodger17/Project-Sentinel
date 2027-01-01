# SR17 | Project Sentinel V8.2

![SR17 Sentinel Digital Solutions portfolio branding](docs/images/sr17-brand-banner.svg)

![Status](https://img.shields.io/badge/Status-In%20Development-00B8A9) ![Version](https://img.shields.io/badge/Version-V8.2-00E5D4) ![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi-555555) ![Focus](https://img.shields.io/badge/Focus-Cybersecurity-111827)

**A self-hosted cybersecurity monitoring and mini-SOC project built in an authorised home laboratory.**

> **Development status (January 2027):** V8.2 is under development in an isolated environment. The earlier V7.1 deployment remains the stable production baseline. Screenshots, demonstrations and metrics may contain simulated or historical data and must not be interpreted as live security findings.

## What is Sentinel?

Sentinel is my practical learning project combining networking, Python development, Linux administration, web interfaces and defensive cybersecurity. It brings network visibility, security events, incident investigation, system health and reporting into a unified dashboard, with a mobile-focused interface.

This **public repository is a sanitised portfolio**, not the production application or a deployable source distribution. It intentionally excludes operational source, credentials, internal network details, databases and private monitoring records.

## One device register across two screens

Device links used to stay in the browser where I made them. Build 203 R4 introduced a shared register so the desktop and phone can use the same links. I checked the linked devices on both screens after upgrading the Android app to Build 204.

The Build 205 R2 dashboard follows the app’s **Home**, **Devices** and **Alerts** layout. **More tools** opens the detailed investigation and diagnostics views. The dashboard shows separate refresh times for investigation reports and Raspberry Pi readings. These times tell me when the browser displayed a result. An investigation may have happened much earlier.

## What I tested

The dashboard showed different device totals on two screens. I traced one to saved inventory and the other to a read-only monitoring feed. I kept the sources separate, added freshness labels and tested how the app handles missing or inconsistent counts.

I also checked whether a session still worked after sign-out. The server reported the original test session signed out. A second session was signed out after 35 seconds without activity. [See the test evidence and remaining checks](docs/TESTING.md).

## SR17 visual identity

- **Neon teal:** `#00E5D4`
- **Graphite / black:** primary interface backgrounds
- **Metallic silver / white:** typography and shield identity
- **Design goal:** readable, professional desktop and Samsung mobile SOC experience

I tested the navigation and corrected text rendering in the native Samsung app. Wider layout testing continues. The following are illustrative design previews based on the current SR17 direction, **not live screenshots**. Actual screenshots will be added only after visual sign-off and privacy review.

## Dashboard previews

![SR17 incident dashboard illustrative preview](docs/images/sr17-incident-preview.svg)

![SR17 system health illustrative preview](docs/images/sr17-health-preview.svg)

These graphics demonstrate the intended teal/graphite appearance. The example figures are not live monitoring readings.

## Capability status

| Area | Status | Notes |
|---|---|---|
| Raspberry Pi hosting and private access | Established baseline | Existing homelab deployment |
| Dashboard and network topology | Build 205 R2 | Simple view for daily checks, topology available in More tools |
| Security events and incident investigation | Implemented in development | Some current records are explicitly simulated |
| System health | Development snapshots | On-demand measurements; not continuous live telemetry |
| Local security intelligence | In development | May be unavailable when protected APIs are not authenticated |
| Native Android app | Tested on Samsung | Kotlin and Jetpack Compose, with manual, idle and background locking |
| Network observations | Read-only bridge | Freshness shown separately from historical inventory |
| Daily SOC briefing | On demand | Report dates and stale-data warnings shown. Scheduled delivery is off |
| Live network discovery and alerts in V8.2 | Not yet enabled | Isolated-development safety restrictions remain active |
| Pi-hole DNS intelligence | Snapshot evidence | A ranking match indicates IP activity. Missing evidence leaves device usage unconfirmed |
| JARVIS assistant integration | Planned | Separate private project |
| Production V8.2 release | Not released | Requires backup, regression, security and mobile sign-off |

**Accuracy matters:** unavailable, simulated, historical and live data are distinguished. A zero event count does not guarantee that a network is safe.

## Technology and skills

Python, Flask, JavaScript, HTML, CSS, SQLite, Linux, Raspberry Pi, Git, PowerShell, Docker and Tailscale. The Android client uses Kotlin and Jetpack Compose. Pi-hole data comes from a manually captured snapshot.

## Architecture and security

The system is designed around monitoring, local storage, analysis, protected APIs and dashboard/mobile presentation. Development and production are separated; automatic containment and cloud AI are disabled.

- [Conceptual architecture](docs/ARCHITECTURE.md)
- [Security design and limitations](docs/SECURITY.md)
- [Testing and release gates](docs/TESTING.md)
- [Development roadmap](docs/ROADMAP.md)

## Portfolio evidence

The repository documents system design, testing practices, debugging, risk management and the decision to keep private infrastructure data out of public version control. Demonstration images will be added only after review for sensitive information.

## Development approach

Built through hands-on lab configuration, troubleshooting, programming and AI-assisted development. This is an educational project, **not an independently audited enterprise security product**.

## Author

**Scott Rodger** — HNC Cyber Security student and aspiring cybersecurity analyst / IT professional.

[GitHub profile](https://github.com/scottrodger17)

---

**SR17 — Build. Secure. Learn. Evolve.**
