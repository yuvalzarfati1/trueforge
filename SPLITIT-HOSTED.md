# Deploying Splitit's TrueForge in hosted mode

This explains how to run Splitit's build of TrueForge as a shared, multi-user deployment. Upstream calls this hosted mode: a server and a controller, backed by Postgres and Redis. It is written for whoever operates the cluster. Use [`SPLITIT.md`](SPLITIT.md) for how the release branches are made and which fixes they carry.

The Helm chart's own reference is [`charts/trueforge/README.md`](charts/trueforge/README.md). This page covers only what is specific to Splitit, and points into that README for the rest.

## What to deploy

- **Source:** the private repo `Splitit/Splitit.Trueforge`, at a release tag `splitit-v<version>[-<n>]`. Use the newest one, which today is `splitit-v0.189.0-2`. Never deploy upstream's image: it lacks Splitit's fixes.
- **Image:** build it from the repo-root `Dockerfile` at that tag, for `linux/amd64`. A single image serves the API, the UI and the controller (the controller runs `node dist/controller-main.js`).

  ```bash
  git clone --branch splitit-v0.189.0-2 https://github.com/Splitit/Splitit.Trueforge.git
  cd Splitit.Trueforge
  docker build --platform linux/amd64 -t <registry>/trueforge:splitit-v0.189.0-2 .
  docker push <registry>/trueforge:splitit-v0.189.0-2
  ```

  The frontend build step needs about 6 GB of Node heap. Lower it with `--build-arg FRONTEND_BUILD_MAX_OLD_SPACE_MB=<mb>` only on a builder that cannot spare that much.

- **Chart:** `charts/trueforge` from the same tag. Run `helm dependency build charts/trueforge` first, which pulls the Bitnami Postgres and Redis subcharts. Point the chart at the image you pushed:

  ```yaml
  image:
    registry: <registry>
    repository: trueforge
    tag: splitit-v0.189.0-2
  global:
    imagePullSecrets: [<pull-secret>] # if the registry is private
  ```

## Values to set before anyone uses it

The chart's defaults are for trials only. See the chart README's [Dev defaults](charts/trueforge/README.md#dev-defaults-read-before-exposing) and [Production checklist](charts/trueforge/README.md#production-checklist) sections. For Splitit, set at least the following:

| What           | Value                                                                                                                                                                | Why                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Login          | `configs.oidc.*` with Splitit's IdP; register `{publicBaseUrl}/api/v1/auth/callback`                                                                                 | Without OIDC, anyone who can reach the server is admin |
| Public URL     | `server.publicBaseUrl: https://<host>`                                                                                                                               | OIDC and MCP OAuth callbacks                           |
| Controller key | `apiKey.valueFrom.secretKeyRef` holding `TRUEFORGE_API_KEY` (`openssl rand -hex 32`)                                                                                 | The chart's placeholder is public                      |
| Postgres       | External managed Postgres (`postgresql.enabled: false`, `externalPostgres.*` from a Secret); otherwise at least `postgresql.auth.existingSecret`                     | Durable storage, so that the dev password goes         |
| Redis          | External passworded Redis (`redis.enabled: false`, `externalRedis.*`); otherwise keep the bundled one cluster-internal                                               | Required: replicas peer through it                     |
| Ingress        | `extraObjects` (an Ingress, an Istio `VirtualService`, ...) to the `<release>-trueforge-server` Service (`{{ include "trueforge.server.fullname" . }}`) on port 8790 | The chart creates no Ingress                           |
| Outbound guard | `networkPolicy.outbound.allowedHosts` for in-cluster or private endpoints (for example an internal LiteLLM)                                                          | Private hosts are blocked by default                   |
| Size           | `resourceTierOverride: medium` (2 server replicas) or explicit `server.resources`                                                                                    | The default is 1 replica                               |

Keep every secret in a Kubernetes Secret. Do not put one in a values file or in this repo.

## After install: one-time setup in the app

Tenant admins do this in the UI (**Settings**) or through the API. Nothing is needed in the chart.

1. **Model providers.** Go to **Settings → Model providers** and add the providers. For an OpenAI-compatible gateway such as LiteLLM, use the `custom` type with its base URL and key. Splitit's session-ids fix forwards `x-tfg-session-id`, `x-tfg-turn-id`, `x-tfg-agent-id`, `x-tfg-agent-name` and `x-tfg-thread-id` to these providers, so traces in the gateway (and in Langfuse behind it) can be grouped by session.
2. **Sandbox (Daytona).** Go to **Settings → Sandbox providers**, pick Daytona and paste an API key. The key needs `write:sandboxes`, `write:snapshots`, `manage:secrets` and also **`delete:snapshots`**. Without the last one, Splitit's snapshot-cleanup fix only logs a warning, and unused environment snapshots keep piling up in Daytona.

## Optional

- **Artifacts and file uploads:** `env.S3_CONFIG` and `env.ARTIFACTS`. See `packages/trueforge/.env.example` for their shapes. S3 credentials come from the pod's AWS identity.
- **Metrics:** `serviceMonitor.enabled: true` scrapes `GET /metrics`.
- **TrueFoundry platform mode** (`TRUEFOUNDRY_*` env) is for running inside TrueFoundry's own platform. Splitit does not use it.

## Check a deployment

1. `GET /healthz` returns 200, and `GET /` returns the UI.
2. Sign in through OIDC. `GET /api/v1/auth/me` should return your user, not `trueforge-default`.
3. Create an agent on a configured model and send it one message. The turn should end with `turn.done`.
4. The controller logs `Controller started` and lists the `schedule-dispatch`, `sandbox-env-build` and `memory-ingest` loops.

## Upgrades

New `splitit/v<version>` branches and `splitit-v<version>` tags appear in `Splitit/Splitit.Trueforge` when upstream ships a stable release; [`SPLITIT.md`](SPLITIT.md) describes how. To upgrade, rebuild the image from the new tag and run `helm upgrade` with the chart from the same tag. Database migrations run when the server starts.
