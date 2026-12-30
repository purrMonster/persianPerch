# Changelog

Releases of persianPerch. Each one is an image, `ghcr.io/purrmonster/persian-perch:<version>`, published by
`.github/workflows/release.yml` from a `v<version>` tag; the fleet pins it by tag and digest. The reasons behind
every change are in [runbook.md](runbook.md), by date.

## [Unreleased]

## [0.3.0] - 2026-12-30

A new look and one new page. Senses, alerts, settings and the database are as in 0.2.1, so going back to it is safe.
kitten is unchanged and stays 0.2.0.

- A new look, shared with the other purrBrews apps (docs/06, ADR 0014): one warm light, glass cards, Figtree. The overview is
  a cat tree: a branch per node, a bead per app, and the cat sits where something needs a look. It shows one such
  thing at a time, with Acknowledge; "Show next" goes on to the next.
- New page `/senses`, "Everything perch watches": the whole list, alerts, backups, endpoints, disks, home and outside, which were
  on the overview. CPU, RAM and disk with their history are on each node's page only; the 24 h lines are gone.
- A state is a glyph and a word; red, amber, green and blue are gone.

## [0.2.1] - 2026-12-26

A security fix. kitten is unchanged and stays 0.2.0.

- The Acknowledge reply from the page escapes the litter's name. It comes from a kitten's report and used to go
  into the htmx answer as raw HTML (#21).

## [0.2.0] - 2026-12-25

perch reads the fleet as it is since its 2026-11 rebuild. Not deployed yet: this is the first version that can be.

- Reads the fleet's layout since its 2026-11 rebuild (`stacks/<group>/<app>`, `nodes/<node>`). **0.1.0 finds no nodes
  in it.** A checkout in another shape is an error, not an empty fleet.
- roastery left the fleet: a node, app or backup job the fleet repo no longer has is forgotten, and a sleeper is
  expected awake only when the repo has a timer that wakes it.
- An app that was never started shows "not started yet" and pushes nothing, until perch has seen it run once.
- The pages have a new look: cool neutrals, Fira fonts served by perch, a verdict in the overview's title, nodes as
  comparable rows, and failed nights that stand out on groom (docs/06, ADR 0013).
- kitten watches Paperless's consume folder on grinder (was percolator).

## [0.1.0] - 2026-10-14

The first release: everything built in M0–M6, ready for its first deployment on cellar. It has not met the live
fleet yet. 0.x until `integration/ROLLOUT.md`'s drills pass; 1.0.0 after a week with no false hiss.

### What it does

- **perch** watches the purrBrews fleet and never changes it: one page shaped like the fleet repo (catTree), live
  state and history (scentTrail), body-language severity rolled up app → node → fleet.
- **Senses:** purr (Komodo: containers, node vitals, vitals history), groom (backups, from the recorder's records),
  glare (Gatus), disks (Scrutiny), binocs (the tunnel, speedtest-tracker, newer releases of pinned images), pounce
  (file names on the nodes, from kitten), whiskers (Home Assistant over a WebSocket, read only).
- **meow** pushes to ntfy (a hiss also to ntfy.sh), one push per incident (litter), quiet hours and a morning
  digest; Acknowledge from the page or from a push's signed, single-use link. **nineLives** pings healthchecks.io.
- **kitten**, the per-node agent (Linux systemd unit, roastery Scheduled Task): heartbeat, backup records, pounce.

### Changed since the last commit before the release (2026-10-14 repass)

- Follows the rebuilt fleet (`72e3f7b`): binocs compares `tag@digest` pins, pounce sees reviewed deploys
  (`.git/HEAD`), the Gatus account is `sphynx`, `integration/` keeps only what goes on the nodes.
- A Scrutiny threshold failure with SMART passing is a tailFlick, not a hiss.
- scrub masks quoted values whole, JSON-style keys and Google OAuth tokens in log tails.
- windowsill's app is split into modules; no route or page changed.
- `/healthz` reports the release (`version`).
- CI on every push and pull request: ruff, pytest, kitten on 3.13 and 3.14, gitleaks over every commit, the image
  built and started.
