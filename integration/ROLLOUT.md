# ROLLOUT: putting persianPerch on the fleet

> For the owner (barista). Every step here is yours, in your terminal, on the node named in the step, in
> this order. The agent that wrote it never touched a node, never saw a credential and never made a change in
> `purrbrews-containers`.
> Written 2026-10-03, rewritten 2026-10-14, and **brought up to date 2026-12-24** for the fleet as rebuilt after the
> house move, at fleet commit `31954ba3f51fdd613fe137f88889b567fa68b9eb`. The tests check every fleet path in this
> guide against that commit. What changed:
> - **Folders.** A machine is `nodes/<node>/` (settings and the scripts you run); an app lives once, in
>   `stacks/<group>/<app>/`, whichever node runs it. perch is `stacks/fleet-management/persian-perch/`.
> - **perch 0.2.0 reads the new folders** (released 2026-12-25). The fleet still pins 0.1.0, which looks for the old
>   ones: change that line first (step B0, part 3).
> - **Apps moved.** Home Assistant is on cellar, speedtest-tracker on sieve, Paperless on grinder.
> - **roastery is out of the fleet** (fleet `docs/hardware.md`). Its steps, G and K, are set aside, not deleted. The
>   restic repository is on cellar, and nothing is woken at night any more.
> - "Already done" below means the fleet's `runbook.md` says so. Nobody checked a node for this guide.
> - Nothing of persianPerch has run on the fleet yet; everything that talks to a real service is first proven in step J.

## Where the fleet stands (its runbook, 2026-12-24)

| Step | State |
|---|---|
| A, credentials | **to do**, all of it. The fleet's Backlog still lists `sphynx` as not created |
| B0, a perch release for the new folders | parts 1 and 2 **done** (`v0.2.0`, 2026-12-25). Part 3, the image line in the fleet repo, is **to do**, before anything on cellar |
| B1-B4, perch's files in the fleet repo | **done**, carried over in the rebuild. B3 can wait: whiskers is switched off |
| D1, Authelia's rules on percolator | **done**: the rules were in the repo before Authelia's first start there (2026-11-24) |
| D2, sieve's route and the DNS names | **probably done**: the route was there before sieve came up. Confirm with the two `dig`s |
| D3, perch on cellar | **to do**. One open fleet bug comes first, see B6 |
| D4, Gatus and Homepage | **to do**: Gatus's cellar checks are off until you switch them on; Homepage isn't up yet |
| E and F, recorder and kitten | **to do** on sieve, percolator, cellar and grinder, whose backups run. **mochaPot isn't set up yet**: do its share when it is |
| G and K, roastery | **set aside** |

`${DOMAIN}` below is your real domain; it is never written in this repo. `<fleet>` is a clone of
`purrbrews-containers` on the machine you work from. `<node>` is a node's folder name in `nodes/`,
spelled exactly like it (`mochaPot`, not `mochapot`).

**Shell note.** Commands below use `${DOMAIN}` and the node addresses (`${SIEVE_LAN_IP}`, ...). On a node, load them first so the commands run as written (this only sets variables in your shell):

```bash
cd /opt/purrbrews/nodes/<node> && set -a && . ../../stacks/fleet.env && . ./.env.local && set +a
```

## What goes where

| What | Where it lives | Step |
|---|---|---|
| perch's app folder (compose with the three Traefik routers, `secrets.conf`, `backup`, `firewall`, `data-dirs`, `README.md`, `config/whiskers.yml`) | the fleet repo: `stacks/fleet-management/persian-perch/` | B, D3 |
| cellar's `APPS` line (perch is optional there), the `gatus-api` router and two Gatus checks on sieve, Authelia's rules, Homepage's tile | the fleet repo, already merged | B, D |
| the backup recorder | the fleet repo: `stacks/_lib/groom-record.py` (the fleet's copy is the one that runs) | B, E |
| `groom/units/*.d/groom.conf` | `/etc/systemd/system/<unit>.d/groom.conf` on the nodes (not in the fleet repo: node-local, like the fleet's own units) | E |
| `kitten/` (`install-kitten.sh`, `kitten.service`) | each Linux node, run from a persianPerch checkout | F |
| `roastery/` (`install-kitten.ps1`, `run-kitten.ps1`) | roastery's Scheduled Task; **set aside** | G |

Ntfy needs **no file change** (plan C14): perch's user goes into the node-local `secrets.env.local` (step A3).

## The decisions this rollout rests on

- **perch runs on cellar**, no published port; three Traefik routers on `perch.${DOMAIN}`: the page (Authelia),
  the nodes' reports and `/healthz` (the five node addresses only), and the acknowledge links `/ack/t/` (10 a minute).
  They are compose labels, because every cellar app routes that way and the address list comes straight from `fleet.env`.
- **Deploys are reviewed commits.** The nodes only fetch `main`; a change reaches a node when you check a full commit
  out there (fleet `docs/operations.md`). perch is optional on cellar, so it only starts when you ask for it. This
  guide starts it alone, with `./compose.sh persian-perch up -d`: today a whole
  `python3 scripts/fleet.py deploy cellar --include-optional persian-perch` would also start cellar's voice apps, which come before
  perch, and stop at `voice-satellite` until that node's audio is set up (its `prepare.sh` refuses).
  persianPerch itself is an **image**, `ghcr.io/purrmonster/persian-perch:<version>@sha256:<digest>`, published by
  this repo's GitHub Actions when you push a `v*` tag, and pinned in perch's compose file like every fleet image.
- **kitten is delivered by pull, not copy** (the fleet's delivery rule): each node clones the public persianPerch repo
  at a pinned ref, builds the zipapp itself as you, and installs it. Nothing is `scp`'d. Updating is the same four lines.
- **Morning digest only** for a change under `/etc/purrbrews` (you decided 2026-10-03): it is a trail row and a
  line in the 07:30 digest, never an immediate push. Only you change those files and perch can't tell a deploy
  from a surprise.
- **whiskers never hisses about itself** (you decided 2026-10-03): if Home Assistant is down, purr (its container)
  and glare (its endpoint) already hiss, so a third hiss would double-alert one outage.
  **The cost:** while whiskers is down, perch cannot see leak or smoke sensors, so
  **Home Assistant's own alerts (its notifications to your phone) must cover leak and smoke.** Check that they do
  (step J, "Home Assistant's own leak alert") before you rely on perch for them.
- **An app that was never started is quiet** (you decided 2026-12-24, in the release step B0 asks for). It shows "not
  started yet" and pushes nothing until perch has seen it run once; a first start that fails is quiet too. **The cost:**
  an app that was already broken before perch's first look reads the same, so step D3 has you read that list once.

---

## A. Create the credentials (before cellar's `setup-secrets.sh`)

Every value is entered **only** at a prompt of the fleet's own `./setup-secrets.sh` on the node that needs it, hidden. Never in a file in a repo, a chat, a commit or a command line. When a step says
"read it", that means print it in your own terminal and type it into the next prompt.

The list of every setting, in `secrets.env`, and where each ends up:

| Key (`secrets.env`) | Kind | Made or found | Entered at |
|---|---|---|---|
| `PERCH_REPO_DIR`, `PERCH_TRAIL_DB`, `PERCH_TRAIL_DAYS`, `PERCH_ROLLUP_DAYS`, `PERCH_TZ` | not secret | defaults in `secrets.conf` / compose (`TZ` comes from `fleet.env`) | nothing to type |
| `PERCH_PURR_URL`, `PERCH_PURR_EVERY` | not secret | defaults | nothing to type |
| `PERCH_PURR_KEY`, `PERCH_PURR_SECRET` | **secret** | A1: Komodo, on cellar | cellar's prompt |
| `PERCH_GLARE_URL` | not secret | `https://gatus-api.${DOMAIN}`, built in compose | nothing to type |
| `PERCH_GLARE_USER` | not secret | `sphynx` (the LLDAP account of A2) | nothing to type |
| `PERCH_GLARE_PASSWORD` | **secret** | A2: LLDAP, on percolator | cellar's prompt |
| `PERCH_GLARE_EVERY`, `PERCH_DISKS_URL`, `PERCH_DISKS_EVERY` | not secret | defaults (`http://scrutiny:8080`) | nothing to type |
| `PERCH_WHISKERS_URL` | not secret | `ws://${CELLAR_LAN_IP}:8123/api/websocket`; its line in compose is commented out (whiskers off) | nothing to type |
| `PERCH_WHISKERS_TOKEN` | **secret** | A6: Home Assistant, on cellar | cellar's prompt (optional: blank leaves whiskers off) |
| `PERCH_WHISKERS_ENTITIES`, `PERCH_WHISKERS_EVERY` | not secret | `/config/whiskers.yml`, mounted from `config/whiskers.yml` (step B3) | edit the file |
| `PERCH_BINOCS_SPEEDTEST_URL` | not secret | `http://${SIEVE_LAN_IP}:8765`, built in compose | nothing to type |
| `PERCH_BINOCS_SPEEDTEST_TOKEN` | **secret** | A7: speedtest-tracker, on sieve | cellar's prompt (optional) |
| `PERCH_BINOCS_RELEASES_EVERY`, `PERCH_BINOCS_EVERY` | not secret | `7d`, `15m` (releases are off in perch until this is set) | nothing to type |
| `PERCH_GROOM_DIR` | not secret | `/var/lib/purrbrews/groom` | nothing to type |
| `PERCH_KITTEN_TOKEN_SIEVE`, `_PERCOLATOR`, `_CELLAR`, `_MOCHAPOT`, `_GRINDER`, `_ROASTERY` (six) | **secret** | generated by `setup-secrets.sh` on cellar | read on cellar (F), typed into each node's install prompt. roastery's is generated too and stays unused |
| `PERCH_MEOW_NTFY_URL` | not secret | `https://ntfy.${DOMAIN}/purrbrews-alerts`, built in compose | nothing to type |
| `PERCH_MEOW_NTFY_TOKEN` | **secret** | A3: ntfy, on sieve | cellar's prompt |
| `PERCH_MEOW_QUIET`, `PERCH_MEOW_DIGEST` | not secret | `23:00-07:00`, `07:30` | nothing to type |
| `PERCH_MEOW_CRITICAL_URL` | **secret** | A5: already on sieve | cellar's prompt |
| `PERCH_ACK_SECRET` | **secret** | generated by `setup-secrets.sh` on cellar | never typed |
| `PERCH_PUBLIC_URL` | not secret | `https://perch.${DOMAIN}`, built in compose | nothing to type |
| `PERCH_NINELIVES_URL` | **secret** | A4: healthchecks.io | cellar's prompt |
| `KITTEN_PERCH_URL` | not secret | built by the installer from the node's `DOMAIN` | nothing to type |
| `KITTEN_TOKEN` | **secret** | the node's `PERCH_KITTEN_TOKEN_<NODE>` from cellar | the installer's prompt |
| `KITTEN_POUNCE_PATHS` | not secret | the node's defaults (section F's table); set only to change them | `--pounce` |
| `KITTEN_GROOM_DIR`, `KITTEN_STATE_DIR` | not secret | kitten's own defaults (`/var/lib/purrbrews/groom`, `/var/lib/purrbrews`) | nothing to type |
| `KITTEN_NODE` | not secret | the installer sets it to the folder name you give it | nothing to type |

(The image perch runs is a line of the fleet's compose file, not a setting: step B5. An old `PERSIAN_PERCH_REF` line in cellar's `.env.local` is unused and harmless.)

### A1. Komodo: a read-only service user, on cellar (`PERCH_PURR_KEY`, `PERCH_PURR_SECRET`)

1. Open `http://${CELLAR_LAN_IP}:9120` (or `https://komodo.${DOMAIN}`), log in as `barista`.
2. **Settings -> Users -> New service user**, name `perch`. Give it **Read** on every server and every stack and nothing else
   (not Execute, Write or Admin). The wording of the buttons can differ a little in Komodo 2.3.4 (the fleet's pin); the point is a non-admin service user with read-only access.
3. Open the user, **API keys -> Create**. Komodo shows the key and the secret **once**. Keep that tab open: you will paste both into
   cellar's prompts in step D3 (then close it).

*Check:* the user's permissions page shows Read only; there is no key you did not create.

### A2. LLDAP: the `sphynx` account, on percolator (`PERCH_GLARE_PASSWORD`)

perch reads Gatus's API with a password (a service account, the ollama pattern). It has no browser session.

1. In your own terminal on any node: `openssl rand -hex 32` and keep the output on screen (hex, like every generated secret of the fleet).
2. `https://lldap.${DOMAIN}`, log in as `admin` (`LLDAP_ADMIN_PASSWORD` in `stacks/identity/lldap/secrets.env.local`).
3. **Groups -> New group** `perch_api_group`.
4. **Users -> New user** `sphynx`, password = the value from step 1. LLDAP's form asks for an email: any address of yours; Authelia sends nothing to it.
5. Put `sphynx` in **`perch_api_group` only** (not in `purrbrews_admins` or `purrbrews_household`).
6. The fleet gives every new LLDAP user an avatar (`stacks/identity/lldap/README.md`, "Avatars"); `sphynx` has none yet. It doesn't block anything here.
7. You will paste the same password into cellar's prompt (D3).

*Check:* `sphynx` is in `perch_api_group` and no other group. (purrCafe's fleet panel uses the same group with an account of its own, so the group may have a second member.) (Without a human group the account can reach nothing else: Authelia's default is deny.)

### A3. ntfy: perch's own write-only user, on sieve (`PERCH_MEOW_NTFY_TOKEN`)

perch may publish to `purrbrews-alerts` and read nothing. The fleet's ntfy builds its users from the `NTFY_EXTRA_*` lists in
`stacks/monitoring/ntfy/secrets.env.local` (node-local, gitignored, mode 600). This block makes the password and the token, hashes the password with
ntfy's own image, appends `perch` to the three lists (keeping what is already there) and prints nothing secret. The password is never
shown or needed again; the token is read in A3's last command.

```bash
# --- perch's ntfy user (tested by tests/fleet/rolloutSnippets.test.sh)
(
  set -euo pipefail
  cd /opt/purrbrews/stacks/monitoring
  source ../_lib/common.sh                 # env_get / env_put: they quote a bcrypt hash the way the fleet's setup expects
  F=ntfy/secrets.env.local
  case "$(env_get "$F" NTFY_EXTRA_USERS)" in *perch:*) echo "perch is already in the ntfy lists; nothing changed" >&2; exit 1 ;; esac
  add() { local cur; cur="$(env_get "$F" "$1")"; env_put "$F" "$1" "${cur:+$cur,}$2"; }
  IMAGE="$(grep -hoE 'binwiederhier/ntfy:[^ "#]+' ntfy/docker-compose.yml | head -n1)"
  PW="$(openssl rand -hex 32)"
  HASH="$(printf '%s\n%s\n' "$PW" "$PW" | sudo docker run --rm -i "$IMAGE" user hash | grep -oE '\$2[aby]\$[0-9]{2}\$[./A-Za-z0-9]{53}' | head -n1 || true)"
  [ -n "$HASH" ] || { echo "hashing failed; nothing was changed" >&2; exit 1; }
  TOKEN="tk_$(openssl rand -hex 15 | cut -c1-29)"
  add NTFY_EXTRA_USERS  "perch:${HASH}:user"
  add NTFY_EXTRA_ACCESS "perch:purrbrews-alerts:wo"
  add NTFY_EXTRA_TOKENS "perch:${TOKEN}:perch"
  echo "perch added to the ntfy lists (write-only on purrbrews-alerts)."
)
cd /opt/purrbrews/nodes/sieve && ./setup-secrets.sh && ./compose.sh ntfy up -d
```

Then read the token in your terminal and keep it for D3 (do not paste it anywhere else):

```bash
grep -o 'perch:tk_[A-Za-z0-9]*' /opt/purrbrews/stacks/monitoring/ntfy/secrets.env.local | cut -d: -f2
```

*Check (from sieve; type the token when it asks, so it is not in your history):*

```bash
read -r -s -p "perch token: " T; echo
curl -s -o /dev/null -w 'publish: %{http_code}\n' -H "Authorization: Bearer $T" -d "perch test, ignore" "https://ntfy.${DOMAIN}/purrbrews-alerts"   # 200
curl -s -o /dev/null -w 'read:    %{http_code}\n' -H "Authorization: Bearer $T" "https://ntfy.${DOMAIN}/purrbrews-alerts/json?poll=1"                  # 403
unset T
```

A phone subscribed to `purrbrews-alerts` shows "perch test, ignore". Publish 200 and read 403 is the whole point.

### A4. healthchecks.io: the check for perch's own heartbeat (`PERCH_NINELIVES_URL`)

Same account as sieve's check. **Add Check** -> name `perch`, **period 5 minutes, grace 10 minutes**, add your email/ntfy integration like sieve's. Copy the ping URL
(`https://hc-ping.com/<uuid>`) for D3. It stays a separate check on purpose: `sieve`'s heartbeat watches sieve and Gatus; `perch`'s watches perch.

### A5. The public critical topic (`PERCH_MEOW_CRITICAL_URL`)

The `NTFY_CRITICAL_TOPIC` line of `stacks/monitoring/gatus/secrets.env.local` on sieve names the public ntfy.sh topic Gatus already uses for "the self-hosted path is broken".
Read it in your own terminal (`grep '^NTFY_CRITICAL_TOPIC=' /opt/purrbrews/stacks/monitoring/gatus/secrets.env.local`); the URL perch wants is `https://ntfy.sh/<that topic>`. Type it into D3's prompt.
A hiss goes to this topic as well, **without** the acknowledge button (a third party would see the link).

### A6. Home Assistant: a non-admin `perch` user and its token, on cellar (`PERCH_WHISKERS_TOKEN`)

**Can wait.** whiskers is switched off in perch's compose file until the house has sensors; leave D3's prompt blank and come back here then.

1. Home Assistant (`https://homeassistant.${DOMAIN}`) as an admin -> **Settings -> People -> Users -> Add user** `perch`. **Administrator off.** ("Can only log in from the local network" can stay on: perch reaches it over the LAN.)
2. Log in as `perch` (a private window) -> your profile -> **Security -> Long-lived access tokens -> Create**. Home Assistant shows it once; keep the tab for D3.
3. Real entity ids: **Settings -> Devices & services -> Entities**. Collect the ids of your leak and smoke sensors, doors, the pet feeder and fountain, the UPS. They go into `config/whiskers.yml` in step B3. They are not secrets.

The token can do whatever a non-admin Home Assistant user can, including switch things. perch only ever sends `auth`, `subscribe_events` and `get_states`; the tests and the real-socket drill prove it, and the first drill below checks it once more on the real thing.

### A7. speedtest-tracker: a read-only token, on sieve (`PERCH_BINOCS_SPEEDTEST_TOKEN`)

speedtest-tracker's UI on sieve (`http://${SIEVE_LAN_IP}:8765`; if it isn't up yet, skip this) -> **API Tokens -> Create**, ability **read only** (`results:read`). Keep it for D3. Blank = no speedtest on perch.

### A8. Nothing to create

`PERCH_ACK_SECRET` and the six `PERCH_KITTEN_TOKEN_*` are generated by `setup-secrets.sh` on cellar (D3).

---

## B. Before the deploy: a new perch release, and the fleet repo's side

**B0. A perch release that reads the new folders (required).** 0.1.0 looks for a folder per node under `stacks/`, which no longer exists, so it
would show an empty fleet. In this order:

1. Merge the persianPerch pull requests that teach perch the new layout and that update this guide and its installer. The tag must include both: the nodes build kitten from it (step F).
2. Move `CHANGELOG.md` and `pyproject.toml` to the new version and push its `v*` tag. GitHub Actions publishes the image.
3. In the fleet repo, on a branch, put the release's `image:` line (tag and digest, from the release's notes) into `stacks/fleet-management/persian-perch/docker-compose.yml`, and merge. The commit you deploy in D3 is this one or a later one.

**B1.** In the fleet clone you work from, at that commit:

```bash
python3 scripts/fleet.py validate                                          # read-only
python3 scripts/fleet.py plan cellar --include-optional persian-perch      # read-only; its last line is deploy:persian-perch
grep -n 'perch' nodes/cellar/node.conf fleet.json stacks/network/traefik-edge/dynamic/sieve.yml stacks/identity/authelia/config/configuration.yml.template
```

**B2.** percolator (Authelia's rules) and sieve (the `gatus-api` router) must run a commit that has these files. Both came up after the
rebuild that carried them over, so they should. On each, `git -C /opt/purrbrews rev-parse HEAD` shows its commit
(`python3 scripts/fleet.py status <node>` only knows deploys made with `fleet.py`).

**B3.** Only when you switch whiskers on: put your real entity ids into `stacks/fleet-management/persian-perch/config/whiskers.yml` (every placeholder contains `change_me`; delete the entries you don't want) and uncomment `PERCH_WHISKERS_URL` in perch's compose file, **in the fleet repo, on a branch, like any change**. Entity ids aren't secrets.

**B4.** Run the fleet's own tests at that commit: `python3 -m pytest tests`.

**B5.** Later releases are only B0's last two steps, or Dependabot's pull request in the fleet repo instead of the third.

**B6. cellar's pages must ask for the Authelia login (check before D3).** The fleet's runbook has an open bug (2026-11-24):
`https://komodo.${DOMAIN}` showed Komodo's own login page, as if cellar's Traefik skipped Authelia. perch uses the same
middleware and **has no login of its own**, so with that bug anyone on the LAN could read it. On cellar:

```bash
curl -s -o /dev/null -w '%{http_code}\n' "https://scrutiny.${DOMAIN}/"      # 302 or 401
curl -s -o /dev/null -w '%{http_code}\n' "https://komodo.${DOMAIN}/"        # 302 or 401
```

A `200` means the login was skipped: fix that first, and don't start perch.

---

## C. Order of the deploy

Do the steps below in this order; each one has a *Check* before the next. **Don't deploy between 01:30 and 05:00**, when the nightly backups, the Drive copy and (on the 1st) the verify run.

| # | Where | What | Step |
|---|---|---|---|
| 1 | GitHub | the new perch release, pinned in the fleet repo | B0 |
| 2 | percolator | Authelia: the rules (already there, only a check) | D1 |
| 3 | sieve | Traefik's `gatus-api` route; DNS records | D2 |
| 4 | each backup node | the groom recorder (systemd drop-ins) | E |
| 5 | cellar | `setup-secrets.sh`, then perch | D3 |
| 6 | sieve | Gatus's checks on perch | D4 |
| 7 | percolator | Homepage's tile | D4 |
| 8 | sieve, percolator, cellar, grinder | kitten | F |
| 9 | phone, Home Assistant | acknowledge button, drills | I, J |
| later | mochaPot, once it is set up | its Pi-hole's names, the recorder, kitten | D2, E, F |

## D. The deploy, step by step

### D1. percolator: Authelia

Already done, by the fleet's runbook. Only if B2 shows percolator on a commit without the rules, on percolator, with the reviewed commit checked out:

```bash
cd /opt/purrbrews/nodes/percolator
./render-configs.sh
./compose.sh authelia up -d --force-recreate
./compose.sh authelia logs --tail 20            # no errors; "Startup complete"
```

*Check:* `https://gatus.${DOMAIN}` still asks for your Authelia login and lets you in (the rules above it were not disturbed).

### D2. sieve and mochaPot: Traefik route and DNS

The route is in `stacks/network/traefik-edge/dynamic/sieve.yml`; Traefik picks it up by itself. On **sieve**, look first:

```bash
dig @${SIEVE_LAN_IP} perch.${DOMAIN} +short          # cellar's address
dig @${SIEVE_LAN_IP} gatus-api.${DOMAIN} +short      # sieve's address
```

If both are right, skip to the check. If a name is missing, regenerate the records. This restarts the house's DNS for a few seconds, and there is no second resolver until mochaPot is up:

```bash
cd /opt/purrbrews/nodes/sieve
./render-configs.sh                                  # the Pi-hole records, from every app's routes
./compose.sh pihole up -d --force-recreate
```

On **mochaPot**, once it is set up: the same from `/opt/purrbrews/nodes/mochaPot`, with `pihole-secondary` as the app and `dig @${MOCHAPOT_LAN_IP} ...`.

*Check, from sieve* (type sphynx's password when asked; it is not stored):

```bash
curl -s -o /dev/null -w '%{http_code}\n' -u sphynx "https://gatus-api.${DOMAIN}/api/v1/endpoints/statuses"   # 200
curl -s -o /dev/null -w '%{http_code}\n' "https://gatus-api.${DOMAIN}/api/v1/endpoints/statuses"                  # 401 (no password)
curl -s -o /dev/null -w '%{http_code}\n' -u sphynx "https://gatus-api.${DOMAIN}/"                                # 404 or 401: only /api/v1/ is routed
```

(The Authelia rule needs a minute to take effect after D1. A `200` for the first, `401` for the second and a refusal for the third is the right shape.)

### D3. cellar: settings, start

B0 and B6 first. Then, on cellar, `<full-commit>` being the reviewed fleet commit with the new image line:

```bash
cd /opt/purrbrews && git status --short              # prints nothing; if it does, stop and look
git fetch origin && git checkout --detach <full-commit>
cd nodes/cellar && ./setup-secrets.sh
```

It asks for, in this order (each hidden): the Komodo key and secret (A1), `sphynx`'s password (A2), the two optional ones (the A6
token, then the A7 token; Enter leaves each blank), perch's ntfy token (A3), the critical topic URL (A5) and the healthchecks.io URL (A4).
It generates the six kitten tokens and the acknowledge secret by itself.
Then:

```bash
sudo ./firewall.sh --dry-run | grep -i perch || echo "no perch rule (correct: it publishes nothing)"
./compose.sh persian-perch up -d --wait --wait-timeout 180
./compose.sh persian-perch ps                        # healthy after ~30 s
sudo docker logs persian-perch --tail 30             # no traceback
```

Traefik requests a certificate for `perch.${DOMAIN}` (Cloudflare DNS-01): `./compose.sh traefik logs --tail 30` shows no "unable to obtain ACME certificate".
Work through the app's own checklist: `stacks/fleet-management/persian-perch/README.md` ("Is it working?").

*Check:* `https://perch.${DOMAIN}` asks for Authelia, then shows the overview, and `/tree` lists the five nodes with their apps (an empty tree means the old release: B0). If the page opens **without** a login, run `./compose.sh persian-perch down` and go back to B6.
Nodes show their state from Komodo; mochaPot is `unknown` until it is in Komodo, and kittens are still "not reporting" (that is step F). On each node's page, read the "not started yet" apps once: any that should be running was already broken before perch's first look, and perch won't push about it ("The decisions").
**If every node is `unknown`** and the trail has a row saying purr could not read Komodo's answer, that is the `ListServers {}` / `ServerState` spelling (drill J1). It was checked against Komodo 2.3.3's source on 2026-10-14, never against a running Core, and the fleet now runs 2.3.4: tell the agent; a one-line fix.

### D4. sieve (Gatus) and percolator (Homepage)

Only now, because the new Gatus checks fail until perch answers (and would alert after three failures).

On sieve, set `GATUS_WATCH_CELLAR=true` in `/opt/purrbrews/nodes/sieve/.env.local`. It starts as `false`, which keeps both perch checks off. The same switch turns on the checks for cellar itself and for
Komodo, Scrutiny, Home Assistant and ESPHome, so each of those has to answer first, or it alerts. Then:

```bash
cd /opt/purrbrews/nodes/sieve && ./compose.sh gatus up -d --force-recreate
```

Homepage isn't up on percolator yet (fleet Backlog). When you bring it up, the *persianPerch* tile is already in it:

```bash
cd /opt/purrbrews/nodes/percolator && ./compose.sh homepage up -d
```

*Check:* `https://gatus.${DOMAIN}` lists `perch` and `perch page is behind sso` under *fleet*, both green.

---

## E. The groom recorder, on the backup nodes

The recorder itself is the fleet's `stacks/_lib/groom-record.py` (B). The systemd drop-ins are node-local files, installed the way the fleet installs its own units. From a persianPerch checkout on the node (clone it first: step F1):

On **every node whose backups run** (sieve, percolator, cellar and grinder today; mochaPot after its `sudo ./backup.sh enable`):

```bash
sudo install -D -m 644 ~/persianPerch/integration/groom/units/purrbrews-backup@.service.d/groom.conf /etc/systemd/system/purrbrews-backup@.service.d/groom.conf
sudo systemctl daemon-reload
systemctl cat purrbrews-backup@<node>.service | grep ExecStopPost       # the recorder line is there
```

On **cellar only**, also the drop-ins of cellar's own five jobs:

```bash
for unit in purrbrews-backup-store drive-sync purrbrews-backup-check restic-prune purrbrews-backup-verify; do
  sudo install -D -m 644 ~/persianPerch/integration/groom/units/$unit.service.d/groom.conf /etc/systemd/system/$unit.service.d/groom.conf
done
sudo systemctl daemon-reload
```

The sixth, `purrbrews-wake-roastery`, is set aside with roastery: nothing is woken any more and the unit doesn't exist. Its file stays in `integration/groom/units/`; don't install it.

The recorder runs only when a backup unit **stops** (after the next nightly run). Nothing changes about the jobs: a leading `-` means a recorder problem can never fail one.
*Check (the morning after):* `sudo ls /var/lib/purrbrews/groom/nightly/` on a node shows a `.json` per run, and perch's `/groom` grid fills in. Details: `integration/groom/README.md`.

---

## F. kitten on the nodes (sieve, percolator, cellar, grinder; mochaPot once it is set up)

kitten is persianPerch's small agent: every minute it tells perch the node is alive and hands over backup records; with pounce it also reports the **names** (never contents) of files that appear in a few folders. It runs as a system user `kitten`, no shell, and only **reads**.

### F1. Once per node: the persianPerch checkout

```bash
git clone https://github.com/purrMonster/persianPerch.git ~/persianPerch
```

### F2. Per node, in this order: cellar first (it makes the tokens), then the rest

On **cellar**, read that node's token in your terminal (do not copy it anywhere but the next prompt):

```bash
grep '^PERCH_KITTEN_TOKEN_GRINDER=' /opt/purrbrews/stacks/fleet-management/persian-perch/secrets.env.local | cut -d= -f2
```

(`..._SIEVE`, `_PERCOLATOR`, `_CELLAR`, `_MOCHAPOT`, `_GRINDER`.)

On the node (cellar included; the same four commands each time; `<ref>` is the tag of the release cellar runs, from B0. Not `v0.1.0`: its installer looks for the node's settings in the old folder and stops):

```bash
git -C ~/persianPerch fetch --tags && git -C ~/persianPerch checkout <ref>
cd ~/persianPerch && python3 -m kitten.build /tmp/kitten.pyz            # as yourself, not root; standard library only
cd integration/kitten && sudo ./install-kitten.sh <node> --pyz /tmp/kitten.pyz      # asks for the token (hidden)
```

The installer installs `inotify-tools` and `git` if they are missing (the only system change besides its own files), makes the `kitten` user, puts `kitten.pyz` in `/opt/kitten` (root-owned), writes
`/etc/purrbrews/kitten.env` (root, 0600, with the report URL built from the node's own `DOMAIN`), installs `kitten.service`, starts it, and prints which of pounce's folders the `kitten` user can list.
Pounce will say "settings changed: kitten.env" once, on the trail: that is the sense working (and a morning-digest line).

*Check:* `sudo journalctl -u kitten -n 20 --no-pager` has no "unreachable" or 401/403; within two minutes perch's overview shows that node's kitten as reporting.
If **cellar's own** kitten is refused with `403`, Traefik is seeing Docker's bridge address instead of cellar's LAN address for traffic from the node to itself: tell the agent (the fix is one more address in the nodes router's allow-list).
Remove it again: `sudo ./install-kitten.sh --remove`.

### Which of pounce's folders the `kitten` user can list (A10: reported, not worked around)

| Node | Folder | Listable by default? |
|---|---|---|
| every Linux node | `/etc/purrbrews` | **yes** (mode 755; the files inside are private but their names are listed) |
| every Linux node | `/opt/purrbrews/.git` and `/opt/purrbrews/.git/refs/heads` (the checkout moved: `HEAD` for a reviewed deploy, the branch ref for a pull) | **yes**, if the checkout's permissions are the defaults. perch asks `git` itself for the commit subject, with `safe.directory` set for that run |
| cellar | `/srv/dumps` | **only the top level.** Each `<node>` folder inside it is mode 700 for the `dumps` user, and cellar's own is 700 root; `inotifywait` skips them silently. pounce sees a folder appear, **not the dump files inside**. groom (the records) is what says whether the dumps happened |
| grinder | `/srv/data/paperless/consume` | **yes** (mode 2775: others can read and enter). It was on percolator before the rebuild |
| roastery (set aside) | `C:\purrbrews\restic\snapshots` | the old repository's folder; nothing watches it now |

If a folder says NOT LISTABLE you decide whether to widen it. The agent did not: giving a watcher more access is yours to decide. To switch a path off or change the list on a node: re-run the installer with `--pounce 'path|level|why;...'` (or `--pounce none`).

---

## G. Set aside: kitten on roastery (Scheduled Task)

**Skip this step.** roastery left the fleet in the 2026-11 rebuild: its folder is now under `deprecated/stacks/roastery/`, `stacks/fleet.env`
has no address for it, and perch's compose no longer lets it report. The files stay in `integration/roastery/` in case it comes back.

If it does, the fleet repo needs three things first: roastery's address in `stacks/fleet.env`, that address in perch's `perch-nodes` allow-list, and a
folder with roastery's `.env.local` (`DOMAIN`, `KITTEN_TOKEN`), whose path both scripts have to be given in place of `stacks\roastery`. Then the steps are, on roastery:

1. Check out persianPerch at `<ref>` and build: `powershell -ExecutionPolicy Bypass -File scripts\buildKitten.ps1`.
2. From an elevated PowerShell in `integration\roastery`: `.\install-kitten.ps1 -FleetRoot <fleet> -DryRun`, then the same without `-DryRun`. It installs `run-kitten.ps1` and the task **purrBrews kitten**.
3. *Check:* `Get-Content -Tail 20 C:\ProgramData\purrbrews\kitten\kitten.log`. Remove: `.\install-kitten.ps1 -Remove`.

The full original steps are in this file's git history (persianPerch commit `53073d6`).

---

## H. Gatus layer-1 alerts: the week of both, then retire (A6)

For the first full week (**until you decide**), old and new alerts run side by side. perch's titles start with `perch:` so you can tell them apart. In that week watch for **false hisses**: that is the real test of M6.

After the week, if perch's alerts have covered everything the old ones did (compare the phone's history), you may retire the duplicates. Each is a change to a fleet file or a node-local setting, made the usual way:

1. **Gatus's `ntfy`-type alerts.** In `stacks/monitoring/gatus/config/config.yaml` remove the `type: ntfy` alert from each endpoint, and from the two shared shapes at the top (`x-behind-sso`, `x-own-login`) that most app checks take theirs from, **except the two perch checks** (`perch` and `perch page is behind sso`: perch can't alert on its own death). **Keep every `type: custom` alert** (the tunnel, ntfy, ntfy public: they go to ntfy.sh and watch the path perch's own alerts travel through). Keep the `alerting:` section and the `healthchecks.io heartbeat` endpoint. Then `./compose.sh gatus up -d --force-recreate` on sieve.
   *Check:* `grep -n 'type: ntfy' stacks/monitoring/gatus/config/config.yaml` lists only the two perch checks; `grep -c 'type: custom'` is still 3.
2. **`backup.sh`'s failure notify and `check-freshness.sh`'s notify.** Both use `NTFY_URL` in each node's `/opt/purrbrews/stacks/backup/restic/secrets.env.local` (cellar's covers its own jobs and the 06:00 morning check). On each node: delete the `NTFY_URL=` line, run `./setup-secrets.sh` in `/opt/purrbrews/nodes/<node>`, press Enter at that optional prompt. Blank means no alerts (the fleet's own convention).
   *Check:* on a node, `grep NTFY_URL /opt/purrbrews/stacks/backup/restic/secrets.env.local` shows an empty value.
3. **Keep, always:** Gatus's critical checks (they go to ntfy.sh) and **sieve's healthchecks.io heartbeat**. perch cannot watch the path its own alerts take, and nothing on sieve can report sieve being down.

Before this you can still go back: put the lines back and recreate Gatus.

---

## I. The acknowledge button and the phone

The button on a push opens `https://perch.${DOMAIN}/ack/t/<token>`: the phone must reach `perch.${DOMAIN}`. **On the LAN (home Wi-Fi) it works.** Away from home it works only once the phone joins the tailnet (phase 10 of the fleet's `docs/migration-plan.md`), because the name resolves to cellar's LAN address. The button is on pushes through your own ntfy only, never on the ntfy.sh copy.

---

## J. Post-deploy drills (your checklist; C12)

Tick each only when you saw it. Record anything surprising in the fleet's runbook and tell the agent.

### Made once, at the start

- [ ] **J1. Komodo's `ListServers {}` and `ServerState` spelling against the real Komodo 2.3.4.** perch's overview shows each node that is in Komodo with its CPU/RAM/disk and a state that is not `unknown`; `sudo docker logs persian-perch` has no row about an answer purr could not read. (Checked against Komodo 2.3.3's source and fixtures only; this is the first time it meets the real thing.)
- [ ] **J2. Gatus's real key for the tunnel check.** `curl -s -u sphynx "https://gatus-api.${DOMAIN}/api/v1/endpoints/statuses" | grep -o '"key":"[^"]*"' | sort` lists `network_cloudflare-tunnel`; perch's overview shows the tunnel. (Only once the tunnel runs and `GATUS_WATCH_TUNNEL=true` in sieve's `.env.local`.)
- [ ] **J3. Scrutiny's collectors report `host_id` as the node names** (`COLLECTOR_HOST_ID=${NODE}` since fleet #56). On cellar: `curl -s http://127.0.0.1:8080/api/summary | grep -o '"host_id":"[^"]*"' | sort -u` lists `sieve`, `percolator`, `cellar`, `grinder` (and `mochaPot` once it is up) spelled like the folders in `nodes/` (else the disks panel can't match a disk to a node).
- [ ] **J4. The kitten user's access.** On every node `sudo journalctl -u kitten --no-pager | grep -i "can't"` shows only the folders the table in F says are not listable, and nothing else.
- [ ] **J5. Non-admin Home Assistant user** (when whiskers is on). perch's Home card says "N sensors watched" with the real count; in Home Assistant the `perch` user is not an administrator; nothing in Home Assistant's logbook was changed by `perch`.

### The dev plan's "Done when", one per milestone

- [ ] **M0:** `https://perch.${DOMAIN}/tree` lists every node and app of the fleet repo.
- [ ] **M1: stop a container on grinder, then start it.** On grinder, a container you can spare for a few minutes, from `/opt/purrbrews/nodes/grinder`: `./compose.sh <app> stop`. Within **60 seconds** the app's page, grinder and the fleet turn hiss on perch; `./compose.sh <app> start` brings them back to slowBlink. (Exactly **one** push and one recovery push, M3.)
- **M1: roastery in and out of its window.** Set aside with roastery.
- [ ] **M2: a night with one node's backup disabled.** On a node you don't mind skipping once: `sudo systemctl disable --now purrbrews-backup@<node>.timer`. In the morning exactly that cell of `/groom` shows hiss (by 04:30) and nothing else. Then `sudo systemctl enable --now purrbrews-backup@<node>.timer`. (The old alerts will also fire: that is the side-by-side week.) mochaPot's cell isn't part of this until its backups run.
- [ ] **M3: unplug grinder** (the network cable, for a few minutes). **One** push ("grinder unreachable: N apps affected", to ntfy and the ntfy.sh topic), then **one** recovery push. The acknowledge button on the first one stops the repeats (I).
- [ ] **M3: stop perch.** `./compose.sh persian-perch stop` on cellar: healthchecks.io alerts you within **10 minutes** (A4's check goes late); Gatus's `perch` check alerts too. `./compose.sh persian-perch start` after.
- [ ] **M4:** you reach for perch's overview instead of Gatus and Scrutiny for the daily look, for a week.
- [ ] **M5:** copy a PDF you don't mind Paperless importing into `/srv/data/paperless/consume` on grinder, **and** (when whiskers is on) open a door sensor: both show on `/trail` within **5 seconds**, with the right body language (the file `earTwitch`, the door `earTwitch`). Delete the imported document afterwards.
- [ ] **M6:** it has run a full week on the fleet with **no false hiss**.
- [ ] **binocs reads the digest pins.** With `PERCH_BINOCS_RELEASES_EVERY=7d`, the Outside card lists how many pinned images it compared (most of the fleet's 60); not 0. Every fleet image is `tag@sha256:...` since 2026-10-12, which perch skipped before 2026-10-14.
- [ ] **A deploy shows on the trail.** After you check out a new fleet commit on any node with kitten, `/trail` has "the checkout moved: “<commit subject>”" for that node within a minute (pounce watches `.git/HEAD`).
- [ ] **A disk Scrutiny flags is a tailFlick, not a hiss, while its SMART passes.** The old runbook recorded this for mochaPot's SanDisk and an ST1000 hard disk (now in percolator's bay): if Scrutiny flags one, perch lists it under "Needs a look" and sends no push.

### Left for the real fleet by the milestones' entries

The three about sensors and Home Assistant wait until whiskers is switched on.

- [ ] **A real leak-sensor test.** With the household warned (this sends a real critical push): trip your leak sensor for real (its test button, or a damp cloth). The `perch` page shows a hiss within seconds, a push arrives on the phone **with the Acknowledge button**, a critical copy reaches the ntfy.sh topic **without** one; acknowledge from the phone; dry the sensor: a recovery push follows.
- [ ] **Home Assistant's own leak alert.** In Home Assistant, confirm the leak and smoke sensors also notify your phone on their own (an automation or the companion app's notification). **This is what covers you while whiskers is down** (see "The decisions").
- [ ] **whiskers when Home Assistant is down is a tailFlick, never a hiss.** Stop Home Assistant for a few minutes on cellar: purr and glare hiss (container, endpoint); whiskers' own collector shows a tailFlick ("whiskers is late"), never a hiss; every entity shows unknown, none a hiss. Start it again: everything returns to slowBlink.
- [ ] **A change under `/etc/purrbrews` is the digest, never a push.** On a node: `sudo touch /etc/purrbrews/perch-drill`. Within seconds `/trail` shows "settings changed: perch-drill appeared" as a tailFlick; **no push arrives**. The next 07:30 digest carries a line for that node. `sudo rm /etc/purrbrews/perch-drill` afterwards.
- [ ] **The acknowledge button from the phone on the LAN.** Press it on a push: the litter shows "acknowledged from the push"; pressing the same push again fails (single use). Away from home: only after the phone joins the tailnet.
- [ ] **`/trail/stream` stays live behind Traefik.** Open `/trail`, leave it for 5 minutes, then cause an event (the `touch` above): the row appears **without a reload**. In the browser's network panel the stream is `text/event-stream`, with no `content-encoding`. If it only appears after a reload, something buffers or compresses it: look at the router labels first.
- [ ] **A kitten report only from a node.** From a laptop on Wi-Fi: `curl -s -o /dev/null -w '%{http_code}\n' -X POST https://perch.${DOMAIN}/api/kitten` prints `403`; from a node, the same prints `401` (reached perch, no token).
- **roastery's task survives sleep.** Set aside with roastery.
- [ ] **Everything else's silence is quiet.** After a quiet day the 07:30 digest either arrives with real lines or does not arrive (nothing overnight is no push).

---

## K. Set aside: put roastery's sleep setting back (A4)

**Nothing to do for the fleet.** roastery was kept awake for the build and the first rollout plan, and the nightly wake needed it to sleep in between. The wake is gone.
If its "sleep after" is still off, set it to what you like: **Settings -> System -> Power -> Screen and sleep**.

## Undoing it

- perch: `./compose.sh persian-perch down` in `/opt/purrbrews/nodes/cellar`, and `GATUS_WATCH_CELLAR=false` on sieve, or Gatus alerts. Nothing else depends on it; the page and the pushes simply go away.
- kitten: `sudo ./install-kitten.sh --remove` on each node.
- groom recorder: delete the `groom.conf` drop-ins and `systemctl daemon-reload`; the jobs never depended on it.
- the fleet repo: perch's files stay; it is optional, so it never starts unless asked for.
