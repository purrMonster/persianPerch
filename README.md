# persianPerch

[![ci](https://github.com/purrMonster/persianPerch/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/purrMonster/persianPerch/actions/workflows/ci.yml)
[![release](https://github.com/purrMonster/persianPerch/actions/workflows/release.yml/badge.svg)](https://github.com/purrMonster/persianPerch/actions/workflows/release.yml)
[![latest release](https://img.shields.io/github/v/release/purrMonster/persianPerch?sort=semver)](https://github.com/purrMonster/persianPerch/releases/latest)
[![image](https://img.shields.io/badge/ghcr.io-purrmonster%2Fpersian--perch-2496ED?logo=docker&logoColor=white)](https://github.com/orgs/purrMonster/packages/container/package/persian-perch)
![python](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![read-only](https://img.shields.io/badge/fleet%20access-read--only-success)

> **Breed + Feline Behavior** · *Unified Watcher* · a purrBrews custom application

One private place that shows the whole purrBrews fleet in the shape of its repo, with live
state and history: containers and node vitals (**purr**), filesystem drops (**pounce**),
smart-home events (**whiskers**), endpoints and the outside web (**glare** / **binocs**),
and every backup (**groom**). Severity speaks body language: **slowBlink**, **earTwitch**,
**tailFlick**, **hiss**.

Status: **0.3.0** (2026-12-30) is the latest release, `ghcr.io/purrmonster/persian-perch:0.3.0`; the fleet's compose file
names the version it runs. 0.2.0 was the first to read the fleet's layout since its November rebuild;
[CHANGELOG.md](CHANGELOG.md) has what changed. The drills against a real Komodo, Gatus, Scrutiny and Home Assistant
are in [ROLLOUT.md](integration/ROLLOUT.md), and the runbook's Backlog has the live status.

Tests (containers only, on roastery): `powershell -ExecutionPolicy Bypass -File scripts\test.ps1`.
On GitHub, `.github/workflows/ci.yml` runs the Linux part on every push and pull request; a `v*` tag publishes the
image `ghcr.io/purrmonster/persian-perch` ([CHANGELOG.md](CHANGELOG.md), `release.yml`).

| Doc | What it's for |
|---|---|
| [runbook.md](runbook.md) | Dated decisions and progress, newest first; the Backlog is the live status |
| [AGENTS.md](AGENTS.md) | Rules for every AI agent working here, including how to update the runbook |
| [CLAUDE.md](CLAUDE.md) | Project context: the owner, the fleet, the names, where things are |
| [docs/01-ideation.md](docs/01-ideation.md) | Why it exists, the senses, the names, principles, parked ideas, open questions |
| [docs/02-design-plan.md](docs/02-design-plan.md) | Architecture, data model, each sense in detail, alerts, UI, security, failure modes |
| [docs/03-dev-plan.md](docs/03-dev-plan.md) | Stack, layout, `PERCH_*` settings, milestones M0–M6, tests, risks, decisions needed |
| [docs/04-build-prompt.md](docs/04-build-prompt.md) | The prompt for a separate session to build v1 autonomously |
| [mockups/index.html](mockups/index.html) | Four UI mockups (the 2026-10 look): perch overview, catTree, groom, scentTrail |

## Names at a glance

| Name | What |
|---|---|
| **perch** | the core service (on cellar) |
| **windowsill** | its web UI |
| **catTree** | the repo-shaped directory view: fleet → node → app |
| **scentTrail** | the event store and timeline |
| **purr · pounce · whiskers · glare · binocs · groom** | the senses (watcher modules) |
| **kitten** | the small agent on each node |
| **meow** | alerts (ntfy, email) |
| **litter** | the events of one incident, alerted once |
| **nineLives** | the outside heartbeat that watches the watcher |

## How this was built

Claude Code wrote most of this code, working from the specs and the rules in [AGENTS.md](AGENTS.md) that I set. Nothing reached `main` without my review and merge.
