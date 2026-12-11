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

To manually publish the do-ddns image, run the Docker workflow with an `image_tag`.
If that Git tag exists, the workflow builds its commit; otherwise, it creates the tag
on the latest `main` commit and builds it. The value must be valid as both a Git and
Docker tag. The image is published to GHCR under that tag, and the matching GitHub
release is created or updated with its image reference and digest. Existing release
notes are preserved.

## Continuous deployment
Flux deploys `censer.cloud` after each image build, pulling from GHCR. See [docs/flux.md](docs/flux.md).

## Monitoring
Prometheus and Grafana (kube-prometheus-stack in `metrics-system`) monitor the `censer.cloud`
deployment using only cluster-side data (Traefik, cert-manager, kube-state-metrics). The app
exposes nothing. See [docs/monitoring.md](docs/monitoring.md).
