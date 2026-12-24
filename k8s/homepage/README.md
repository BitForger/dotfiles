# Homepage Config

## Overview
This directory contains the configuration files for the [homepage project](https://gethomepage.dev).

## Requirements

- [Kustomize](https://kubernetes-sigs.github.io/kustomize/) v4.5.7 or later
- [Kubectl](https://kubernetes.io/docs/tasks/tools/) v1.28.0 or later
- [1Password CLI](https://developer.1password.com/docs/cli/) v2.15.0 or later

## Installation
```sh
{ kustomize build .; echo ---; cat base/widget-secret.yaml; } | op inject | kubectl apply -f -
```

## Widget credentials
Credentials live in the `homepage-widgets` Secret (`base/widget-secret.yaml`), which the
Deployment exposes as environment variables. `base/configmap.yaml` only holds placeholders.
The Secret is appended to the install command and is not a Kustomize resource, because Kustomize
wraps long lines and that breaks the `op://` references.

To add one:
1. Add a `HOMEPAGE_VAR_<NAME>` key with its `op://` reference to `base/widget-secret.yaml`.
2. Use it in `services.yaml` as `'{{ "{{HOMEPAGE_VAR_<NAME>}}" }}'`. The outer `{{ "..." }}`
   stops `op inject` from rejecting the Homepage placeholder.

Environment variables are read when the pod starts. After changing only a secret value, run
`kubectl -n homepage rollout restart deployment/homepage`.
