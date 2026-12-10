# CLAUDE.md — Self-hosted Authelia auth layer (Raspberry Pi)

This repository is a **reproduction manual**, not a backup. It is authored once,
up front, and contains everything needed to stand the whole auth layer up on a
bare Pi from scratch. The running Pi is **disposable, derived state** — the
output of applying this repo, never a source of truth. Nothing is ever pushed
back from the Pi. If the SD card dies, you rebuild from this repo from zero;
that is the intended recovery path, not a failure mode.

Two consequences shape everything below:
- **Instructions must be complete.** If a rebuild needs a step that only lived
  in someone's head, the "clean from scratch" promise is broken. Every value to
  be filled has a documented procedure, not just a blank.
- **Secrets are regenerated, never stored.** This repo holds the *method*
  (`openssl rand`, the hash command), never the values. A fresh card gets fresh
  secrets by following the procedure.

Generate the two Docker Compose stacks and a `SETUP.md` runbook from this spec.
Follow the **hard invariants** exactly. Where you see `<FILL:...>`, leave the
token and its inline guidance for the operator; never invent values.

---

## 1. What is being built

A single self-hosted authentication layer fronting multiple personal apps on a
Raspberry Pi (arm64). One Authelia instance protects every app via the reverse
proxy; log in once and every app under the same parent domain is covered (SSO).

Request path:

```
browser → edge nginx (native on Pi, terminates TLS)
        → docker nginx (runs auth_request, injects Remote-* headers)
        → app container
```

Why two nginxes: the **edge nginx is native on the Pi** (it already serves other
things and terminates TLS) and is **OUT OF SCOPE for this repo** — configured by
hand on the host. This repo produces only what runs in Docker. The edge is a
dumb forwarder; all auth happens one hop in, at the docker nginx.

Deliverable tree:

```
.
├── CLAUDE.md                 # this file
├── SETUP.md                  # the from-bare-Pi runbook you generate
├── auth/                     # STACK 1 — owns the proxy network
│   ├── compose.yml           # docker nginx + authelia
│   ├── nginx/
│   │   ├── conf.d/           # server blocks, one per protected app
│   │   └── snippets/         # proxy.conf, authelia-location.conf, authelia-authrequest.conf
│   └── authelia/
│       ├── configuration.yml
│       ├── users_database.yml
│       └── secrets/          # gitignored; generated on the Pi (see §6 step 3)
└── sample-app/               # STACK 2 — template app, joins proxy net as external
    └── compose.yml
```

Add a `.gitignore` containing `auth/authelia/secrets/`.

---

## 2. Hard invariants — NEVER violate

1. **No app or Authelia container publishes host ports.** The ONLY published
   port in the whole system is the docker nginx, bound to loopback:
   `127.0.0.1:8080:80`. Reachability comes from being on the `proxy` network,
   not from `ports:`. The loopback bind is what forces all traffic through the
   edge (and thus through TLS); without it the LAN could hit the docker nginx
   directly and skip TLS, breaking Authelia's redirects.
2. **Databases / internal services join ONLY their app's private network**,
   never the shared `proxy` network. A db on `proxy` widens the blast radius for
   no reason. Only things nginx must forward to belong on `proxy`.
3. **Preserve the real public `Host` end to end.** Never rewrite it to an
   internal name. Hostname indirection was explicitly considered and rejected —
   it adds a second vocabulary to keep in sync without reducing duplication.
4. **`authelia_url` and the session cookie `domain` are always the external
   public domain**, never an internal name. These are browser-facing: Authelia
   builds redirect URLs and scopes the SSO cookie from them. An internal value
   here sends the browser somewhere it can't resolve → broken login.
5. **Every nginx `location` that proxies to an app MUST include the authrequest
   snippet.** A path that reaches an app without it is an auth bypass, and
   because the app trusts `Remote-User`, also an identity-spoof surface.
6. **nginx must SET `Remote-*` headers, overwriting any inbound value** — never
   forward client-supplied identity headers. `proxy_set_header Remote-User
   $user` clobbers forged inbound headers, but only on paths that include the
   snippet (hence invariant 5).
7. **At least one `access_control` rule enforces `two_factor`; the auth portal
   host has a `bypass` rule.** The `two_factor` rule is also what makes the TOTP
   enrollment screen appear — with only `one_factor` rules, the portal logs in
   and never offers TOTP setup (looks like a bug, isn't). The portal needs
   `bypass` or it deadlocks its own login.
8. **TOTP is time-based → the Pi's clock MUST be synced** (`systemd-timesyncd`
   or `chrony`). The Pi has no RTC; if it drifts offline, codes stop verifying.
   This is a prerequisite step in SETUP.md, not an afterthought.

---

## 3. Build-it-this-way decisions (do not substitute alternatives)

**Authelia**
- Credentials: **file backend** (`users_database.yml`). Single user, no signup,
  no password-reset flows — provisioned by hand, which is the whole point.
- TOTP secrets / persistent data: **SQLite** storage backend (a local file).
  Note: the *password* lives in `users_database.yml`, but the *TOTP secret*
  lives in SQLite — two separate stores. This is why TOTP enrollment survives a
  container restart.
- Sessions: **memory** provider. No Redis. Cost: re-login after an Authelia
  restart (not re-enrollment — TOTP is in SQLite). Acceptable for a solo
  operator; Redis would be another running service for a benefit you won't feel.
- Secrets via `_FILE` env vars pointing at mounted files — NOT inline in
  `configuration.yml`. Do not put secret values in the YAML.
- Target the **Authelia 4.38+ config schema** (older layouts are wrong):
  - `server.address` (e.g. `tcp://:9091`) — not `server.host`/`port`.
  - `identity_validation.reset_password.jwt_secret` — not top-level `jwt_secret`.
  - `session.cookies` as a **list** with `domain` + `authelia_url` — not flat
    `session.domain`.
  - `storage.local.path` + `storage.encryption_key`.
  - `notifier.filesystem.filename` (no SMTP; single user).

**nginx (docker)**
- authz endpoint is **`/api/authz/auth-request`** (moved here in 4.38; older
  `/api/verify` examples redirect-loop).
- Authelia upstream referenced by container name `authelia:9091`. Because it's
  used via a variable, the docker nginx needs **`resolver 127.0.0.11
  valid=30s;`** (Docker embedded DNS) or it fails to re-resolve when Authelia
  restarts.
- Three snippets:
  - `proxy.conf` — forwarded headers (`Host`, `X-Forwarded-*`, real-ip).
  - `authelia-location.conf` — the internal `/internal/authelia/authz`
    subrequest location (goes once per protected server block).
  - `authelia-authrequest.conf` — the `auth_request` directive + `Remote-*`
    injection + modern redirect via `$upstream_http_location` (goes in each
    protected `location`).

**TLS / certbot** — host-side context to DOCUMENT in SETUP.md; certbot is NOT in
this repo and NOT in Docker.
- TLS terminates at the **native edge nginx only**; docker nginx speaks plain
  HTTP internally. So certbot is a single-location concern — one cert store, one
  renewal timer, on the host.
- **Per-host certs via HTTP-01 + webroot.** No wildcard, no DNS-01 (decided:
  not worth the DNS-plugin tax at this scale).
- `certbot certonly --webroot` so certbot does **not** rewrite nginx config;
  edge server blocks are hand-authored and reference
  `/etc/letsencrypt/live/<domain>/` directly.
- A shared acme-challenge location serving `/.well-known/acme-challenge/` from a
  local webroot must be included in each edge server block **above** the
  proxy_pass — otherwise the challenge gets forwarded into Docker and validation
  fails (Let's Encrypt is trying to reach the edge).
- Port 80 stays open to the internet permanently (HTTP-01 re-validates ~every
  60d at renewal, not just at issuance).

---

## 4. Networks

- The **auth stack owns and creates** the `proxy` network (named bridge).
- The **sample-app stack references it as `external: true`** and does NOT create
  it. The app container joins both `proxy` (so nginx can reach it by name) and
  its own private network (for any db/cache).
- This `external` reference is the ONLY coupling between stacks. New real apps
  later are their own repos, each joining `proxy` as external — no git coupling.

---

## 5. Per-app source of truth

Each app is fully described by five values:

```
{ name, public_host, container, port, policy }
```

Mapping: `public_host` drives DNS + edge cert + edge server block + docker nginx
server block + Authelia rule. `container`+`port` drive the docker nginx
upstream. `policy` is the one Authelia rule (`bypass` | `one_factor` |
`two_factor`).

### Add-an-app checklist (document in SETUP.md)

1. **DNS** — point `public_host` at the Pi's public IP.
2. **Edge cert** — `certbot certonly --webroot -w <webroot> -d <public_host>`.
3. **Edge nginx** — server block → `127.0.0.1:8080`, preserving `Host` +
   `X-Forwarded-*`; include the acme-challenge snippet above the proxy_pass.
4. **App container** — add to its stack on `proxy` (+ private net if it has a db).
5. **Docker nginx** — server block matching `public_host`, including the location
   + authrequest snippets, proxy_pass to `container:port`.
6. **Authelia** — one `access_control` rule: `public_host → policy`.

Reload edge nginx, reload docker nginx, reload Authelia — all hot.

**Auth vs authorization:** SSO means one login proves *identity* to every host
under the parent. Each host still decides *authorization* independently via its
rule — a `two_factor` host steps you up even mid-session; a `subject`/group rule
can return 403 to an authenticated user. Shared authentication, per-app
authorization.

**Domain boundary:** new *subdomain* of the existing parent → SSO works, session
config untouched. New *registrable domain* → add another `session.cookies`
entry; SSO does NOT span it (separate browser cookie, by cookie rules).

---

## 6. Deployment — bare Pi, over SSH from a desktop on the LAN

Driving model: **plain SSH.** `ssh <pi>`, run compose there. The CLI, the
daemon, the compose files, and the bind-mount sources are all Pi-side; the
desktop is just the terminal. (A Docker context from the desktop also works but
is not used here — it ships commands, not files, so config must be on the Pi
either way, and it buys nothing for one prebuilt-image Pi.)

**Why ordering matters:** images ship the *programs* (nginx, Authelia); the
mounted files ship the *behavior*. The stock images start with no config and do
nothing useful. So config must exist on the Pi **before** `up`. The order is
fixed:

1. **Prerequisites on the Pi:**
   - Docker Engine + compose plugin installed.
   - Clock sync on: `timedatectl` shows "System clock synchronized: yes"
     (enable `systemd-timesyncd` or `chrony` if not). Required for TOTP.
   - SSH access from the desktop.
2. **Land the config tree on the Pi.** Operator's choice of transport — name the
   step, stay tool-agnostic. Example:
   `rsync -avz --delete ./ <FILL:PI_SSH e.g. martial@pi.local>:~/homelab-auth/`
   (or `scp -r`, or a one-time `git clone`). Nothing is pushed back afterward.
3. **Generate secrets + the password hash ON THE PI** (never on the desktop;
   created where used, never crossing the LAN):
   - Three random secrets:
     `for f in jwt session storage; do openssl rand -hex 32 > auth/authelia/secrets/$f; done && chmod 600 auth/authelia/secrets/*`
   - argon2 password hash, from the Authelia image itself:
     `docker run --rm authelia/authelia:4 authelia crypto hash generate argon2`
     Run it, enter your password at the prompt (so plaintext never lands in
     shell history), paste the `$argon2id$...` output into `users_database.yml`
     at `<FILL:ARGON2_HASH>`.
4. **Bring up the auth stack:** `cd auth && docker compose up -d`.
5. **Bring up the sample app:** `cd sample-app && docker compose up -d`.
6. **Verify** (see §7).

**arch note — the Pi is NOT plain arm64:** the production Pi
(`frenchcommando@raspberrypi`) has a **64-bit kernel but a 32-bit (armv7l)
userspace** (`uname -m`=aarch64, `getconf LONG_BIT`=32), with old Docker 20.10.
Consequences:
- **Stock light images run fine, unchanged** — `authelia/authelia`, `nginx`,
  `postgres`, `traefik/whoami` all have armv7 variants and just work. This whole
  auth stack needs nothing special.
- **An app that builds its own heavy image must NOT build on the Pi.** Docker
  pulls armv7 wheels; a heavy-Python stack then compiles from source and can hit
  hard walls (e.g. polars does not compile on 32-bit ARM at all). The supported
  path is a **arm64 cross-build on a desktop**
  (`docker buildx --platform linux/arm64`), `docker save` → `scp` → `docker load`
  on the Pi, run with `security_opt: [seccomp=unconfined]` (old Docker SIGSYS's
  arm64 under default seccomp). The 64-bit kernel runs the arm64 image natively;
  the `platform … does not match host (linux/arm/v7)` warning is expected/benign.
  See the `fixings-service` repo's `CLAUDE.md` for the full recipe.
- A genuinely wrong-arch image still fails at runtime with `exec format error`.

---

## Deployed hosts (keep the repo in sync with the Pi)

The Pi runs a **copy** of `auth/` in `~/homelab-auth/auth/` (not a git checkout). Every change made
there must land in this repo too, and the repo is never copied over the Pi wholesale: diff first.
As of 2026-12-09 the two match (except `users_database.yml` and `secrets/`, which stay on the Pi).

| Host | Policy | docker nginx | Upstream | Edge cert |
|---|---|---|---|---|
| auth.volatility.fit | bypass (portal) | `auth-portal.conf` | authelia:9091 | `http.nyc` (SAN) |
| whoami.volatility.fit | two_factor | `sample-app.conf` | sample-app | `http.nyc` (SAN) |
| data.volatility.fit | two_factor | `fixings.conf` | fixings-service | `http.nyc` (SAN) |
| fit.volatility.fit | two_factor | `fit.conf` | fit-service:8000 | `fit.volatility.fit` |
| cos.volatility.fit | two_factor | `cos.conf` | pyamcos:8000 | `cos.volatility.fit` |
| trade.volatility.fit | two_factor | `trade.conf` | 192.168.1.10:8080 (Windows PC, LAN) | `trade.volatility.fit` |
| rough.volatility.fit | two_factor | `rough.conf` | rough-vol:80 (static, `~/rough-vol`) | `rough.volatility.fit` |
| sniper.volatility.fit | two_factor | `sniper.conf` | sniper:80 (static, `~/sniper`) | `sniper.volatility.fit` |
| prediction.volatility.fit | two_factor | `prediction.conf` | prediction:8000 (prediction-markets repo, `~/prediction-markets`) | `prediction.volatility.fit` |

Edge server blocks for all of them are in `/etc/nginx/sites-enabled/volatility-auth` on the Pi
(hand-authored, certbot-managed TLS). `trade` is the only one with a WebSocket (`/ws/live`): its edge
block passes `Upgrade: $http_upgrade` and `Connection: $http_connection`, and the docker side uses
the `$connection_upgrade` map in `00-maps.conf`.

`trade.conf` also includes `conf.d/trade-token.inc` (on the Pi only, gitignored, mode 600): one
`proxy_set_header X-API-Token "<THETA_API_TOKEN>";` line, after the Authelia auth_request, so the
theta-trading control plane gets its API token only on requests that passed two_factor and the
phone never types it. Write it with LF line endings. If the token changes in theta-trading's
`config/.env`, rewrite the file and `docker exec auth-nginx-1 nginx -s reload`.

---

## 7. Verification (put in SETUP.md)

- `docker compose config` — compose parses.
- `docker compose exec nginx nginx -t` — nginx config valid.
- Browse to a protected host → expect redirect to the Authelia portal.
- Log in, enroll TOTP, reach the app → confirm the app sees `Remote-User`.
- `timedatectl` — clock synced (else TOTP fails verification).
- `certbot renew --dry-run` on the host (edge).
- **Redirect loops or wrong-host bounces** point to a forwarded-header or
  `authelia_url` mistake (invariants 3–4), not an app bug.

---

## 8. Out of scope — do NOT introduce

- Internal TLS between hops (single trusted host).
- Hostname indirection / internal-name rewriting (rejected; keep real Host).
- Config templating / generators (premature at this scale).
- Redis (memory session provider is the decision).
- Pushing anything back from the Pi to git (the Pi is derived, not a source).
- Editing or generating the native edge nginx config (host-side, by hand).

---

## 9. `<FILL:...>` tokens — each needs a real value AND inline how-to

When generating files, render each token with a short comment telling the
operator how to produce the value, so a from-scratch rebuild needs nothing
off-page:

- `<FILL:PARENT_DOMAIN>` — your registrable domain, e.g. `example.com`. Used for
  the session cookie `domain` and `totp.issuer`.
- `<FILL:APP_HOST>` — each app's public hostname, a subdomain of PARENT_DOMAIN.
- `<FILL:CERTBOT_EMAIL>` — for Let's Encrypt expiry/security notices.
- `<FILL:ARGON2_HASH>` — generate per §6 step 3; paste the full `$argon2id$...`.
- `<FILL:BASE_IMAGE>` / `<FILL:APP_PORT>` / `<FILL:APP_POLICY>` — per app; the
  app is built from its own Dockerfile (arm64; see §6), so this is the build's
  base image, not a pulled app image. policy ∈ {bypass, one_factor, two_factor}.
- `<FILL:USERNAME>` / `<FILL:DISPLAY_NAME>` / `<FILL:EMAIL>` — the single
  file-backend user in `users_database.yml`.
- `<FILL:DB_IMAGE>` / `<FILL:DB_NAME>` / `<FILL:DB_USER>` — the sample app's
  private db (arm64 image, e.g. `postgres:alpine`; its password is a generated
  secret file, not a token — see below).
- `<FILL:TZ>` — e.g. `America/New_York`; keep accurate (TOTP).
- `<FILL:PI_SSH>` — SSH target, e.g. `martial@pi.local`, + on-Pi deploy path.

The secret *files* are NOT tokens — they are generated on the Pi and never
appear in the repo: `auth/authelia/secrets/{jwt,session,storage}` (§6 step 3)
and `sample-app/secrets/db_password` (created at sample-app bring-up).
