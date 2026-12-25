# Continuous deployment with Flux

Flux runs in the cluster and deploys `censer.cloud` after every successful image build. GitHub Actions only pushes to
GHCR; it holds no cluster credentials and nothing connects inward.

```
GitHub Actions (app repo)                      cluster
  tests -> build images -> publish manifests
                           to ghcr.io/.../deploy  <---- Flux checks every minute, then applies
                           and tag `production`
```

The "manifests" are the app repo's `bin/k8s/`, with both images pinned to the digests that run built. Secrets are
**not** among them: the API reads its own from 1Password when it starts, using a token you put in the cluster by hand
(see [Secrets](#secrets)).

## Before you start

- The app repo changes are merged to `master`: `bin/publish-deploy-bundle.sh` and the updated
  `.github/workflows/build-and-push.yml`.
- `kubectl` points at `homelab`, and the `altar-scheduler` namespace, `altar-scheduler-op-token` and `github-registry-secret` exist (they already
  do).

## 1. Publish the first bundle

Push a version tag in the app repo:

```sh
git tag v27.2 && git push origin v27.2
```

Wait for the workflow to finish. Until Flux is installed this changes nothing in the cluster. A package named
`altar-server-scheduler/deploy` appears under your GitHub packages.

## 2. Install Flux

```sh
brew install fluxcd/tap/flux
flux check --pre
flux install --version=v2.10.1 --components=source-controller,kustomize-controller
kubectl apply --server-side --field-manager=psa -f k8s/pod-security/namespaces.yaml
flux check
```

Only the two controllers this needs are installed. There is no `flux bootstrap`: Flux gets no access to any git
repository.

## 3. Give Flux read access to GHCR

Create a GitHub **classic** personal access token with only `read:packages`, and save it in 1Password (the command
below expects `op://HomeLab Secrets/GitHub Personal Access Token/credential`).

```sh
kubectl -n flux-system create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=BitForger \
  --docker-password="$(op read 'op://HomeLab Secrets/GitHub Personal Access Token/credential')"
```

Note the token's expiry date. When it expires, deployments stop and nothing alerts you.

## 4. Check what will change

Compare the published bundle with what is running:

```sh
mkdir -p /tmp/bundle
flux pull artifact oci://ghcr.io/bitforger/altar-server-scheduler/deploy:production --output /tmp/bundle \
  --creds "BitForger:$(op read 'op://HomeLab Secrets/GitHub Personal Access Token/credential')"
kubectl diff -k /tmp/bundle
```

Expect the two `image:` lines to change and, the first time, a `prune: disabled` annotation on the namespace. Stop and
look into anything else: Flux will overwrite it.

## 5. Turn it on

```sh
kubectl apply -f k8s/flux/altar-scheduler.yaml
flux get sources oci
flux get kustomizations --watch
```

Both should become `Ready`. Then confirm the pods run a pinned image:

```sh
kubectl -n altar-scheduler get deploy -o jsonpath='{range .items[*]}{.spec.template.spec.containers[0].image}{"\n"}{end}'
```

## Everyday use

**Deploy:** push a `v*` tag. A manual run of the build workflow from `master` deploys too. A manual run from any
other branch still publishes a signed bundle, but Flux rejects it: the OCIRepository only accepts bundles signed by
the release workflow on a `v*` tag or `master` (`spec.verify`). `flux get sources oci` then shows the source not
Ready with a verification error, and the last good version keeps running.

**See what is running:**

```sh
flux get sources oci          # bundle version and commit
flux get kustomizations       # Ready, or why not
```

**Deploy now instead of waiting a minute:** `flux reconcile kustomization altar-scheduler --with-source`

**Roll back:** point Flux at an earlier version. It stays there, ignoring new builds, until you point it back.

```sh
kubectl -n flux-system patch ocirepository altar-scheduler --type merge -p '{"spec":{"ref":{"tag":"v27.2"}}}'
# later, to follow new builds again:
kubectl -n flux-system patch ocirepository altar-scheduler --type merge -p '{"spec":{"ref":{"tag":"production"}}}'
```

Only versions published by the new workflow have a bundle, so you cannot roll back to anything before the first one.
Rolling back does not undo database migrations.

`kubectl rollout undo` and hand edits to the app's objects do not last: Flux puts the bundle's version back.

## Secrets

The API starts as `op run`, which resolves `op://` references from the 1Password vault `censer-prod` (the app repo's
ADR 0019).

**Change a secret:** edit it in `censer-prod`, then restart the API. Running pods keep the old value until then.

```sh
kubectl -n altar-scheduler rollout restart deployment/altar-scheduler-api
```

**Recreate the token** (a rebuilt cluster):

```sh
op read 'op://HomeLab Secrets/censer cloud k8s service account/credential' | tr -d '\n' \
  | kubectl -n altar-scheduler create secret generic altar-scheduler-op-token --from-file=token=/dev/stdin
```

**Rate limit:** each API pod start costs about one request, out of a daily limit shared by the whole 1Password account.
To see usage:

```sh
OP_SERVICE_ACCOUNT_TOKEN="$(op read 'op://HomeLab Secrets/censer cloud k8s service account/credential')" \
  op service-account ratelimit
```

Rolling back to `v27.14` or earlier needs the old `altar-scheduler-secret` Secret, which those versions read instead.

## When something is wrong

| Symptom | Likely cause |
|---|---|
| Source not Ready, `unauthorized` or `denied` | The `ghcr-pull` token is wrong or expired |
| Kustomization not Ready, `forbidden` | A new kind of object needs a rule in `k8s/flux/altar-scheduler.yaml` |
| Kustomization not Ready, health check timeout | The new pods are not becoming ready; the old ones keep serving. Check `kubectl -n altar-scheduler get pods` and roll back |
| New API pods crash-looping with an `[ERROR]` from `op` | Bad or missing token, a renamed or removed 1Password field, 1Password unreachable, or the rate limit is used up |
| A build finished but nothing changed | Compare the revision in `flux get sources oci` with the build; check for a leftover rollback pin |

**Stop Flux from changing anything** (for hands-on debugging): `flux suspend kustomization altar-scheduler`, and
`flux resume kustomization altar-scheduler` afterwards.

**Remove it:** `kubectl delete -f k8s/flux/altar-scheduler.yaml` would delete the app's objects first, because pruning
is on. Run `flux suspend kustomization altar-scheduler` before deleting, which leaves the app running.
