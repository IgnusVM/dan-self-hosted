# DAN — Self-Hosted

Setup files for running [DAN](https://distributed-authoring-nexus.com) on your own server.

**DAN** (Distributed Authoring Nexus) is a collaborative platform for creative projects — novels, D&D 5e campaigns, poetry, and music — powered by multi-provider AI. The hosted version lives at [distributed-authoring-nexus.com](https://distributed-authoring-nexus.com). This repo lets you run a private instance on your own hardware for free.

## Quick start

```bash
mkdir dan && cd dan
curl -O https://raw.githubusercontent.com/IgnusVM/dan-self-hosted/main/docker-compose.example.yml
mv docker-compose.example.yml docker-compose.yml
echo "JWT_SECRET=$(openssl rand -base64 48)" > .env
docker compose up -d
```

Open `http://localhost:3000`. The first user to register becomes admin.

See [SELF_HOSTED.md](SELF_HOSTED.md) for production setup (reverse proxy, TLS, backups, environment variables).

## What's in this repo

| File | What it does |
|------|--------------|
| `docker-compose.example.yml` | Minimal compose file — pulls the published image |
| `SELF_HOSTED.md` | Full install + config guide |
| `LICENSE` | MIT (covers this orchestration scaffolding only) |

## Image

`docker pull ignusvm/dan:latest` — published to [Docker Hub](https://hub.docker.com/r/ignusvm/dan). Built for `linux/amd64`. New releases tag `edge` (main branch) and semver tags (`2.73.3`, `2.73`, `latest`).

## License

The setup files in this repo are MIT (do anything with them). The DAN application image itself (`ignusvm/dan`) is proprietary — you can run it privately on your own server at no cost, but redistribution, resale, or offering it as a managed service to third parties is not permitted. See the Terms of Service at [distributed-authoring-nexus.com/terms](https://distributed-authoring-nexus.com/terms).

## Issues & support

- Cloud version: [distributed-authoring-nexus.com](https://distributed-authoring-nexus.com)
- Issues with these setup files: [github.com/IgnusVM/dan-self-hosted/issues](https://github.com/IgnusVM/dan-self-hosted/issues)
- App bugs / feature requests: email the maintainers (in-app feedback)
