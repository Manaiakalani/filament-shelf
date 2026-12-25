# AGENTS.md

## What this is

Filament Shelf: a self-hosted 3D-printing filament spool shelf. A small Node server (`server/server.mjs`, no runtime dependencies) serves the page and JSON API, with accounts/sessions/shelf data stored in `data/` on disk. The frontend is React + Recharts built into a single server template by `app/build-server.mjs` (esbuild). Ships as a hardened Docker image; Docker is optional for running.

## Commands

```bash
# Build frontend (required before tests/server):
cd app && npm ci --no-audit --no-fund && npm run build

# Tests (run from repo root; CI runs `node --test` after building app/):
node --test

# Run with Docker (normal path):
cp .env.example .env
docker compose up -d --build          # http://localhost:3026 (HOST_PORT)
docker compose --profile tunnel up -d --build   # with Cloudflare Tunnel

# User management inside the container:
docker compose exec app node server/users.mjs add <name>   # add|passwd|signout|remove|list
```

There is no lint or typecheck script in the repo.

## CI / Deploy

`.github/workflows/security.yml`: Node 22, builds `app/`, runs `node --test`, plus a Trivy filesystem scan (`vuln,secret`, HIGH/CRITICAL fail). No deploy target — users self-host via `compose.yaml` / `Dockerfile`.

## Architecture & pitfalls

- `server/` holds `server.mjs` (HTTP + API), `lib.mjs`, `shelf.mjs`, `users.mjs`, `restore.mjs`, and HTML templates; `test/` uses Node's built-in test runner against server modules. `app/src` is the React UI; `app/build-server.mjs` produces `dist-server/` bundled into the image.
- The runtime image is read-only with dropped caps, no npm, and `data/` as the only volume (`DATA_DIR=/data`); `entrypoint.sh` fixes `/data` ownership then drops privileges. Don't add runtime npm deps or write outside `/data` and `/tmp`.
- `TRUST_PROXY=cloudflare` and `PUBLIC_ORIGIN` must only be set when a Cloudflare Tunnel is actually in front; otherwise leave empty. `BIND_ADDRESS=127.0.0.1` keeps it local-only. `SETUP_KEY` protects first-account creation when reachable beyond LAN.
- Auth details matter: passwords are scrypt-hashed, invite/reset links stored as SHA-256 hashes and single-use (7-day expiry), removing a user keeps their shelf file. Don't weaken these.
- `data/` (shelves, users, sessions, backups) and `.env` are user state/secrets — never commit them. Backups/restore flows live in Settings (`server/restore.mjs`).
