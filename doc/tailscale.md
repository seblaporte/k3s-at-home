# Tailscale: private access to cluster services

The [Tailscale Kubernetes operator](https://tailscale.com/kb/1236/kubernetes-operator)
(`cluster/apps/tailscale`) exposes selected services on the tailnet, as
`https://<name>.<tailnet>.ts.net`. No port is opened on the router and traffic does not
go through Cloudflare. Cloudflare Tunnel, Traefik and the router's WireGuard (fallback
access) are independent and unchanged.

## How it works

- The operator (`deploy/operator`, namespace `tailscale`) joins the tailnet as
  `tailscale-operator`, tagged `tag:k8s-operator`.
- For each Ingress of class `tailscale`, it starts a proxy pod (StatefulSet
  `ts-<ingress>-xxxxx` in the `tailscale` namespace), tagged `tag:k8s`. The proxy
  terminates HTTPS and forwards to the Kubernetes Service.
- The certificate is a Let's Encrypt certificate for the MagicDNS name, issued by
  Tailscale on the **first connection**: that first request can be slow or fail once.
- Authelia and CrowdSec are not in the path. Access is limited to the tailnet devices
  allowed by the Tailscale policy: an app without its own login is open to all of them.

## Expose a service (one step)

Add a `tailscale-ingress.yaml` next to the app's HelmRelease and list it in the app's
`kustomization.yaml`:

```yaml
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <app>-tailscale
  namespace: <namespace>
spec:
  ingressClassName: tailscale
  defaultBackend:
    service:
      name: <service name>   # kubectl get svc -n <namespace>
      port:
        number: <service port>
  tls:
    - hosts:
        - <app>              # MagicDNS name: https://<app>.<tailnet>.ts.net
```

Example for Zigbee2MQTT (Service `zigbee2mqtt`, port `8080`): `name: zigbee2mqtt-tailscale`,
`namespace: zigbee2mqtt`, `hosts: [zigbee2mqtt]`. Check the Service name and port first.

After the merge, Flux applies it within minutes. Then:

```bash
kubectl get ingress -n <namespace> <app>-tailscale   # ADDRESS = <app>.<tailnet>.ts.net
kubectl get pods -n tailscale                         # new ts-<app>-tailscale-* pod Running
```

Open `https://<app>.<tailnet>.ts.net` from a device of the tailnet (retry once if the first
request times out while the certificate is issued).

To remove the access, delete the file: the `apps` layer prunes the Ingress and the operator
removes the proxy and its tailnet device.

## Operator setup (done once)

- Tailscale policy, `tagOwners`: `"tag:k8s-operator": []`, `"tag:k8s": ["tag:k8s-operator"]`.
- OAuth client (Settings → Trust credentials), write scopes `Devices/Core`,
  `Keys/Auth Keys` and `General/Services`, with tag `tag:k8s-operator`.
- DNS page: MagicDNS and HTTPS certificates enabled.
- Bitwarden: `tailscale-oauth-client-id` and `tailscale-oauth-client-secret`, synced by the
  ExternalSecret `operator-oauth` (files `client_id` / `client_secret` read by the chart).

## Troubleshooting

- Operator logs: `kubectl logs -n tailscale deploy/operator`.
- Proxy logs (certificate issuance, connections): `kubectl logs -n tailscale <ts-...-0 pod>`.
- `creating operator authkey: ... (403/404)` at startup: check the OAuth client scopes and
  tag, and that the Bitwarden values have no trailing whitespace or newline. A new OAuth
  client needs the operator state reset (reinstall), see the Tailscale troubleshooting page.
- Slow streaming from a phone: `tailscale ping <app>` on a computer of the tailnet shows
  whether the connection is direct or relayed through DERP.
