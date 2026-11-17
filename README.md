# Hermes Agent — Railway Template

Deploy [Hermes Agent](https://github.com/NousResearch/hermes-agent) on Railway from the official Nous Research image, with the dashboard, a persistent volume, and s6 process supervision.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/hermes-agent-13?utm_medium=integration&utm_source=button&utm_campaign=hermes-agent)

Template: <https://railway.com/deploy/hermes-agent-13>

## What the template provisions

| Setting | Value |
|---|---|
| Start command | `/usr/local/bin/hermes-railway-entrypoint gateway run` |
| Volume mount | `/data` |
| Public port | `8080` |
| Health-check path | `/api/status` |
| Replicas | `1` |
| Restart policy | `ON_FAILURE`, 10 retries |

Hermes keeps all state under `/data/.hermes` (config, sessions, memory, skills, profiles, channel credentials), so the volume is what makes redeploys safe. The image itself is stateless.

## Variables

```dotenv
ADMIN_USERNAME=admin          # required — dashboard login
ADMIN_PASSWORD=<your choice>  # required — dashboard login
PORT=8080                     # optional — the entrypoint defaults to 8080
```

The template prompts for `ADMIN_USERNAME` and `ADMIN_PASSWORD` at deploy time, so every deployment gets its own login rather than a shared baked-in password. If `ADMIN_PASSWORD` is left empty, the entrypoint generates one and prints it to the deploy logs.

A stable 32-byte dashboard session-signing secret is derived from the password, so logins survive restarts without extra configuration. To rotate sessions independently later, set `HERMES_DASHBOARD_BASIC_AUTH_SECRET` to at least 32 random bytes (for example `openssl rand -base64 32`). Rotating it logs dashboard users out; it does not change the password or any Hermes data.

The Dockerfile supplies the remaining official variables:

```dotenv
HERMES_HOME=/data/.hermes
HERMES_WRITE_SAFE_ROOT=/data/.hermes
HERMES_LAZY_INSTALL_TARGET=/data/.hermes/lazy-packages
HERMES_DASHBOARD=1
HERMES_DASHBOARD_HOST=0.0.0.0
HERMES_GATEWAY_BOOTSTRAP_STATE=running
```

`docker-entrypoint.sh` maps `PORT` (and the legacy `ADMIN_*` names) onto the official `HERMES_DASHBOARD_*` variables, then execs the upstream `/init`. It does not modify `config.yaml`.

Provider credentials, messaging channels, models, skills and profiles are set up through the dashboard and persisted under `/data/.hermes`.

## Image pin

The Dockerfile is pinned to this official image:

```text
nousresearch/hermes-agent:v0.23.1@sha256:276d44685c65c0cb2a25f190b63c65c8906f9dc76486fb1c05ae71b5826bda08
```

Keep both the tag and the digest: the tag makes the running release checkable at a glance, the digest makes builds reproducible.

## Upgrading Hermes

1. Check the latest stable release in [nousresearch/hermes-agent releases](https://github.com/NousResearch/hermes-agent/releases) and match it to a Docker Hub tag.
2. Read the manifest digest from `https://hub.docker.com/v2/repositories/nousresearch/hermes-agent/tags/<TAG>` — the top-level `digest` field, not the per-architecture ones.
3. Update the `FROM` line in `Dockerfile` and the pinned-image block above.
4. Push to `main`. Railway rebuilds and restarts; existing deployments keep their volume.

Do not use `latest`, and never pin a `-desktop` variant — it carries a different manifest digest and ships an image the gateway does not run.

See the official [Hermes Docker documentation](https://hermes-agent.nousresearch.com/docs/user-guide/docker) for image behaviour and configuration details.

## Local run

```bash
PORT=8080 ADMIN_USERNAME=admin ADMIN_PASSWORD=local-dev docker compose up --build
```
