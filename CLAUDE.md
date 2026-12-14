# CLAUDE.md

Rules for Claude Code when changing this repository. Claude always runs from the hub repository
`seblaporte/homelab`, where this repo is cloned under `repos/k3s-at-home`. Explanations (why, how it
works, recipes) live in the hub documentation site, `docs/src/content/docs/` of the hub: paths below
are relative to that directory. Read the relevant page before a non-trivial change.

| Topic | Hub page |
| --- | --- |
| Flux layers, substitutions, bootstrap | `cluster/flux.md` |
| Components and versions | `cluster/composants.md` |
| Manifest conventions, Ingress, Probe, Renovate | `cluster/conventions.md` |
| Storage classes | `cluster/stockage.md` |
| Traefik, Authelia, CrowdSec, Cloudflare Tunnel, Tailscale | `cluster/exposition.md` |
| Secrets (Bitwarden, External Secrets, remaining SOPS files) | `cluster/secrets.md` |
| What the `claude-agent` account can do | `cluster/acces-claude.md` |
| Add an app, expose it, add a secret, add a Grafana dashboard | `recettes/cluster-*.md` |
| Network tooling (`network/`) | `reseau/outillage.md`, `reseau/pieges.md` |
| ESPHome, Home Assistant, Zigbee2MQTT, Mosquitto | `applications/*.md` |
| Monitoring, alerts, backups, updates | `exploitation/*.md` |

## Commands

```bash
task lint:yaml                        # yamllint, repo config
task lint:markdown                    # markdownlint, repo config
task format:all                       # Prettier
pre-commit run --files <files>        # yamllint, gitleaks, kubeconform...
kubectl kustomize cluster/apps/<app>  # render an app before committing
```

Render `core` without substitution (`claude-agent` cannot read the `cluster-secrets` Secret):
`flux build ks core --path ./cluster/core --kustomization-file ./cluster/base/core.yaml --dry-run`.

After a merge: `flux get ks -A --status-selector ready=false`, `flux get hr -A --status-selector ready=false`,
`kubectl get externalsecrets -A` (all `SecretSynced`).

## Public repository

- Nothing that identifies the household: no domain (use `${SECRET_APEX_DOMAIN}`), no public IP, no
  personal names, no MAC addresses, serial numbers, IQNs or disk UUIDs, no sensitive room or
  equipment labels. Such values go through `cluster-secrets` (user), Bitwarden entries, or the private
  repo home-assistant-config.

## Adding or changing an application

1. One directory per app: `cluster/apps/<app>/` with `namespace.yaml`, `helm-release.yaml`,
   `kustomization.yaml` listing every file. Network components are grouped in `cluster/apps/networking/`.
   Add the app to `cluster/apps/kustomization.yaml`.
2. Chart `app-template` **2.2.0** from HelmRepository `bjw-s-helm-charts`, same version for every app.
   Other charts only for components that publish an official one (Traefik, CrowdSec, Tailscale...).
3. **One HelmRelease per service** (`helm-release-backend.yaml`, `helm-release-postgres.yaml`...,
   see `cluster/apps/kitchenvault/base`). Never several `controllers` in one HelmRelease.
4. Pods never run on the master. Always include in `defaultPodOptions`:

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

   Apps using hardware plugged into the gateway node: `nodeSelector` `nodetype: hardware-gateway` and a
   toleration for the `hardware` `NoSchedule` taint.
5. Pinned image `tag`, `requests` and `limits` on every container, explicit `storageClass`
   (`nfs-client` for config and files, `synology-iscsi-storage` for databases and SQLite;
   `synology-iscsi-storage-delete` is reserved for VolSync).
6. LoadBalancer IP only for a service reached directly on the LAN (MQTT, DNS...): add
   `SVC_<APP>_ADDR` to `cluster/base/cluster-settings.yaml` with a free IP of the MetalLB pool
   `192.168.1.20-192.168.1.40`, then `loadBalancerIP: "${SVC_<APP>_ADDR}"`. Web apps go through Traefik
   with a ClusterIP Service.
7. Ingress: `ingressClassName: "traefik"` and exactly these annotations:

   | Annotation | Value |
   | --- | --- |
   | `traefik.ingress.kubernetes.io/router.entrypoints` | `"websecure"` |
   | `traefik.ingress.kubernetes.io/router.middlewares` | `networking-forwardauth-authelia@kubernetescrd` |
   | `cert-manager.io/cluster-issuer` | `"letsencrypt-production"` |

   Host `<app>.${SECRET_APEX_DOMAIN}`; never reuse the `secretName` of an existing certificate. Drop the
   Authelia middleware only for an app with its own authentication.
8. Protected by Authelia: add an `access_control` rule for `<app>.${SECRET_APEX_DOMAIN}` in
   `cluster/apps/networking/authelia/configmap.yaml`, and add the host to `whitelist-authelia-401.yaml`
   in `cluster/apps/networking/crowdsec/helm-release.yaml` (otherwise expired sessions get the user's
   IP banned by CrowdSec).
9. Web UI: add a `probe.yaml` (copy one from another app: `module: http_app`, label `check: web-app`,
   target = in-cluster Service URL) and list it in `kustomization.yaml`.
10. Tailscale access: `tailscale-ingress.yaml` (Ingress class `tailscale`), see
    `cluster/apps/navidrome/tailscale-ingress.yaml`. Home Assistant is never exposed on Tailscale.
11. Secrets: see below. List the Bitwarden entries to create in the PR description.

## Secrets

- **Claude never sees a secret value.** Never read a Kubernetes Secret, never run `sops`, never edit a
  `*.sops.yaml` file (the hub `guard-secrets` hook blocks it). When a substitution variable is needed,
  name the key and let the user edit `cluster/base/cluster-secrets.sops.yaml`.
- New secrets go to Bitwarden Secrets Manager, synced by External Secrets. **No new `*.sops.yaml`.**
  Only two SOPS files remain: `cluster/base/cluster-secrets.sops.yaml` (Flux substitution variables)
  and `cluster/core/external-secrets/secret.sops.yaml` (ESO machine account token). Everything needed
  to reach Bitwarden stays in SOPS.
- Bitwarden entry names: `<app>-<key>`, lowercase with dashes, unique in the project. Claude writes the
  ExternalSecret and gives the entry names; the user creates the values.
- Per-app pattern: `cluster/apps/<app>/external-secret.yaml`, `ClusterSecretStore` `bitwarden`, one
  `data` item per key with `remoteRef.key: <app>-<key>`. **Never `dataFrom.find`**: the provider ignores
  the selector and returns every secret of the organization.
- Never inline a secret in HelmRelease values: an ExternalSecret `<release>-external-values` builds the
  values (Go template), its target Secret carries the label `reconcile.fluxcd.io/watch: Enabled`, and
  the HelmRelease reads it with `valuesFrom` (`kind: Secret`, `valuesKey`, `targetPath`,
  **`literal: true`**).
- ExternalSecrets consumed by `core` components go in `cluster/secret-stores/core/`, never in
  `cluster/core/` (the ESO webhook does not exist yet when `core` is first applied).
- Force-sync one ExternalSecret at a time only (Bitwarden rate limit):
  `kubectl annotate es <name> -n <ns> force-sync=$(date +%s) --overwrite`.
- If a secret value ever reaches your output: stop, name the exposed keys (not the values) and
  recommend rotating them.

## Flux substitution

- `core`, `secret-stores` and `apps` substitute `${VAR}` from `cluster-settings` and `cluster-secrets`
  in the whole rendered YAML, JSON and ESPHome configs included. A missing variable becomes an empty
  string, silently.
- `crds` and `core` have `prune: false`: removing a file does not delete the object.

## Grafana dashboards

- Upstream JSON in `cluster/core/monitoring/dashboards/<folder>/` is **never edited by hand**. Change the
  pinned revision in `.taskfiles/grafana.yml`, run `task grafana:fetch-dashboards`, review the diff.
- A new dashboard is listed in a `configMapGenerator` of `cluster/core/monitoring/kustomization.yaml`
  (label `grafana_dashboard: "1"`, annotation `grafana_folder`). A new `${DS_...}` placeholder is added
  to `postBuild.substitute` in `cluster/base/core.yaml`.
- A dashboard using native Grafana variables (`${datasource}`, `${__series.name}`...) and no `DS_*`
  placeholder gets the annotation `kustomize.toolkit.fluxcd.io/substitute: disabled` on its ConfigMap.

## ESPHome (`cluster/apps/esphome`)

- Usage: `cluster/apps/esphome/README.md`. The dashboard is read-only; Flux never flashes a device.
- `kustomization.yaml` is **generated**: run `task esphome:kustomization` after adding or removing a
  device or component (CI fails if stale).
- No secret and no identifying label in device files: `!secret <name>`, Bitwarden entry `esphome-<name>`
  (`esphome-label-<name>` for household labels, used through `substitutions`), added to `data` and to
  the template of `external-secret.yaml` (`_` becomes `-`). Neutral device names and `id`s.
- Renaming a device recreates its Home Assistant entities.
- `task esphome:secrets` needs to read a Secret, which `claude-agent` cannot: the PR CI validates and
  compiles with dummy secrets.

## Home Assistant (`cluster/apps/home-assistant`)

- `/config` comes from the private repo home-assistant-config through git-sync; never edit it here.
- Secrets: Bitwarden entries `home-assistant-<key>`, added to `data` and to the template of
  `cluster/apps/home-assistant/external-secret.yaml`.
- **NFS pitfall**: never replace `/config/secrets.yaml` with a rename (`mv`, editors saving through a
  temp file): the bind mount of the Secret is lost. Write in place, or better leave it alone.
- Test changes to `git-sync/deploy.sh` against a scratch repo and a fake API (`CONFIG`, `HA_URL`,
  `HA_TOKEN_FILE`).

## Frigate (`cluster/apps/frigate`)

- Frigate runs on the Mac mini (`${MACMINI_ADDR}`, private repo frigate-config): the cluster only monitors
  it (Service without selector + EndpointSlice, Probe `check: frigate`, Telegraf `frigate-mqtt-monitor`).
- Camera names come from the `camera_name` label only: never write them in this public repo.
- The `frigate-monitor` MQTT user and its ACL are generated by the `gen-passwd` init container of
  mosquitto-secure (Bitwarden entry `mosquitto-frigate-monitor-password`).

## Network (`network/`)

Not applied by Flux. Claude may change `plan.yaml`, `generate.py` and `unifi.py` by PR and render a step
offline with `devices.example.yaml` (see `network/README.md`). Never touch `devices.sops.yaml`; never
run `vlan.sh apply` (interactive, user only, from the MacBook).
