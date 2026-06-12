# Meet — Docker Compose deployment

Prod-oriented Docker Compose layout for [Meet](https://github.com/suitenumerique/meet).

> The root `compose.yml` of the repository is the **development** stack. Use the files in this folder to deploy Meet in production.

## Layout

```
deploy/docker/
├── compose.yml              # Main production compose file
├── env.d/                   # (you provide) postgres / backend / common env files
└── examples/
    ├── keycloak/            # Sample OIDC provider
    └── nginx-proxy/         # Sample reverse proxy with Let's Encrypt
```

## Getting started

See the [installation walkthrough](../../docs/installation/compose.md) — it covers env files, OIDC, Postgres, Redis, LiveKit, mail and reverse-proxy setup end to end.

Quick sketch:

```bash
mkdir -p meet/env.d && cd meet

# Fetch the compose file and example env files
curl -o compose.yml https://raw.githubusercontent.com/suitenumerique/meet/refs/heads/main/deploy/docker/compose.yml
curl -o .env             https://raw.githubusercontent.com/suitenumerique/meet/refs/heads/main/env.d/production.dist/hosts
curl -o env.d/common     https://raw.githubusercontent.com/suitenumerique/meet/refs/heads/main/env.d/production.dist/common
curl -o env.d/postgresql https://raw.githubusercontent.com/suitenumerique/meet/refs/heads/main/env.d/production.dist/postgresql

# Pin to a tagged release before going to production
docker compose up -d
docker compose run --rm backend python manage.py migrate
```

## Other deployments

* Kubernetes/Helm: see [`deploy/kubernetes/`](../kubernetes/).
* PaaS (Scalingo, Clever Cloud, …): see [`deploy/paas/`](../paas/).
