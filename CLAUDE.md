# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a GitOps-driven Kubernetes homelab running on k3s (Raspberry Pi nodes), managed by Flux CD. All cluster state is declarative and lives in Git. Secrets are encrypted with SOPS/GnuPG.

## Required CLI Tools

`kubectl`, `flux`, `sops`, `gnupg`, `task`, `kustomize`, `helm`, `direnv`, `pre-commit`, `yamllint`, `prettier`

Run `direnv allow` once to load `KUBECONFIG` from `.envrc`.

## Common Commands

```bash
# Linting
task lint:all          # Run all linters (YAML, Markdown, formatting)
task lint:yaml         # YAML only
task lint:markdown     # Markdown only
task format:all        # Auto-format YAML and Markdown with Prettier

# Flux
task flux:sync         # Trigger Flux reconciliation

# Pre-commit
task pre-commit:run    # Run pre-commit hooks manually
task pre-commit:update # Update hook versions
```

## Repository Structure

```
cluster/
├── base/
│   ├── flux-system/       # Flux bootstrap (GitRepository, Kustomizations, HelmRepositories)
│   ├── cluster-settings.yaml  # ConfigMap: IP addresses, NAS addr, MetalLB pool
│   └── cluster-secrets.sops.yaml  # SOPS-encrypted: domain, credentials
├── crds/                  # CRDs (cert-manager, traefik) — no pruning
├── core/                  # Infrastructure (no pruning): metallb, cert-manager, monitoring, NFS
└── apps/                  # Applications (pruning enabled): 43+ namespaced app deployments
```

## Deployment Architecture

**Flux reconciliation order**: `flux-system` → `crds` → `core` → `apps`

Each layer depends on the previous. `core` and `crds` have pruning disabled (resources preserved even if removed from Git). `apps` has pruning enabled.

**Per-app structure** (typical):
```
cluster/apps/<namespace>/<appname>/
├── kustomization.yaml   # Composes namespace.yaml + helm-release.yaml [+ secret.sops.yaml]
├── namespace.yaml
├── helm-release.yaml    # HelmRelease pointing to a chart repo
└── secret.sops.yaml     # Optional SOPS-encrypted secret
```

## Key Patterns

**Variable substitution**: Kustomizations inject `cluster-settings` ConfigMap and `cluster-secrets` Secret values using `${VAR_NAME}` syntax. Service IPs are defined in `cluster/base/cluster-settings.yaml` and referenced as `${SVC_APPNAME_ADDR}` in HelmRelease values.

**LoadBalancer IPs**: All user-facing services use MetalLB with fixed IPs from pool `192.168.1.20–192.168.1.40`. Always add new services to `cluster-settings.yaml` with a unique IP in that range.

**Helm charts**: Primary sources are `k8s-at-home`, `bjw-s` (app-template), `bitnami`, `jetstack`, and `traefik` repositories — all defined as `HelmRepository` objects in `cluster/base/flux-system/charts/`. Exact `sourceRef.name` values: `bjw-s-helm-charts` (app-template **v2.2.0** — current version across all apps), `bitnami-charts`.

**SOPS encryption**: Only `data` and `stringData` fields are encrypted (per `.sops.yaml`). Files containing secrets must be named `*.sops.yaml`. Never commit unencrypted secrets.

**Ingress vs LoadBalancer**: Services exposed via Traefik Ingress only need a ClusterIP service — no MetalLB IP required. MetalLB IPs are only for services needing direct LAN access (MQTT, databases on NAS, etc.). Traefik itself is at `192.168.1.25` and handles all ingress traffic.

**Ingress annotations** (exact values to use):

```yaml
ingressClassName: "traefik"
annotations:
  traefik.ingress.kubernetes.io/router.entrypoints: "websecure"
  traefik.ingress.kubernetes.io/router.middlewares: networking-forwardauth-authelia@kubernetescrd
  cert-manager.io/cluster-issuer: "letsencrypt-production"  # or letsencrypt-staging for testing
```

**Certificates (DNS-01 by default)**: the ClusterIssuer `letsencrypt-production` solves ACME challenges with Cloudflare DNS-01 (token from the `cloudflare-token-secret` ExternalSecret), so renewals do not depend on port 80, the Cloudflare proxy or the router (HTTP-01 failed through the public IP: the router rejects the hairpin NAT with a 403). Keep `cert-manager.io/cluster-issuer: letsencrypt-production` on Ingresses. `letsencrypt-staging` stays on HTTP-01. The `CertificateExpiringSoon` and `CertificateNotReady` alerts watch all cert-manager certificates; the Cloudflare token is a single point of failure for renewals.

**Storage classes**:

- `synology-iscsi-storage` — high-performance iSCSI on Synology NAS, use for databases
- `nfs-client` — dynamic NFS provisioning, use for general config/media storage

**Node affinity**: All app pods must exclude master nodes. Always include in `defaultPodOptions`:

```yaml
defaultPodOptions:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: node-role.kubernetes.io/master
                operator: NotIn
                values:
                  - "true"
```

**Multi-service apps**: Create one HelmRelease file per service (e.g. `helm-release-backend.yaml`, `helm-release-frontend.yaml`, `helm-release-postgres.yaml`). Do not use multiple controllers in a single HelmRelease.

## Adding a New Application

1. Create `cluster/apps/<namespace>/<app>/` directory
2. Add `namespace.yaml`, `helm-release.yaml`, `kustomization.yaml`
3. Use the chart `app-template` from HelmRepository `bjw-s-helm-charts`
3. If the app needs a LoadBalancer IP, add `SVC_APPNAME_ADDR` to `cluster/base/cluster-settings.yaml`
4. If the app needs secrets, create an `external-secret.yaml` (see *External Secrets* below) and list the Bitwarden keys to create in the PR description. `secret.sops.yaml` is legacy: don't add new ones
5. If the app exposes a web UI, add a `probe.yaml` next to its HelmRelease (copy one from another app: `Probe` in the app namespace, `module: http_app`, `check: web-app` label, target = the in-cluster Service URL) and list it in `kustomization.yaml`. The `WebAppDown` alert fires when it fails.
6. Add the app kustomization to `cluster/apps/kustomization.yaml`
7. If the app is protected by Authelia (`networking-forwardauth-authelia` middleware), add an `access_control` rule for `<app>.${SECRET_APEX_DOMAIN}` in `cluster/apps/networking/authelia/configmap.yaml` — Reloader restarts Authelia automatically. Also add `<app>.${SECRET_APEX_DOMAIN}` to the `whitelist-authelia-401.yaml` host list in `cluster/apps/networking/crowdsec/helm-release.yaml`, otherwise expired sessions on that app (401s) can get your own IP banned by CrowdSec. Authelia secrets (JWT/session/storage keys, `users_database.yml`) live in `cluster/apps/networking/authelia/secret.sops.yaml`.

## Tailscale (private access)

The Tailscale operator (`cluster/apps/tailscale`, OAuth client from the ExternalSecret `operator-oauth`) exposes services on the tailnet without Cloudflare nor any router port. To expose an app, add a `tailscale-ingress.yaml` (Ingress of class `tailscale`, `tls.hosts` = MagicDNS name) next to its HelmRelease: see `doc/tailscale.md` and `cluster/apps/navidrome/tailscale-ingress.yaml`. Authelia is not in that path. Home Assistant is deliberately not exposed on Tailscale.

## Grafana Dashboards

Grafana (`monitoring` namespace) is stateless: datasources and dashboards come from ConfigMaps, picked up by the Grafana sidecar (label `grafana_dashboard` / `grafana_datasource`).

- **Upstream dashboards** (grafana.com, Flux) are versioned **unmodified** in `cluster/core/monitoring/dashboards/<folder>/`. Never edit the JSON by hand.
- **Source of truth for what is downloaded**: `.taskfiles/grafana.yml` (pinned grafana.com id + revision, or pinned commit for Flux). The cluster never runs it; Flux only deploys the JSON committed in Git.
- **Update a dashboard**: change the revision in `.taskfiles/grafana.yml`, run `task grafana:fetch-dashboards`, review the JSON diff, commit.
- **Add a dashboard**: add a `curl` line in the task, then list the file in a `configMapGenerator` of `cluster/core/monitoring/kustomization.yaml` (one ConfigMap per folder, with `grafana_dashboard: "1"` label and `grafana_folder` annotation).
- **Datasource placeholders**: upstream JSON uses `${DS_PROMETHEUS}`-style names, resolved by `postBuild.substitute` in `cluster/base/core.yaml` (to the datasource uid, `prometheus` or `loki`). A new `${DS_...}` name must be added there.
- **Flux substitution pitfall**: `core` runs variable substitution on the whole rendered YAML, JSON included. A dashboard containing `${...}` with a non-identifier (e.g. `${__series.name}`) breaks the build: check with `flux build kustomization core --dry-run` before committing. For dashboards that use native Grafana variables (`${datasource}`, `${__value.text}`...) and no `DS_*` placeholder, set the annotation `kustomize.toolkit.fluxcd.io/substitute: disabled` on their ConfigMap in the `configMapGenerator` (JSON stays unmodified).
- **Datasources**: Loki is in `cluster/core/monitoring/grafana-datasources.yaml`; Prometheus comes from kube-prometheus-stack, which also generates the Kubernetes and Node Exporter dashboards as ConfigMaps.

## External Secrets (Bitwarden Secrets Manager)

New secrets are **not** stored in Git. Values live in Bitwarden Secrets Manager (cloud, EU region, one project for the homelab); External Secrets Operator syncs them into Kubernetes Secrets.

- **Chain**: `ClusterSecretStore` `bitwarden` (`cluster/secret-stores/`, own Flux layer depending on `core`) → `bitwarden-sdk-server` (HTTPS, internal CA in `cluster/core/external-secrets/tls.yaml`) → Bitwarden cloud. **Bootstrap rule: everything needed to reach Bitwarden stays in SOPS, never in Bitwarden** — machine account token (`cluster/core/external-secrets/secret.sops.yaml`) and `SECRET_BITWARDEN_ORGANIZATION_ID` / `SECRET_BITWARDEN_PROJECT_ID` (`cluster/base/cluster-secrets.sops.yaml`). The only manual bootstrap step remains the `sops-gpg` key.
- **Naming**: Bitwarden secret names are `<app>-<field>` (e.g. `mosquitto-password`) and must be unique in the project (the provider errors on duplicates). Reference them by name in `remoteRef.key`.
- **Do not use `dataFrom.find`**: the provider ignores the selector and returns every secret of the organization.
- **Per-app pattern** (`cluster/apps/<ns>/<app>/external-secret.yaml`, listed in its `kustomization.yaml`):

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: <app>-secrets
  namespace: <ns>
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: bitwarden
  target:
    name: <app>-secrets
  data:
    - secretKey: PASSWORD
      remoteRef:
        key: <app>-password
```

- **Values in a HelmRelease**: never inline a secret. The `ExternalSecret` `<release>-external-values` builds each value (Go template, so a URL/DSN can embed a secret while other `${VARS}` stay Flux substitutions), and the HelmRelease reads it with `valuesFrom` (`kind: Secret`, `valuesKey`, `targetPath`, **`literal: true`** so commas or `=` in a password are not parsed by `--set`). `targetPath` overrides inline values; the target Secret carries `reconcile.fluxcd.io/watch: Enabled` so a value change triggers an upgrade.
- **Secrets consumed by `core` components** (Grafana, Loki, cert-manager…): their `ExternalSecret` lives in `cluster/secret-stores/core/`, not in `core`, because the ESO webhook does not exist yet when `core` is first applied. `apps` depends on `secret-stores`.
- **Agent workflow**: write the `ExternalSecret`, list the keys to create in Bitwarden in the PR description, let the user create the values. Check sync with `kubectl get externalsecret -A` (status only). Never read the resulting Kubernetes Secret.
- **Migration**: existing `*.sops.yaml` stay valid; migrate an app to ESO when touching it.

## Secrets Management (SOPS, legacy)

Only two SOPS files remain: `cluster/base/cluster-secrets.sops.yaml` (Flux substitution
variables) and `cluster/core/external-secrets/secret.sops.yaml` (the ESO machine account
token). They are encrypted with the GnuPG keys of `.sops.yaml` (primary + backup).

**Claude never runs `sops`** (the `guard-secrets` hook of the hub repo `seblaporte/homelab`
blocks it): editing these files, or reading a value from them, is done by the user. When a
change needs a new substitution variable, say which key to add and let the user run
`sops cluster/base/cluster-secrets.sops.yaml`. New secrets go to Bitwarden (section above).

If a decrypted value ever reaches your output, stop immediately, tell the user exactly which
keys were exposed (not their values) and recommend rotating them.

## ESPHome

Device configs live in `cluster/apps/esphome/` (`devices/`, `components/`) next to the HelmRelease, and are the source of truth: the dashboard is read-only. Flux deploys them as ConfigMaps `esphome-devices` / `esphome-component-<name>` and the Secret `esphome-secrets` (an ESPHome `secrets.yaml`, rebuilt by ESO from one Bitwarden secret per value), projected into `/config` of the pod.

- **Tooling**: `task esphome:validate|compile|run|logs|dashboard|secrets|kustomization` (see `cluster/apps/esphome/README.md`). It runs the same `esphome/esphome` tag as the HelmRelease in Docker.
- **`kustomization.yaml` is generated** (`task esphome:kustomization`) — re-run it after adding/removing a device or component; CI fails if it is stale.
- **No secret in device files**: use `!secret <name>`, create the Bitwarden secret `esphome-<name>` (or `esphome-label-<name>` for a household label) and add it to `data` and to the template of `cluster/apps/esphome/external-secret.yaml` (`_` becomes `-`). No personal names or identifiers (MAC, serial numbers) in this public repo: use neutral device names. Labels that reveal household equipment (gates, spa, alarm, energy circuits…) also go in the secret, through `substitutions` (`cir_1: !secret emporia_circuit_1`), with neutral `id`s and comments.
- **Flux substitution**: the generated ConfigMaps carry `kustomize.toolkit.fluxcd.io/substitute: disabled`, because ESPHome's own `${...}` would otherwise be emptied by the `apps` postBuild (the Secret is written by ESO, Flux never sees its values).
- Flux never flashes devices; installing firmware is a manual step (`task esphome:run`).

## Home Assistant (GitOps of /config)

The HA configuration lives in the private repo `seblaporte/home-assistant-config`; `/config` (PVC `home-assistant-data`) is a working copy of it, never edited by hand.

- **Deployment**: merge on `main` → the `git-sync` sidecar (`registry.k8s.io/git-sync/git-sync`, read-only deploy key) fetches it within 60 s → its exechook `cluster/apps/home-assistant/git-sync/deploy.sh` runs `git reset --hard` in `/config`, validates with the HA API `check_config` (invalid → rollback + HA notification, commit never retried), then calls `homeassistant.reload_all`. A change to `configuration.yaml` or `packages/` only raises a « Redémarrage requis » notification: restart HA yourself.
- **Git strict**: Git is the only source of truth. Edits made in the HA UI are saved to `/config/.git/git-sync/local-<date>.patch`, reported by a notification, then overwritten at the next deployment.
- **`secrets.yaml`**: one Bitwarden secret per value (`home-assistant-<key>`, e.g. `home-assistant-nvr-password`); the ExternalSecret `home-assistant-secrets` rebuilds the file (template, values escaped with `toJson`), mounted read-only over `/config/secrets.yaml`; Reloader restarts HA when it changes. Add a secret: create `home-assistant-<key>` in Bitwarden, add it to `data` and to the template of `cluster/apps/home-assistant/external-secret.yaml`, then reference it with `!secret <key>` in the HA YAML.
- **NFS pitfall**: `/config/secrets.yaml` in the PVC is only the mountpoint of the ESO Secret. Never replace it with a rename (`mv`, editors that save via a temp file): on NFS the bind mount is then lost and HA would read the empty file at the next reload. Write in place, or better leave it alone.
- **Sidecar credentials**: ExternalSecret `home-assistant-git-sync` (`home-assistant-git-deploy-key`, `home-assistant-sync-token`, HA admin user `git-sync`).
- **Monitoring**: `git_sync_count_total` (ServiceMonitor `home-assistant-git-sync`), alerts `HomeAssistantGitSyncFailing` / `HomeAssistantGitSyncNoData`. Logs: `kubectl logs -n home-assistant deploy/home-assistant -c git-sync`.
- **Hook tests**: the hook reads `CONFIG`, `HA_URL` and `HA_TOKEN_FILE` from the environment, so it can be run against a scratch repo and a fake API before changing it.
- **Documentation site** (`cluster/apps/home-assistant-docs`): the CI of home-assistant-config builds `docs/` twice and force-pushes it to the `site` branch (`admin/`, `guide/`). A git-sync sidecar (same read-only deploy key, copied by the ExternalSecret `home-assistant-docs-git-sync`) pulls that branch; nginx serves `admin/` on port 8080 (`docs-ha.*`, Authelia `group:admins`) and `guide/` on 8081 (`docs-maison.*`, `group:admins` for now; add a household group to open the guide). Nothing to deploy here when the docs change: a merge on home-assistant-config is enough.

## Frigate (outside the cluster)

Frigate runs on the Mac mini (`${MACMINI_ADDR}`, private repo `frigate-config`); the cluster only monitors it from `cluster/apps/frigate/`.

- **Targets**: Service without selector + EndpointSlice to the Mac: node_exporter `:9100` (job `macmini-node`, textfile metrics `frigate_sync_*` and `frigate_launchd_running`) and Frigate `GET /api/metrics` on `:9712` (job `frigate`, nginx proxy in the Frigate compose; the rest of the unauthenticated API is never exposed). Probe `check: frigate` on `https://...:8971/` (module `http_app_insecure`, self-signed certificate).
- **MQTT**: Telegraf (`frigate-mqtt-monitor`) reads `frigate/available` and `frigate/stats` on mosquitto-secure with the read-only user `frigate-monitor` (ACL generated by the `gen-passwd` init container, password `mosquitto-frigate-monitor-password`).
- **Alerts** (`prometheusrule.yaml`): `MacMiniDown`, `FrigateDown`, `FrigateMetricsDown`, `FrigateCameraOffline`, `FrigateDetectorDown`, `FrigateDetectorSlow`, `FrigateDiskAlmostFull`, `FrigateGitOpsFailing`, `FrigateGitOpsNoData`, `FrigateMqttDisconnected`. Camera names come from metric labels only: never write them in this public repo.
- **Dashboard**: `dashboards/homelab/frigate.json` (Grafana folder Homelab).

## Dependency Updates

Renovate bot automatically opens PRs for Helm chart and container image updates. Labels: `renovate/image`, `renovate/helm`, `dep/major`, `dep/minor`, `dep/patch`. No manual update process needed for tracked dependencies.
