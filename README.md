# Home Lab Config

## Overview
This repository contains the configuration files and scripts for my home lab setup.
The goal is to provide a comprehensive and organized structure for managing various aspects of my home lab,
including networking, server configurations, and automation.

## do-ddns container
The do-ddns container is a lightweight Alpine-based utility that keeps a DigitalOcean DNS record in sync with the current public IP address.
When it starts, it:
- looks up the current public IP using ipify
- reads the existing DNS record from DigitalOcean for the configured domain and record ID
- compares the current IP to the record value
- updates the DNS record when the IP has changed or no record exists yet

It expects the following environment variables:
- DOMAIN: the target domain name
- DO_TOKEN: a DigitalOcean API token with permission to update DNS records
- RECORD_ID: the ID of the DNS A record to update

This is useful for home lab setups where the public IP changes periodically and you want your domain to continue resolving to the correct address.

To manually publish the do-ddns image from a tag, use the GitHub CLI:

```sh
gh workflow run docker-publish-do-ddns.yml --ref v1.2.3
```

Alternatively, run the workflow from `main` and enter an `image_tag` in the GitHub UI:
if the tag exists, the workflow builds its commit; otherwise, it creates the tag on
the latest `main` commit and builds it. An entered tag takes precedence over the
selected ref. The tag must be valid as both a Git and Docker tag. The image is
published to GHCR under that tag, and the matching GitHub release is created or updated
with its image reference and digest. Existing release notes are preserved.

The scheduled build (monthly) releases the next patch of the highest `v*` version and
also tags the image `nightly`. No build publishes `latest`: the CronJob in
`k8s/ddns/ddns.ds.yaml` pins a version, so change it there to deploy a newer one.

GitHub runs the workflow definition stored at the selected ref, so older tags may not
support tag selection with a blank input. To build those tags, run the current workflow
from `main` and enter the tag in `image_tag` instead.

## Continuous deployment
Flux deploys `censer.cloud` after each image build, pulling from GHCR. See [docs/flux.md](docs/flux.md).

## Monitoring
Prometheus and Grafana (kube-prometheus-stack in `metrics-system`) monitor the `censer.cloud`
deployment using only cluster-side data (Traefik, cert-manager, kube-state-metrics). The app
exposes nothing. See [docs/monitoring.md](docs/monitoring.md).
