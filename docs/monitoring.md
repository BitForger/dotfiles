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
| Blackbox exporter (optional) | External reachability of `https://censer.cloud/` | ClusterIP only |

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
| `k8s/monitoring/blackbox-exporter.values.yaml` | Values for the optional blackbox exporter. |
| `k8s/monitoring/probe-censer.yaml` | Probe for `https://censer.cloud/`. |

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
| CenserExternalProbeFailing | blackbox probe fails for 5m | critical |

Alerts only fire into Alertmanager. A notification receiver must be configured there separately.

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

# Optional external probe
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install blackbox prometheus-community/prometheus-blackbox-exporter \
  -n metrics-system -f k8s/monitoring/blackbox-exporter.values.yaml
kubectl apply -f k8s/monitoring/probe-censer.yaml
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
* **No app NetworkPolicy change.** `altar-scheduler` keeps `default-deny-all`. Nothing scrapes it.
* **Blackbox probe path.** Pods cannot hairpin to the WAN IP (`108.212.105.98`), so an unmodified
  probe times out. The exporter pins `censer.cloud` and `api.censer.cloud` to the Traefik VIP
  `192.168.3.30` with `hostAliases`. The probe therefore covers MetalLB, Traefik, the certificate and
  nginx, but not the WAN port forward or public DNS. Testing those needs a vantage point outside the
  network (the edge droplet is the natural place). Only the UI is probed: the API has no
  unauthenticated health route, and probing `/api/v1/invite/*` would hit rate limits.
* **Access logs stay off** (invite tokens are in the path), so there is no client-IP data here.
  Adding Loki would need path redaction first.
* **Edge proxy cutover.** Traefik will see the proxy's Tailscale address as the peer, but the
  metrics and dashboards are unaffected. Update `forwardedHeaders.trustedIPs` as documented in
  `docs/censer-cloud-edge-proxy.md`.
