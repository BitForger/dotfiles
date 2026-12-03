# censer.cloud edge proxy (DigitalOcean droplet + Tailscale)

Status: **plan**. Nothing below has been applied yet.

## Goal

Serve `censer.cloud` and `api.censer.cloud` publicly **without exposing the home IP or forwarding ports on the UDM Pro**.

```
client ──443──▶ DO droplet (reserved IP, HAProxy, TCP passthrough + PROXY v2)
                    │  Tailscale (WireGuard)
                    ▼
        Traefik `edge` entrypoint (tailnet-only Service via Tailscale operator)
                    ▼
        altar-scheduler-ui / altar-scheduler-api (namespace altar-scheduler)
```

Design choices:

- **TLS passthrough.** The droplet never holds certificates or sees plaintext. cert-manager keeps issuing certificates in-cluster. `main-issuer` already uses DNS-01 against DigitalOcean, so no HTTP-01 path is needed.
- **Dedicated Traefik entrypoint (`edge`).** It is reachable only over the tailnet, and only the censer.cloud routes attach to it. Headlamp, homepage, and Grafana are not routable through the droplet, even with a spoofed Host header.
- **PROXY protocol v2** from HAProxy to Traefik preserves real client IPs for rate limiting and logs.
- **No Cloudflare.** Remote access goes over Tailscale.
- **Stable public IP.** A DO reserved IP replaces DDNS for censer.cloud, so the hourly DDNS job stays for bitforger.dev only.

## Phase 0: prep

- [ ] Lower the TTL on `censer.cloud` and `api.censer.cloud` A records to 300s (DigitalOcean DNS).
- [ ] Delete the broken `censer.cloud` AAAA record (`2600:1700:81b:581f:9c4a:96c5:6412:fb92`). The nodes have no IPv6.
- [ ] Find out where the managed database lives and how its trusted sources are set (see Phase 6).
- [ ] Confirm the secrets committed in this **public** repo are revoked, and move secrets out of git (see "Repo hygiene").

## Phase 1: Tailscale in the cluster

- [ ] In the Tailscale admin console, create an OAuth client for the operator with the Devices Core and Auth Keys write scopes, tagged `tag:k8s-operator`. Do not commit the credentials.
- [ ] Add tags and a tight policy to the tailnet policy file:
  ```jsonc
  "tagOwners": {
    "tag:k8s-operator": ["autogroup:admin"],
    "tag:k8s":          ["tag:k8s-operator"],
    "tag:censer-edge":  ["autogroup:admin"]
  },
  "grants": [
    // droplet may only reach Traefik's edge port
    { "src": ["tag:censer-edge"], "dst": ["tag:k8s"], "ip": ["tcp:443"] },
    // admin devices: everything in the cluster tailnet devices (Headlamp, etc.)
    { "src": ["autogroup:admin"], "dst": ["tag:k8s"], "ip": ["*"] }
  ]
  ```
- [ ] Install the operator with Helm (`tailscale/tailscale-operator`) into namespace `tailscale`. Create the OAuth secret with `kubectl create secret` from 1Password CLI, not from a committed file.
- [ ] Label the `tailscale` namespace for Pod Security. The proxies need `privileged` unless you use the userspace mode. Check the current operator docs.

## Phase 2: Traefik `edge` entrypoint

- [ ] In `k8s/traefik/values.yaml`, add an entrypoint that is **not** exposed on the MetalLB LoadBalancer:
  ```yaml
  ports:
    edge:
      port: 9443
      expose:
        default: false
      exposedPort: 443
      protocol: TCP
      tls:
        enabled: true
      proxyProtocol:
        trustedIPs:
          - 10.42.0.0/16   # pod CIDR: the Tailscale proxy pod forwards to Traefik
  ```
  Verify the key names against the Traefik chart version in use (38.x).
- [ ] Add a separate Service for the edge port, exposed only on the tailnet:
  ```yaml
  apiVersion: v1
  kind: Service
  metadata:
    name: traefik-edge
    namespace: traefik
    annotations:
      tailscale.com/hostname: traefik-edge
      tailscale.com/tags: tag:k8s
  spec:
    type: LoadBalancer
    loadBalancerClass: tailscale
    selector:
      app.kubernetes.io/instance: traefik-traefik
      app.kubernetes.io/name: traefik
    ports:
      - name: edge
        port: 443
        targetPort: 9443   # match the container port name/number the chart renders
  ```
- [ ] Attach **only** the censer routes to `edge`. On the `altar-scheduler` Ingress:
  `traefik.ingress.kubernetes.io/router.entrypoints: websecure,edge`
- [ ] Add the `rate-limit` and `security-headers` middlewares to the same Ingress.
- [ ] Fix the dashboard rule precedence in values: `Host(...) && (PathPrefix(/dashboard) || PathPrefix(/api))`.

## Phase 3: droplet

- [ ] Create the smallest Basic droplet (Debian 12 or Ubuntu LTS) in NYC1 or NYC3, with IPv6 enabled, monitoring on, and an SSH key only.
- [ ] Assign a **Reserved IP**.
- [ ] Add a DO Cloud Firewall:
  - Inbound: TCP 80 and 443 from anywhere (IPv4 and IPv6). **No public 22.**
  - Outbound: allow all. Tailscale needs UDP 41641 and HTTPS outbound.
- [ ] Join the tailnet with a tagged, pre-approved, non-ephemeral auth key: `tailscale up --ssh --advertise-tags=tag:censer-edge`.
- [ ] Manage the droplet over Tailscale SSH only. Remove the public SSH key path once Tailscale SSH works.
- [ ] Install `unattended-upgrades` and HAProxy.
- [ ] Write `/etc/haproxy/haproxy.cfg` (keep a copy in `edge/haproxy.cfg` in this repo):
  ```haproxy
  global
    log /dev/log local0
    maxconn 4096
  defaults
    log global
    timeout connect 5s
    timeout client  60s
    timeout server  60s

  frontend http_in
    bind :80
    bind :::80
    mode http
    http-request redirect scheme https code 301

  frontend tls_in
    bind :443
    bind :::443
    mode tcp
    option tcplog
    tcp-request inspect-delay 5s
    tcp-request content accept if { req_ssl_hello_type 1 }
    # only pass through SNI we actually serve
    acl censer req_ssl_sni -i censer.cloud api.censer.cloud
    tcp-request content reject unless censer
    # coarse per-IP connection limit (Traefik does the fine-grained rate limiting)
    stick-table type ip size 100k expire 30s store conn_rate(10s)
    tcp-request connection track-sc0 src
    tcp-request connection reject if { sc_conn_rate(0) gt 100 }
    default_backend traefik_edge

  backend traefik_edge
    mode tcp
    server edge traefik-edge.<tailnet>.ts.net:443 send-proxy-v2 check resolvers sys
  resolvers sys
    parse-resolv-conf
  ```
  Use the operator's MagicDNS name, or its 100.x address if HAProxy resolves before MagicDNS is up.

## Phase 4: test before cutover

- [ ] From outside the home network:
  `curl -v --resolve censer.cloud:443:<reserved-ip> https://censer.cloud/`
  This should return 200 with the Let's Encrypt certificate.
- [ ] Check `api.censer.cloud` the same way.
- [ ] Confirm the droplet does not route other hosts. `--resolve headlamp.bitforger.dev:443:<reserved-ip>` should be rejected.
- [ ] Confirm Traefik access logs show real client IPs, not the proxy pod IP.
- [ ] Confirm rate limiting returns 429 under load.

## Phase 5: cutover

- [ ] Point `censer.cloud` and `api.censer.cloud` A records at the reserved IP, and add AAAA records for the droplet's IPv6.
- [ ] Watch logs for 24 to 48 hours.
- [ ] On the UDM Pro, **disable** (don't delete yet) the WAN 80/443 port forwards to `192.168.3.30`.
- [ ] Confirm from cellular: the home public IP has no open ports and censer.cloud still works.
- [ ] After a week with no issues, delete the forwards and raise the DNS TTL back to 3600.
- [ ] Decide whether `home.bitforger.dev` should stay public. With the forwards gone it won't be reachable from the internet. Use the tailnet instead.

Rollback: point DNS back to the home IP and re-enable the disabled UDM forwards.

## Phase 6: managed database (open question)

The app still reaches the database from the home IP, which is dynamic.

The database is an **Aiven PostgreSQL** service (`censer-cloud-censer-cloud.k.aivencloud.com`, port 25379), not a DigitalOcean managed database. Aiven allows IP-based trusted sources.

- Add the droplet's reserved IP to the Aiven service's allowed IP addresses. Keep the home IP allowlisted until cutover, then remove it.
- Keep `sslmode` verification on. The app uses the `DATABASE_CERT` secret, so the server name must still match the certificate.
- The app currently reaches Aiven from the home IP. Nodes egress through the home WAN IP today, so the allowlist entry stays valid while the cluster is in the DMZ.

**Note:** the DMZ move broke DNS for the cluster (see the incident note in project memory), and that outage is separate from this plan.

## Repo hygiene (do first)

This repo (`BitForger/dotfiles`) is **public** and tracks Secret manifests with values in them:

- `k8s/cert-manager/digital-ocean-secret.yaml`
- `k8s/ddns/ddns.secret.yaml`
- `k8s/github-regsitry.secret.yaml`
- `k8s/traefik-dashboard-secret.yaml`

These values do not match what is currently running in the cluster, but they are in git history.

- [ ] Revoke and rotate the DigitalOcean tokens, the GHCR token, and the dashboard credentials, unless they were already revoked.
- [ ] Remove the files from git and add them to `.gitignore`. Replace them with SOPS-encrypted files or 1Password CLI injection.
- [ ] Optionally purge history with `git filter-repo`. Rotation is what actually matters.

## Costs

- Droplet: about $4 to $6 a month.
- Reserved IP: free while assigned.
- Tailscale: free personal plan.
