# OpenTodo

Self-hosted to-do / task server — [docs](https://open-todo.app/docs/self-hosting/README/).
One container, one SQLite database, no external services.

| | |
|---|---|
| URL | https://task.lab.marioverde.com.br |
| Image | `ghcr.io/opentodoapp/opentodo:1.20.0` (pinned, `IMAGE_TAG`) |
| Volume | `opentodo_opentodo_data` → `/data` (database, attachments, backups, VAPID key) |
| Network | `opentodo_network` (bridge), no published ports |
| Footprint | ~20 MB idle, ~150 MB peak during a device's first sync |

## Services

* `opentodo` — the whole server: Go binary + embedded web app, listening on container
  port 8080, uid 65532. It serves plain HTTP; Traefik terminates TLS and reaches it over
  the stack's bridge network. Behind it: SQLite at `/data/opentodo.db`, attachments under
  `/data/attachments/`, scheduled backup archives under `/data/backups/`, the web-push
  VAPID key at `/data/push_vapid.pem`.

There is no database container: SQLite is in the data volume, and the image's own
`HEALTHCHECK` (`/opentodo healthcheck`) probes `GET /healthz`.

## First run (owner claim)

The first visitor becomes the **owner**. `OPENTODO_SETUP_TOKEN` (Komodo stack
Environment) makes that first registration ask for the token, so nobody else can claim
the instance before Luigi does. Once the owner exists the token has no effect.

After that: keep sign-up closed (`OPENTODO_ALLOW_SIGNUP=false`) and add people with
single-use invitation links in **Settings → People → Users and invitations**.

## Configuration

Everything is set in the app (**Settings**) except `OPENTODO_BASE_URL`, the setup token
and `IMAGE_TAG`. Values marked *preset* in the app's docs are seeded once on the first
start and the Settings screen wins afterwards — this stack presets:

* `OPENTODO_BACKUP_DESTINATION=local`, `SCHEDULE=daily`, `TIME=03:00`, `KEEP=7`

`OPENTODO_BASE_URL` must always match the address people open: it drives Secure cookies,
HSTS, passkeys, emailed links and the cross-site origin check. Changing the hostname
means changing it here too, or every request answers `cross-site request rejected`.

`OPENTODO_TRUSTED_PROXIES` is deliberately unset — the default (loopback + private
ranges) already trusts Traefik, which connects from the host via a `172.16/12` bridge
address.

## Data and backups

Backups run daily at 03:00 into the volume (`/data/backups`), 7 kept. **That is not
off-host.** To get a copy off docker01, set a second destination in **Settings → Server
→ Backups** (S3-compatible or WebDAV, optionally encrypted) — the lab has no S3/WebDAV
target yet, so this is the one open follow-up. A backup that has never been restored is
a hope: the drill is in the upstream handbook (restore into a scratch volume, start a
throwaway server, compare task counts).

```bash
# list the archives the app keeps in the volume
ssh pve 'pct exec 101 -- docker exec opentodo-opentodo-1 ls -lt /data/backups'

# copy one out of the container (the volume itself is the only copy on this host)
ssh pve 'pct exec 101 -- docker cp opentodo-opentodo-1:/data/backups/<archive>.tar.gz /tmp/'
```

## Day-2 operations

```bash
# health (no credentials, no state)
curl -s https://task.lab.marioverde.com.br/healthz

# owner locked out of the password: print a one-time reset link (signs them out everywhere)
ssh pve 'pct exec 101 -- docker exec opentodo-opentodo-1 /opentodo reset-owner-password'

# owner lost the second factor: reset it while the server is stopped
ssh pve 'pct exec 101 -- docker compose -f /etc/komodo/repos/homelab/docker/personal/opentodo/compose.yaml stop opentodo'
ssh pve 'pct exec 101 -- docker compose -f /etc/komodo/repos/homelab/docker/personal/opentodo/compose.yaml run --rm --no-deps opentodo mfa-reset <owner@email>'

# restore an archive (server must be stopped)
#   docker compose run --rm --no-deps opentodo restore /data/backups/<archive>.tar.gz
```

Live updates ride a server-sent event stream on `/api/v1/sync/events` (`: ping` every
25 s). Traefik's defaults are fine; a proxy that buffers it shows
**Live updates disconnected** in **Settings → Data**.

## Single sign-on (Authentik)

Wired to Authentik: provider `OpenTodo provider` (client id `opentodo`), application
slug `opentodo`, issuer `https://auth.lab.marioverde.com.br/application/o/opentodo/`,
redirect URI `https://task.lab.marioverde.com.br/api/v1/auth/oidc/callback`.

The four `OPENTODO_OIDC_*` values live in the **Komodo stack Environment**, not in the
app: each one set there overrides the corresponding field in
**Settings → People → Single sign-on** and locks it. Change SSO by editing the stack
Environment and redeploying — editing the locked field in the UI does nothing.

Two lab-specific notes:

* Authentik's stock `email` scope mapping sends `email_verified: false`, which OpenTodo
  refuses for linking. The provider uses the dedicated scope mapping **OpenTodo Email
  Verification** (same claims, `email_verified: true`) — legitimate here because
  addresses are admin-set in Authentik. Any scope change means editing that mapping,
  not the app.
* `OPENTODO_OIDC_SSO_ONLY` is deliberately unset, so password sign-in stays available.
  The owner is never linked to an identity by email alone: sign in with the password,
  then link Authentik under **Settings → Account → Security → Linked accounts**. Other
  people link the same way on first sign-in, or are linked automatically when their
  verified address matches an invited account.

Provisioning of new accounts through SSO is off (invite-only). Turning it on is
**Settings → People → Single sign-on → Allow new accounts via SSO**.

## Deploy

Komodo stack `opentodo` → repo `homelab`, branch `master`, run directory
`docker/personal/opentodo`, env file `.env` (written by Komodo from the stack
Environment, which holds `OPENTODO_BASE_URL` and `OPENTODO_SETUP_TOKEN`).

WAN exposure is **off**: the stack is LAN/Tailnet-only via `*.lab.marioverde.com.br`.
Adding `homelab.wan-expose=true` to the labels is the only step needed to publish a
Cloudflare record — the router already exists.

## Bumping the app

Bump `IMAGE_TAG` in `compose.yaml`, commit, merge to `master`, then `PullStack` +
`DeployStack`. Migrations run at startup (with an automatic pre-migration backup) and
there are no down-migrations, so read the release's upgrade notes before jumping
versions. The app reports its version at `/healthz` and in **Settings → About**.
