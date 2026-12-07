
Install K3S
```sh
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.34.2+k3s1" INSTALL_K3S_EXEC="server" sh -s - --disable=traefik --disable=servicelb --node-taint 'node-role.kubernetes.io/master=true:NoSchedule'
```

Join Cluster
```sh
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.34.2+k3s1" K3S_TOKEN="K10451089c8a9fdad5c740595b146f1db6a92d64f978b6143fd6c31757f03386ab0::server:a22f3676092b3ee4b498fd66d7114737" K3S_URL="https://192.168.3.10:6443" K3S_NODE_NAME="k3s-node-3" sh -
```

Install Cert Manager
```sh
helm upgrade \
  --install \
  --wait \
  cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --version v1.21.1 \
  --namespace cert-manager \
  --create-namespace \
  -f cert-manager.values.yaml
```

Install MetalLB
```sh
kustomize build ./k8s/metallb | kubectl apply -f -
```

Install Traefik

Helm does not upgrade CRDs shipped in a chart's `crds/` directory, so apply them first when the
chart version changes (Gateway API CRDs are not needed: the Gateway provider is not enabled).

```sh
helm show crds oci://ghcr.io/traefik/helm/traefik --version 43.1.0 \
  | kubectl apply --server-side --force-conflicts -f -

helm upgrade -f k8s/traefik/values.yaml \
  --install \
  --create-namespace \
  --namespace traefik \
  --version 43.1.0 \
  traefik oci://ghcr.io/traefik/helm/traefik
```

Install Headlamp
```sh
helm upgrade --install --wait --create-namespace -n headlamp headlamp headlamp/headlamp -f k8s/headlamp.values.yaml
```
