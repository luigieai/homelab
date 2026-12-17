# SteamAuth

Deploys prebuilt images from the internal registry:
- `registry.lab.marioverde.com.br/steamauth-backend:latest` (NestJS API + SQLite)
- `registry.lab.marioverde.com.br/steamauth-frontend:latest` (Angular SPA served by a Node server, `server.mjs`, port 3001)

Source repo: SteamAuthWeb (monorepo, `steam-auth-web/` = backend, `frontend/` = frontend).

## Routes

- Frontend: `https://steamauth.lab.marioverde.com.br` — the Node server also proxies every `/api/*` and `/auth/*` call on the same origin to the backend (cookies stay first-party on the frontend host).
- Backend: `https://steamauth-api.lab.marioverde.com.br` — has its own Traefik hostname (not internal-only) because the OIDC login flow redirects the user's **browser** to the backend directly (`/auth/oidc/login`, `/auth/oidc/callback`).

## Environment

Both services load the shared `.env` (`env_file:` in compose.yaml); unused vars per service are harmless.

Frontend (compose.yaml requires `APP_ORIGIN` and `PUBLIC_BACKEND_URL` — the deploy fails fast if either is empty):

- `APP_ORIGIN` — public HTTPS origin of the Angular app, no trailing slash (`https://steamauth.lab.marioverde.com.br`). Mirrors the Origin header for `POST /api/*`, and must be HTTPS in production.
- `PUBLIC_BACKEND_URL` — browser-accessible backend origin used to start OIDC login when frontend and backend are on different public origins, no trailing slash (`https://steamauth-api.lab.marioverde.com.br`).
- `BACKEND_URL` — internal URL the frontend server uses to reach the NestJS backend; defaults to `http://backend:3000` in compose.yaml.

Backend (same `.env`):

- `CORS_ORIGINS` — must contain the exact frontend origin (`APP_ORIGIN`), e.g. `CORS_ORIGINS=https://steamauth.lab.marioverde.com.br`.

Use the same hostnames and HTTPS scheme in every setting, and no trailing slashes on the three frontend vars.

## Deploy

```bash
cp .env.example .env
# edit .env: set JWT_SECRET, CORS_ORIGINS, APP_ORIGIN, PUBLIC_BACKEND_URL, and OIDC vars if using SSO
docker compose up -d
```

## Data directory permissions (required before first run)

The backend image runs as an unprivileged `node` user (uid 1000) and writes its SQLite database to `/app/data`. Since `./data` is a bind mount, Docker creates it as root on the host by default, which blocks the container from opening the database (`SQLITE_CANTOPEN`).

Before first deploy (or if `./data` ever gets recreated as root), run on the host:

```bash
mkdir -p ./data && chown -R 1000:1000 ./data
```

If deploying via Komodo, this is set as a **Pre Deploy** command on the stack so it runs automatically before every `docker compose up`.

## OIDC / Authentik setup

Backend uses Authorization Code + PKCE against any OIDC-compliant provider. To wire up Authentik (`auth.lab.marioverde.com.br`):

1. **Provider** (Applications → Providers → OAuth2/OpenID Provider):
   - Client type: Confidential
   - Redirect URI: `https://steamauth-api.lab.marioverde.com.br/auth/oidc/callback` (must match `OIDC_REDIRECT_URI` exactly)
   - Scopes: `openid email profile` (Authentik defaults cover this)
2. **Application** (Applications → Applications):
   - Slug: `steamauth` — determines the issuer URL path
   - Provider: the one created above
3. Set in `.env`:
   ```
   OIDC_ISSUER_URL=https://auth.lab.marioverde.com.br/application/o/steam-auth-prod/
   OIDC_CLIENT_ID=<from provider>
   OIDC_CLIENT_SECRET=<from provider>
   OIDC_REDIRECT_URI=https://steamauth-api.lab.marioverde.com.br/auth/oidc/callback
   OIDC_FRONTEND_CALLBACK_URL=https://steamauth.lab.marioverde.com.br/api/auth/oidc/callback
   ```

Leave `OIDC_ISSUER_URL`/`OIDC_CLIENT_ID` blank to disable SSO — local email/password login still works.

Login flow with two public origins: the browser hits `/auth/oidc/login` on the frontend, which sets a host-only binding cookie and redirects to `PUBLIC_BACKEND_URL/auth/oidc/login?redirect=/<binding>`; the backend redirects to Authentik and back to `OIDC_REDIRECT_URI`; the backend then redirects to `OIDC_FRONTEND_CALLBACK_URL`, where the frontend exchanges the code server-side via `POST /auth/oidc/exchange` and sets its own auth cookie.

## Host DNS note

`registry.lab.marioverde.com.br` (and other internal hostnames) must resolve from whatever host actually runs `docker compose pull` — this is the host OS's own `/etc/resolv.conf`, not just `dockerd`'s `daemon.json` `dns` key (that field only configures DNS *inside containers Docker creates*, not the daemon's own outbound pulls). On this LXC, DHCP (`dhclient`) rewrites `/etc/resolv.conf` to the LAN router (`192.168.15.1`), which returns NXDOMAIN for `*.lab.marioverde.com.br`; `/etc/dhcp/dhclient.conf` therefore carries `prepend domain-name-servers 100.100.100.100;` so Tailscale's MagicDNS split route for `lab.marioverde.com.br` stays first after every lease renewal. Confirm with `getent hosts registry.lab.marioverde.com.br` if a pull ever fails with a DNS lookup error.

## Troubleshooting

- **`SQLITE_CANTOPEN` on backend startup**: fix `./data` ownership, see above.
- **Compose refuses to start: `APP_ORIGIN must be set…` / `PUBLIC_BACKEND_URL must be set…`**: add the variable to the stack environment (Komodo) and redeploy.
- **`POST /api/*` returns 403 from the frontend**: the browser's `Origin` header doesn't match `APP_ORIGIN` — use the exact public origin, HTTPS, no trailing slash.
- **OIDC login redirects to a wrong host**: `PUBLIC_BACKEND_URL` must be the public backend origin (never `http://backend:3000`); `OIDC_FRONTEND_CALLBACK_URL` must be on the frontend origin; both must match the hostnames used by `APP_ORIGIN`.
- **Image pull fails with a DNS lookup error**: see Host DNS note above; check resolution from the host itself, not just inside a container.
