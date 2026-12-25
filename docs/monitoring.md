# Monitoring (Prometheus + Grafana)

Monitoring for the `censer.cloud` deployment (`altar-scheduler` namespace) runs on the existing
kube-prometheus-stack (Helm release `prom-stack`, namespace `metrics-system`).

## Principle: nothing is exposed

The app exports no metrics and has no `/metrics` route. Prometheus reads only data that already
exists inside the cluster, and every scrape is cluster-internal.

| Source | Data | Exposure |
|---|---|---|
| kube-state-metrics | Replicas, pod readiness, restarts, OOMKills | None (reads the Kubernetes API) |
| cAdvisor / kubelet | CPU, memory, throttling, network per pod | None |
| Traefik | Request rate, status codes, latency, 429s, bytes | `metrics` entrypoint `:9100` on the pod only. Not on either MetalLB VIP, not routed by any Ingress. |
| cert-manager | Certificate expiry and readiness | None |
| Blackbox exporter (optional) | Reachability of `https://censer.cloud/` and `https://api.censer.cloud/healthz`; API readiness via `/readyz` on the Service (in-cluster) | ClusterIP only |

Not available without instrumenting the app or adding logs: per-handler timings, DB pool stats,
per-user data, client IPs.

## How Prometheus discovers things

The Prometheus CR selects `ServiceMonitor`, `PodMonitor`, `Probe` and `PrometheusRule` objects by
the label `release: prom-stack`, in any namespace. Anything without that label is silently ignored.

## Files

| File | Purpose |
|---|---|
| `k8s/traefik/values.yaml` | `metrics.prometheus` block: `metrics` entrypoint, Service, and ServiceMonitor (created in `metrics-system`, scrapes the `traefik` namespace every 30s). Router labels are off because router names embed hostnames. |
| `k8s/cert-manager.values.yaml` | `prometheus.servicemonitor` enabled, in `metrics-system`, labelled `release: prom-stack`. |
| `k8s/monitoring/dashboards/censer-cloud.yaml` | "Censer Cloud" dashboard as a ConfigMap. |
| `k8s/monitoring/prometheusrule-censer.yaml` | Alert rules. |
| `k8s/monitoring/alertmanager.values.yaml` | Sends alerts to Discord. |
| `k8s/monitoring/grafana.values.yaml` | Keeps Grafana on the internal VIP. |
| `k8s/monitoring/k3s.values.yaml` | Turns off monitoring for components K3s runs inside its own process. |
| `k8s/monitoring/alertmanager-discord.secret.yaml` | Webhook Secret, filled from 1Password. |
| `k8s/monitoring/blackbox-exporter.values.yaml` | Values for the optional blackbox exporter. |
| `k8s/monitoring/probe-censer.yaml` | Probes for `https://censer.cloud/` and `https://api.censer.cloud/readyz`. |

## Dashboard

The Grafana sidecar (`grafana-sc-dashboard`) watches ConfigMaps labelled `grafana_dashboard: "1"`
in all namespaces and loads them automatically. The datasource uid is `prometheus` (the stack
default).

Rows: status stats (API/UI replicas, external probe, certificate days left, 5xx ratio, restarts),
traffic (requests per second by service and status code, 429s, API p50/p95/p99, bytes in/out),
and resources (CPU, memory, CPU throttling, pod network, pods not ready).

To change it: edit in the Grafana UI, export the JSON, and replace the `censer-cloud.json` key in
the ConfigMap. UI edits are lost on reload otherwise, so the ConfigMap is the source of truth.

## Alerts (`PrometheusRule/censer-cloud`)

| Alert | Condition | Severity |
|---|---|---|
| CenserApiReplicasLow | API available replicas < 2 for 5m | warning |
| CenserApiDown / CenserUiDown | 0 available replicas for 2m | critical |
| CenserPodRestarting | > 3 restarts in 1h | warning |
| CenserPodOOMKilled | last termination was OOMKilled | warning |
| CenserHigh5xxRatio | 5xx > 5% of requests for 5m | critical |
| CenserHighLatency | API p95 > 1s for 10m | warning |
| CenserRateLimitSurge | > 1 req/s of 429 for 5m | warning |
| CertificateExpiringSoon | < 14 days to expiry | warning |
| CertificateNotReady | Certificate not Ready for 15m | warning |
| CenserExternalProbeFailing | blackbox probe of the UI fails for 5m | critical |
| CenserApiHealthProbeFailing | blackbox probe of the public `https://api.censer.cloud/healthz` fails for 5m | critical |
| CenserApiReadyProbeFailing | in-cluster blackbox probe of the API's `/readyz` fails for 5m | critical |

## Alert delivery

Alertmanager sends every `warning` and `critical` alert (these and the chart's own) to Discord. A contact point in
Grafana does not do this: it only receives alerts from rules created in Grafana.

Set it up once. Copy the webhook address from Discord (channel settings, Integrations, Webhooks; Grafana does not show
a saved one) into 1Password: vault `HomeLab Secrets`, item `Alertmanager`, field `discord webhook`.

```sh
# 1. Create the Secret, filling in the address from 1Password.
op inject -i k8s/monitoring/alertmanager-discord.secret.yaml | kubectl apply --server-side -f -

# 2. Point Alertmanager at it. Restarts Alertmanager only, not Grafana or Prometheus.
helm upgrade prom-stack prometheus-community/kube-prometheus-stack -n metrics-system \
  --version 91.8.1 --reuse-values \
  -f k8s/monitoring/alertmanager.values.yaml -f k8s/monitoring/grafana.values.yaml -f k8s/monitoring/k3s.values.yaml

# 3. Send a test alert. It arrives in Discord after about 30 seconds and resolves by itself.
kubectl -n metrics-system exec alertmanager-prom-stack-kube-prometheus-alertmanager-0 -c alertmanager -- \
  amtool alert add CenserTestAlert severity=warning --annotation='summary="Test alert, ignore"' \
  --alertmanager.url=http://localhost:9093
```

If nothing arrives, check `kubectl -n metrics-system logs alertmanager-prom-stack-kube-prometheus-alertmanager-0 -c
alertmanager` and the `prom-stack-kube-prometheus-operator` logs for a rejected config.

Alerts cannot be delivered if the cluster or the home internet connection is down. Catching that needs a check from
outside the network.

**Change `prom-stack` settings through values files, not by editing objects.** A `helm upgrade` overwrites edits made
with kubectl or Headlamp. Before upgrading, compare the rendered result with the live objects (`--dry-run=server` then
`kubectl diff`), not only with the previous release.

**Grafana has no persistent storage.** Anything created in its UI, including contact points, is lost when its pod is
replaced. Dashboards survive because they come from ConfigMaps.

## Rollout

```sh
# Traefik (apply CRDs first, see "Intall Instructions.md")
helm upgrade -f k8s/traefik/values.yaml --install --create-namespace -n traefik \
  --version 43.1.0 traefik oci://ghcr.io/traefik/helm/traefik

# cert-manager (chart v1.21.3). Add the repo once: helm repo add jetstack https://charts.jetstack.io
helm upgrade cert-manager jetstack/cert-manager -n cert-manager --version v1.21.3 \
  -f k8s/cert-manager.values.yaml

# Dashboard and alerts
kubectl apply -f k8s/monitoring/dashboards/censer-cloud.yaml \
              -f k8s/monitoring/prometheusrule-censer.yaml

# Optional probes. First deploy the app release whose NetworkPolicy admits the blackbox exporter (see below).
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install blackbox prometheus-community/prometheus-blackbox-exporter \
  -n metrics-system -f k8s/monitoring/blackbox-exporter.values.yaml
kubectl apply -f k8s/monitoring/probe-censer.yaml
```

**Do not apply `probe-censer.yaml` until the deployed app lets the blackbox exporter reach the API.**
`/readyz` is not public (the app's ingress answers `404`), so it is probed on the Service, and the
app's `api` NetworkPolicy must admit the `prometheus-blackbox-exporter` pods from `metrics-system`.
Before that release the in-cluster probe times out and `CenserApiReadyProbeFailing` fires after
5 minutes. Re-run the `helm upgrade` above too: it adds the `http_2xx_internal` module. The first
command must print `200` and the probe must report `probe_success 1`:

```sh
curl -s -o /dev/null -w '%{http_code}\n' https://api.censer.cloud/healthz
kubectl -n metrics-system port-forward svc/blackbox-prometheus-blackbox-exporter 9115 &
curl -s 'http://localhost:9115/probe?module=http_2xx_internal&target=http://altar-scheduler-api.altar-scheduler.svc:3000/readyz' \
  | grep '^probe_success'
```

## Verify

```sh
kubectl -n metrics-system port-forward svc/prom-stack-kube-prometheus-prometheus 9090
# http://localhost:9090/targets -> cert-manager and traefik-metrics should be UP
```

Useful queries:

```promql
count by (service) (traefik_service_requests_total)           # real Traefik service names
count(certmanager_certificate_expiration_timestamp_seconds)    # certificates tracked
```

Verified on 2026-12-08: cert-manager (v1.21.3) and both Traefik metrics targets are `up`, and
cert-manager series are present. Traefik request series appear only after traffic flows.

## Gotchas

* **Traefik service names.** Dashboard and alert queries match `service=~"altar-scheduler.*"` and
  `altar-scheduler-altar-scheduler-api.*` (Ingress provider naming, e.g.
  `altar-scheduler-altar-scheduler-api-3000@kubernetes`). If panels are empty, check the real
  names with the query above.
* **Traefik metrics and PSA / NetworkPolicy.** The `traefik` namespace is PSA `restricted` and has
  no NetworkPolicy. If a default-deny is added later, allow `metrics-system` to reach TCP 9100.
* **App NetworkPolicy.** `altar-scheduler` keeps `default-deny-all`. Nothing scrapes it; the only
  extra ingress is the blackbox exporter pods to the API on TCP 3000, for `/readyz`.
* **Blackbox probe path.** Pods cannot hairpin to the WAN IP (`108.212.105.98`), so an unmodified
  probe times out. The exporter pins `censer.cloud` and `api.censer.cloud` to the Traefik VIP
  `192.168.3.30` with `hostAliases`. The probes therefore cover MetalLB, Traefik, the certificates,
  nginx and the API, but not the WAN port forward or public DNS. Testing those needs a vantage point
  outside the network (the edge droplet is the natural place).
* **API probes.** The public `/healthz` (no database) checks the edge path to the API and fires
  `CenserApiHealthProbeFailing`. `/readyz` is probed on the Service, not through Traefik, because
  the app hides it publicly (it pings Postgres); a database outage fires
  `CenserApiReadyProbeFailing`. Neither needs a login, and probing `/api/v1/invite/*` would hit
  rate limits.
* **Access logs stay off** (invite tokens are in the path), so there is no client-IP data here.
  Adding Loki would need path redaction first.
* **Edge proxy cutover.** Traefik will see the proxy's Tailscale address as the peer, but the
  metrics and dashboards are unaffected. Update `forwardedHeaders.trustedIPs` as documented in
  `docs/censer-cloud-edge-proxy.md`.
