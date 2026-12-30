# persianPerch — project context

**persianPerch** (Breed + Feline Behavior) is the **unified watcher** of **purrBrews**, the
owner's self-built home tech ecosystem. It's one private web page, shaped like the fleet's
repo, that shows everything the fleet does, live and with history: containers and node
vitals, backups, disks, endpoints, filesystem drops and smart-home events. It only watches;
it never changes anything.

## The owner

- Jyotirmoy, called **barista** in the fleet (also the ops user on every node).
- Comfortable with Docker and configs, learning as he goes on code and hardware.
- Wants detailed answers with reasoning, a dated record of every decision, and to stay
  in control: nothing happens to the fleet without his go-ahead.

## The fleet it watches

| Node | IP | Role |
|---|---|---|
| sieve | 192.168.1.10 | network: Pi-hole, Unbound, cloudflared, ntfy, Gatus, NetAlertX, Speedtest Tracker |
| percolator | 192.168.1.11 | ingress + identity (Traefik, Authelia, LLDAP) and daily apps |
| cellar | 192.168.1.12 | ops hub: Komodo Core, Scrutiny hub, the restic repository and dump store, backup timers, Home Assistant; **persianPerch will run here** |
| mochaPot | 192.168.1.13 | Music Assistant, the wall screen, second Pi-hole |
| grinder | 192.168.1.14 | photos, files, documents (Immich, OpenCloud, Paperless); automation and AI (n8n, pgvector, LiteLLM, Open WebUI, …) |

roastery, the Windows workstation, is **out of the fleet** since 2026-11-16 (the fleet's `docs/hardware.md`).

- Defined in **purrbrews-containers** (public: `github.com/purrMonster/purrbrews-containers`):
  `nodes/<node>/node.conf`, each app's folder `stacks/<group>/<app>/` (`docker-compose.yml`, `backup`,
  `firewall`, `README.md`), and `stacks/fleet.env`. Nodes only **fetch** `main`; the owner deploys a reviewed
  full commit with `scripts/fleet.py deploy` (since 2026-10-12, the checkout is then a detached
  HEAD). Its dated `runbook.md` is the fleet's decision log.
- Every node runs its own Traefik; **Authelia** on percolator is the single login.
- Backups: every node dumps its databases and backs up files nightly into **restic** on
  cellar, then cellar copies the repository to **Google Drive**
  (encrypted). Alerts go to **ntfy** on sieve. Remote access is over **Tailscale**.

## Names (purrBrews taxonomy)

- Custom apps: `[Cat Breed/Coat] + [Function or Coffee Drink]`, alliterative camelCase:
  **tabbyTally** (finance), **caliCortado** (second brain), **persianPerch** (watcher).
- persianPerch senses: **purr** (containers, vitals), **pounce** (filesystem), **whiskers**
  (smart-home), **glare** (endpoints), **binocs** (external web/APIs), **groom** (backups).
- Its parts: **perch** (core), **windowsill** (web UI), **catTree** (repo-shaped view),
  **scentTrail** (events + timeline), **kitten** (per-node agent), **meow** (alerts),
  **litter** (one incident's events), **nineLives** (outside heartbeat).
- Severity is body language: **slowBlink** (OK), **earTwitch** (notice), **tailFlick**
  (warn), **hiss** (critical). Worst-of rollup: app → node → fleet.
- Networks (future): **espressoLane** (core), **catnipCorner** (IoT), **decaf** (guest).

## Where things are

- This folder: `C:\Users\jyotirmoyc\Desktop\Projects\persianPerch` on roastery (rebuilt 2026-10;
  agents may also work in a cloud clone: the rules are the same).
- The spec: `docs/01-ideation.md`, `docs/02-design-plan.md`, `docs/03-dev-plan.md`,
  `mockups/` (four HTML views). The build brief: `docs/04-build-prompt.md`.
- Decisions and progress: [`runbook.md`](runbook.md) (dated, newest first) and
  `docs/adr/` for choices between real alternatives.
- **Rules for every agent, including how to update the runbook: [`AGENTS.md`](AGENTS.md).**

## Ground rules (in short; the full set is in AGENTS.md)

1. **Write only inside this folder** unless the owner explicitly says otherwise.
2. **Don't touch the fleet** (no SSH, API calls, deploys) without the owner's go-ahead;
   build against fakes and fixtures. Integration with purrbrews-containers is prepared as
   files in `integration/`, never applied directly.
3. **No secrets and no real domain in any file.** Use `${DOMAIN}`; fixtures use fake values.
   Never read or display `.env.local`, `secrets.env.local`, keys or tokens; never ask the
   owner to paste a secret into a chat.
4. **Read-only product** in v1: no actions on the fleet from the UI.
5. **Keep it boring:** one container, SQLite, server-rendered HTML with htmx; Python.
6. **Record every decision** with its reason, dated, and tick things off only on evidence
   (a test run, a command's output, a screenshot).
7. Git: commits as `jyotirmoyc <jyotirmoy.github@jyotirmoy.cc>`; no history rewrites or
   force-pushes without the owner's go-ahead. PowerShell files stay ASCII-only.
8. **UI work follows the owner's skills**: `house-blend-design` (the look: lamp), then `design-critique`, `design-taste-frontend`,
   `ui-ux-pro-max`, `ui-typography`, under `docs/06-design-system.md`, which
   wins where they disagree. Review every changed UI file with web-design-guidelines before
   a gate. Details: AGENTS.md §3.1.
9. **Containers: touch only this project's own** (label `com.purrbrews.project=persianperch` or the compose
   project); never kill, stop or prune "all" or unnamed ones: roastery runs fleet services. AGENTS.md §2.8.

## Status

2026-10-14: M0–M5 merged; M6 **prepared, not deployed**. The fleet was rebuilt on 2026-10-12/13 and perch's side
of it (`stacks/fleet-management/persian-perch/`, the routers, Gatus checks, Authelia rules, `stacks/_lib/groom-record.py`)
is merged in `purrbrews-containers`; `integration/` keeps only what goes on the nodes (kitten, roastery's task, the
groom drop-ins) and `integration/ROLLOUT.md`, the owner's deploy guide. Tests pin the fleet repo at
`31954ba` (2026-12-24): perch reads the layout of the fleet's 2026-11 rebuild, which the released 0.1.0 image does not.
Releases are images, `ghcr.io/purrmonster/persian-perch`, published by `.github/workflows/release.yml` from a
`v*` tag the owner pushes (`CHANGELOG.md`); CI runs on every push and pull request. The deploy and the drills are the owner's. The runbook's Backlog is the live status.
