# Nudgarr Wiki

> **Because RSS sometimes needs a nudge.**

Nudgarr keeps your Radarr and Sonarr libraries improving automatically — scheduling searches for missing content and quality upgrades so you don't have to.

---

## What is Nudgarr?

Nudgarr is a self-hosted Docker application that sits alongside your existing Radarr and Sonarr instances and periodically triggers searches on your behalf. It handles two distinct jobs:

- **Cutoff Unmet** — finds items in Radarr/Sonarr's Wanted → Cutoff Unmet queue and triggers a search for a better quality version
- **Backlog Nudges** — searches missing movies and episodes that have never been grabbed, with configurable age filtering and per-app caps

Nudgarr respects your indexers. Searches are rate-limited by configurable cooldowns, batch sizes, sleep timers, and jitter. Items already downloading are silently skipped so they never consume a search slot.

---

## Pages

| Page | What it covers |
|------|----------------|
| [Setup & Configuration](Setup-and-Configuration) | Docker Compose, environment variables, first run |
| [Settings Reference](Settings-Reference) | Every setting explained |
| [How Nudgarr Works](How-Nudgarr-Works) | Sweep lifecycle, cooldowns, scheduling |
| [Per-Instance Overrides](Per-Instance-Overrides) | Independent settings per instance for multi-instance setups |
| [Tag & Quality Profile Filters](Tag-and-Quality-Profile-Filters) | Excluding items from sweep by tag or quality profile |
| [Radarr & Sonarr Backlog](Radarr-and-Sonarr-Backlog) | Backlog Nudge feature in depth |
| [Exclusions](Exclusions) | Excluding titles from future searches |
| [Notifications (Apprise)](Notifications) | Push notification setup and supported services |
| [FAQ & Troubleshooting](FAQ-and-Troubleshooting) | Common questions and fixes |
| [Glossary](Glossary) | Key terms used throughout the UI and docs |

---

## Quick facts

| | |
|---|---|
| **Current version** | v4.0.0 |
| **Docker Hub** | `mmagtech/nudgarr:latest` |
| **GHCR** | `ghcr.io/mmagtech/nudgarr:latest` |
| **Default port** | 8085 |
| **Default schedule** | Every 6 hours (`0 */6 * * *`) |
| **Data file** | `/config/nudgarr.db` (SQLite) |

---

## Getting help

- **Bugs and feature requests** — open an issue on GitHub
- **Security vulnerabilities** — see `SECURITY.md` in the repo root
