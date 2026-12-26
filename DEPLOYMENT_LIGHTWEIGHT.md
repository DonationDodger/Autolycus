# Lightweight production deployment

This deployment keeps the API, Discord bot, scanner, and React frontend. It removes
the default local Redis service (the application cache already supports per-process
memory storage), limits request and database concurrency, and caps service resources.
MongoDB remains external; use a managed MongoDB service rather than hosting a second
database server on a 1 GiB VPS.

The Compose memory ceilings total 680 MiB without TLS termination, or 744 MiB with
Caddy. These are hard ceilings, not reserved memory or a substitute for observing
the real workload. A 1 GiB host must also run Linux and Docker, so use a minimal OS,
keep other workloads off the VPS, monitor `docker stats`, and test with representative
Discord guild, nation-cache, and request volumes. A scanner or API container that
reaches its limit will be OOM-killed and restarted; increase that service's limit only
if the host has measured headroom. The repository does not include production
credentials or a representative live data set, so no claim is made that every
deployment workload has been benchmarked on a 1 GiB machine.

## Requirements and installation

- A 64-bit Linux VPS with at least 1 GiB RAM, Docker Engine, and the Docker Compose v2
  plugin.
- A MongoDB database reachable from the VPS (MongoDB Atlas is suitable).
- A Politics & War API key and a Discord application/bot.
- For public HTTPS: a domain whose A/AAAA records point to the VPS, inbound TCP 80
  and 443, and a working email address for ACME. Cloudflare Tunnel is also supported.
- Git LFS, needed to fetch the bundled city-build database. The tracked database in
  this revision is about 932 MiB; allow at least 1.2 GiB of free disk space for it,
  plus space for Docker images, mutable caches, logs, and backups.

Install Docker Engine and the Compose plugin using the official instructions for your
Linux distribution. Then:

```sh
git clone --branch lightweight-1gb https://github.com/DonationDodger/Autolycus.git autolycus
cd autolycus
git lfs install
git lfs pull --include="data/city_builds.db"
cp .env.example .env
chmod 600 .env
```

Edit `.env` as described below. Build the shared Python image and frontend image
separately so the memory-intensive frontend build never overlaps another image
build, then start the production stack with automatic HTTPS:

```sh
docker compose -f docker-compose.lightweight.yml build api
docker compose -f docker-compose.lightweight.yml build frontend
docker compose -f docker-compose.lightweight.yml --profile prod up -d
```

The bot and scanner reuse the API's Python image. Do not replace these sequential
build commands with a multi-service `build` or `up --build`: Compose may build images
in parallel, which can exceed the host's available memory.

For a private smoke check without public TLS, leave the `prod` profile off; the site
is available only from the VPS at `http://127.0.0.1:8080`. Do not expose that port
publicly. Follow container startup and memory with:

```sh
docker compose -f docker-compose.lightweight.yml ps
docker compose -f docker-compose.lightweight.yml logs -f api bot scanner
docker stats
curl -fsS https://YOUR_DOMAIN/api/health
```

The first scanner pass creates and populates `data/nations.db` and `data/alliances.db`.
The LFS-tracked `data/city_builds.db` provides build data immediately. The incremental
nation scan runs once at startup and then every 15 minutes; the P&W subscription
continues to apply live updates between safety scans. Full nation scans run every six
hours and alliance scans hourly.

In the Discord Developer Portal, enable the bot's **Server Members Intent** and
register the OAuth redirect URL
`https://YOUR_DOMAIN/api/auth/discord/callback` (or the exact value of
`DISCORD_REDIRECT_URI`). For MongoDB Atlas, allow the VPS's outbound IP and use a
database user limited to the application's database.

## Environment variables

Put secrets only in `.env`; do not commit it. Required settings:

| Variable | Purpose |
| --- | --- |
| `API_KEY` | Politics & War API key used by the scanner and API. |
| `BOT_KEY` | Optional separate P&W bot key for game API flows that require it. |
| `BOT_TOKEN` | Discord bot token. |
| `DEBUG_CHANNEL` | Discord channel ID used for error/debug reports. |
| `MONGO_URI` | MongoDB connection URI. |
| `MONGO_DB` | MongoDB database name (default `main`). |
| `FLASK_ENV` | Set to `production` for deployment. |
| `SECRET_KEY` | Stable random secret used to sign sessions and tokens. Generate with `openssl rand -hex 32`. |
| `DISCORD_CLIENT_ID` / `DISCORD_CLIENT_SECRET` | Discord OAuth credentials for website sign-in. |
| `DISCORD_BOT_API_KEY` | Shared bot/API secret; keep the same value for both consumers. |
| `SITE_DOMAIN` / `ACME_EMAIL` | Required with the `prod` profile for Caddy HTTPS. |

Optional tuning and features:

| Variable | Default | Purpose |
| --- | --- | --- |
| `WAITRESS_THREADS` | `2` | API request threads; raise only after measuring CPU and memory headroom. |
| `WAITRESS_CONNECTION_LIMIT` | `64` | Maximum simultaneous API connections. |
| `WAITRESS_CHANNEL_TIMEOUT` | `30` | Waitress idle channel timeout in seconds. |
| `MONGO_MAX_POOL_SIZE` | `10` | Maximum connections in each API/bot Mongo client pool (1–100). |
| `LOG_LEVEL` | `INFO` | Python log verbosity. |
| `TRUST_PROXY_HEADERS` | `false` (the example template sets `true`) | Enable only behind Caddy or a trusted reverse proxy. |
| `AUTOLYCUS_WEB_BASE_URL` | `http://localhost:8080` | Public website URL used in bot links and OAuth callback derivation. Set to `https://YOUR_DOMAIN`. |
| `DISCORD_REDIRECT_URI` | Derived from the public URL | Optional explicit OAuth callback URL. |
| `SESSION_LIFETIME_DAYS` | `90` | Discord OAuth session lifetime. |
| `TOKEN_MAX_AGE_SEC` | `604800` | Expiration for signed API/link tokens. |
| `AUTH_TOKEN_API_KEY` | Empty | Optional secret for trusted token-generation requests. |
| `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` | Disabled | Optional browser push reminders. |
| `REMINDER_DM_RATE_PER_SECOND` | `25` | Reminder DM delivery rate (maximum 45). |
| `REMINDER_STATUS_POLL_SECONDS` | `100` | Reminder status refresh interval. |
| `AUTOLYCUS_DISCORD_INVITE_URL` | Project invite | Invite link shown when reminder DMs fail. |
| `REDIS_URL` | Empty | Optional external Redis cache. The lightweight Compose file does not start Redis. |
| `VITE_API_URL` | Empty | Frontend build-time API base; leave empty for same-origin `/api`. |
| `VITE_AUTH_TOKEN_API_KEY` | Empty | Frontend build-time value when token generation is enabled. |
| `VITE_SITE_ORIGIN` | `AUTOLYCUS_WEB_BASE_URL` | Frontend build-time public origin for page metadata. |
| `COMPOSE_PROFILES` | Empty | Set to `tunnel` to enable Cloudflare Tunnel instead of Caddy. |
| `CLOUDFLARE_TUNNEL_TOKEN` | Empty | Tunnel token when using the `tunnel` profile instead of Caddy. |

Build-time `VITE_*` values are embedded in the frontend image. Rebuild that image
after changing them:

```sh
docker compose -f docker-compose.lightweight.yml build frontend
docker compose -f docker-compose.lightweight.yml up -d frontend
```

### Cloudflare Tunnel

Set `COMPOSE_PROFILES=tunnel` and `CLOUDFLARE_TUNNEL_TOKEN` in `.env`, remove
`SITE_DOMAIN` and `ACME_EMAIL` if unused, then run
`docker compose -f docker-compose.lightweight.yml up -d` (without `--profile prod`)
after building the Python and frontend images separately as above. Configure two
published application routes in
Cloudflare: `^/api/` to `http://api:5000`, then the hostname root to
`http://frontend:80`. Keep `TRUST_PROXY_HEADERS=true` only when the tunnel is the
trusted proxy in front of the API.

## Database initialization and migrations

There is no SQL migration framework in this project. SQLite cache tables and columns
are created or extended by the scanner as P&W data arrives. MongoDB collections and
indexes are created by the application when their features are first used; the API
also ensures reminder indexes at startup. No manual migration is needed for a fresh
deployment. Preserve `data/` when upgrading so cached game data and the bundled build
database remain available.

For an upgrade, pull the desired branch/commit, back up as below, and rebuild:

```sh
git pull --ff-only
git lfs pull --include="data/city_builds.db"
docker compose -f docker-compose.lightweight.yml build api
docker compose -f docker-compose.lightweight.yml build frontend
docker compose -f docker-compose.lightweight.yml up -d
```

The automatic table/column extension is backward-compatible with existing
`nations.db` and `alliances.db`. For future schema changes, make a backup before
starting the new image and inspect scanner/API logs for SQLite errors.

## Resource and CPU settings

The Compose file sets these upper bounds for Linux containers:

| Service | Memory cap | CPU cap | Notes |
| --- | ---: | ---: | --- |
| API | 224 MiB | 0.75 CPU | Two Waitress threads by default; large raids responses may briefly increase memory. |
| Discord bot | 256 MiB | 0.50 CPU | Keeps member intent and bot features enabled; guild/member cache size varies. |
| Scanner | 160 MiB | 0.25 CPU | Sequential scans and one live P&W subscription. |
| Frontend | 40 MiB | 0.20 CPU | One Nginx worker; hashed static files are cached by browsers. |
| Caddy (optional) | 64 MiB | 0.15 CPU | Automatic HTTPS. |
| Cloudflare Tunnel (optional alternative) | 48 MiB | 0.15 CPU | Run instead of Caddy, not alongside it. |

The frontend image build caps Node's heap at 640 MiB and disables expensive
compressed-size reporting. An isolated compile with a 560 MiB heap measured about
800 MiB peak cgroup memory, but that heap was insufficient in the Docker build, so
640 MiB is retained for reliable compilation. Run the build before starting services
and do not build in parallel. A 1 GiB VPS may need temporary swap or a frontend image
built elsewhere; do not increase runtime service caps to accommodate the build.
Production Python images omit the development-only `watchfiles` package.
The API's former eight-thread default is reduced to two, connection admission is
bounded, and each Mongo client pool defaults to ten connections. Redis remains
available as an external optional cache, but no local Redis process is required.

Check cgroup/container memory after the first complete scanner pass and during normal
peak API usage. If a container repeatedly approaches its cap, do not just raise its
limit on a 1 GiB host: reduce other workloads or move to a larger VPS. If the Linux
host reports memory pressure, stop optional services and investigate rather than
relying on swap to hide an undersized deployment.

If the VPS has no swap and the isolated build runs out of memory, a temporary 2 GiB
swap file can provide build headroom. Check `swapon --show` first and do not overwrite
an existing swap file:

```sh
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
# Build the API and frontend images, then remove the temporary swap:
sudo swapoff /swapfile
sudo rm /swapfile
```

## Backups and recovery

MongoDB is external to this Compose stack. Enable Atlas automated backups or schedule
`mongodump` to a separate protected location for a self-managed MongoDB. Keep `.env`
backups encrypted and access-restricted; they contain credentials.

Example logical backup:

```sh
set -a && . ./.env && set +a
mongodump --uri="$MONGO_URI" --db="$MONGO_DB" \
  --archive="$HOME/autolycus-mongo-$(date -u +%Y%m%dT%H%M%SZ).archive.gz" --gzip
```

To make a consistent local-data backup, stop the writers, archive `data/`, then
restart them:

```sh
docker compose -f docker-compose.lightweight.yml stop api bot scanner
tar -czf "$HOME/autolycus-data-$(date -u +%Y%m%dT%H%M%SZ).tar.gz" data
docker compose -f docker-compose.lightweight.yml start
```

Copy the archive off the VPS and periodically verify it can be listed with
`tar -tzf`. Recovery: stop the stack; move the current `data` directory aside rather
than deleting it; extract the chosen archive in the repository root; verify
`data/city_builds.db` is a real SQLite file (not an LFS pointer); then start the
services and check their logs and `/api/health`.

Restore MongoDB separately from the matching Atlas snapshot or protected dump before
reopening the application to users. For a logical dump, restore into a new database
first, validate it, then set `MONGO_DB` to that database:

```sh
set -a && . ./.env && set +a
mongorestore --uri="$MONGO_URI" --archive=/path/to/verified-backup.archive.gz \
  --gzip --nsFrom="${MONGO_DB}.*" --nsTo="${MONGO_DB}_recovery.*"
```

Do not restore with destructive options such as `mongorestore --drop` until the
destination and backup have been verified.
