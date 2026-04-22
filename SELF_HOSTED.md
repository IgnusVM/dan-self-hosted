# Self-Hosting DAN

DAN runs as a single Docker container with an embedded SQLite database. Pull the image, set a handful of environment variables, and you're live. No external database, no Redis, no complex setup.

## Quick Start

```bash
# 1. Make a directory for DAN
mkdir dan && cd dan

# 2. Create a minimal docker-compose.yml (see template below)
curl -O https://raw.githubusercontent.com/IgnusVM/dan-self-hosted/main/docker-compose.example.yml
mv docker-compose.example.yml docker-compose.yml

# 3. Set a JWT secret (generates a random one)
echo "JWT_SECRET=$(openssl rand -base64 48)" > .env

# 4. Launch
docker compose up -d
```

Open `http://localhost:3000` — the first user to register becomes the admin.

## Minimal `docker-compose.yml`

```yaml
services:
  dan:
    image: ignusvm/dan:latest
    ports:
      - "3000:3000"
    volumes:
      - dan-data:/app/data
    environment:
      - DATABASE_URL=file:/app/data/dan.db
      - DEPLOYMENT_MODE=self_hosted
      - JWT_SECRET=${JWT_SECRET}
      - NEXT_PUBLIC_ASSET_BASE_URL=https://malevolentgods-dan-assets.s3.amazonaws.com
    restart: unless-stopped

volumes:
  dan-data:
```

## Environment Variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `JWT_SECRET` | **Yes** | — | Long random string for signing session tokens. Use `openssl rand -base64 48`. |
| `DATABASE_URL` | **Yes** | `file:/app/data/dan.db` | SQLite path. Must match your volume mount. |
| `DEPLOYMENT_MODE` | **Yes** | `self_hosted` | Keep as `self_hosted`. |
| `NEXT_PUBLIC_ASSET_BASE_URL` | Recommended | empty | Points at our public S3 bucket for game assets. Fine to use as-is. |
| `APP_URL` | Optional | auto | Full public URL of your DAN instance. Only needed behind a reverse proxy. |
| `SKIP_SRD_SEED` | Optional | `0` | Set to `1` to skip the D&D 5e SRD seed on first boot (offline installs). |
| `OPENCLAW_ALLOWED_HOSTS` | Optional | empty | Comma-separated allowlist of OpenClaw server hostnames (security). |

Cloud-only variables (ignored in self-hosted mode): `RESEND_API_KEY`, `FROM_EMAIL`, `STRIPE_*`, `BYPASS_STRIPE`.

## First Boot

The container runs `prisma db push` and `node prisma/seed.js` on startup. The seed fetches D&D 5e SRD data (creatures, spells, items, etc.) from `dnd5eapi.co` — this takes 30–60 seconds. If the API is down or you're air-gapped, set `SKIP_SRD_SEED=1` and populate SRD content later from the admin settings.

Subsequent boots are instant — the seed is idempotent and skips already-populated tables.

## User Accounts

- The **first user to register** becomes the admin automatically.
- Every subsequent user needs an **invite code** (generate one in Settings → Admin → Users & Access).
- No user limit — add as many people as your server can handle.

## AI Providers

DAN doesn't ship with AI keys. Each admin configures their own provider(s) under Settings → AI Keys:
- Anthropic (Claude)
- OpenAI (GPT)
- Ollama (local models)
- OpenClaw (self-hosted AI gateway)

Users pay their provider of choice directly — DAN just routes the requests.

## Reverse Proxy + HTTPS

DAN runs HTTP on port 3000. For a public deployment, put nginx/caddy/traefik in front for TLS:

**Caddy example** (drop into `/etc/caddy/Caddyfile`, Caddy auto-provisions Let's Encrypt):

```
dan.yourdomain.com {
    reverse_proxy localhost:3000
}
```

**nginx example**:

```nginx
server {
    listen 443 ssl http2;
    server_name dan.yourdomain.com;
    ssl_certificate /etc/letsencrypt/live/dan.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dan.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        client_max_body_size 10m;
    }
}
```

Set `APP_URL=https://dan.yourdomain.com` in your `.env` when behind a proxy.

## Upgrading

```bash
docker compose pull
docker compose up -d
```

Schema migrations run automatically on startup via `prisma db push --accept-data-loss`. Always back up `dan-data` volume before upgrading major versions.

## Backups

Your entire DAN instance lives in the `dan-data` volume. Back it up with:

```bash
docker run --rm -v dan-data:/data -v $(pwd):/backup alpine \
    tar czf /backup/dan-backup-$(date +%Y%m%d).tar.gz -C /data .
```

Restore by extracting over an empty `dan-data` volume.

## Troubleshooting

**Port 3000 already in use**: change the first `3000` in `ports:` to a free port, e.g. `"8080:3000"`.

**"Invalid JWT_SECRET" errors**: your `.env` is missing a value or the secret changed between restarts. Keep it stable or all existing sessions invalidate.

**Images/3D assets broken**: confirm `NEXT_PUBLIC_ASSET_BASE_URL` is set at *build time* (it's a build-arg in Dockerfile). Using the published image, this is baked in — no action needed.

**Can't send emails**: self-hosted doesn't send email by default. Email features (verification, notifications) are cloud-only. To enable SMTP, set SMTP settings in the admin panel.

**D&D SRD didn't seed**: check container logs for `dnd5eapi.co` errors. Rerun with:
```bash
docker exec -it <container> node prisma/seed.js
```

## Community & Support

- Cloud version: [distributed-authoring-nexus.com](https://distributed-authoring-nexus.com)
- Setup / compose issues: [github.com/IgnusVM/dan-self-hosted/issues](https://github.com/IgnusVM/dan-self-hosted/issues)
- App bugs / feature requests: email the maintainers (in-app feedback)

## License

The setup files in this repo — `docker-compose.example.yml`, `SELF_HOSTED.md`, and `README.md` — are MIT-licensed. Use them however you want.

The DAN application image itself (`ignusvm/dan` on Docker Hub) is proprietary software. You're permitted to run it on your own servers for personal or internal business use at no cost. Redistribution, resale, or offering DAN as a hosted service to third parties is not permitted. Full terms at [distributed-authoring-nexus.com/terms](https://distributed-authoring-nexus.com/terms).
