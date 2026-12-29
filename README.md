# Hephaestus (Container Registry)

Self-hosted sovereign Docker Registry v2 and read-only web UI for the Yggdrasil Docker Swarm cluster.

## Services

| Service | Hostname / Port | Purpose |
| :--- | :--- | :--- |
| `registry` | `registry.<DOMAIN_NAME>` (`:5000`) | Docker Registry v2 server (anonymous pull, `htpasswd` auth for push) |
| `registry-ui` | `registry-ui.<DOMAIN_NAME>` (`:80`) | Read-only catalog UI (`GET`/`HEAD`/`OPTIONS`), protected by Authentik SSO |

## Prerequisites

- Docker Swarm cluster with external `aether-net` overlay network
- Traefik reverse proxy and Authentik Embedded Outpost (`authentik@docker` middleware)
- Host storage `/mnt/storage/registry` provisioned via `yggdrasil-os` (`hosts/setup_gaia.sh`)
- GitHub Actions config: `DOMAIN_NAME` (var), `REGISTRY_HTTP_SECRET` (secret), `REGISTRY_HTPASSWD` (secret)

## Deployment

Automated via `.github/workflows/deploy.yml` on push to `main` (runs on `[self-hosted, gaia]`).

Manual deployment via `yggdrasil-os`:

```bash
curl -fsSL https://raw.githubusercontent.com/yggdrasil-lab/yggdrasil-os/main/deploy/deploy.sh -o /tmp/deploy.sh
chmod +x /tmp/deploy.sh
/tmp/deploy.sh "hephaestus" docker-compose.yml
```

## Documentation & Companion Repos

- **Canonical Vault Reference**: [Hephaestus Stack.md](../../second-brain/Areas/90-Infrastructure/Hephaestus/Hephaestus%20Stack.md) (`Areas/90-Infrastructure/Hephaestus/Hephaestus Stack.md`) for architecture diagrams, credentials, LAN pinning, and operational procedures.
- **Companion Repos**: `yggdrasil-os` (host provisioning and `deploy.sh`), `cerberus` (Traefik ingress and Authentik SSO).
