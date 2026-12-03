# Changelog

**Repository:** `dpn-health-monitoring-service`  
**Description:** `Tracks all notable changes, version history, and roadmap toward 1.0.0 following Semantic Versioning.`

<!-- SPDX-License-Identifier: OGL-UK-3.0 -->

--- 

All notable changes to this repository will be documented in this file.

This project follows **Semantic Versioning (SemVer)** ([semver.org](https://semver.org/)), using the format:

`[MAJOR].[MINOR].[PATCH]`
- **MAJOR** (`X.0.0`) – Incompatible API/feature changes that break backward compatibility.
- **MINOR** (`0.X.0`) – Backward-compatible new features, enhancements, or functionality changes.
- **PATCH** (`0.0.X`) – Backward-compatible bug fixes, security updates, or minor corrections.
- **Pre-release versions** – Use suffixes such as `-alpha`, `-beta`, `-rc.1` (e.g., `2.1.0-beta.1`).
- **Build metadata** – If needed, use `+build` (e.g., `2.1.0+20260314`).

---

## How to Update This Changelog

1. When making changes, update this file under the **Unreleased** section.
2. Before a new release, move changes from **Unreleased** to a new dated section with a version number.
3. Follow **Semantic Versioning** rules to categorise changes correctly.
4. If pre-release versions are used, clearly mark them as `-alpha`, `-beta`, or `-rc.X`.

---

## Release 2.1.2 - December 2026

### Added
- GitHub Actions: added `IMAGE_REGISTRY` (`ghcr.io/energy-dsi`) to the Azure environment configs
- Prometheus health UI `loadBalancerIP` is now a parameter (`prometheusHealthUi.loadBalancerIP`)

### Fixed
- Updated the Data Prepper deployment with `JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics` to fix Java4Shell (CVE-2026-114938), a memory-corruption vulnerability in OpenJDK's Base64 decoder
- AWS: updated the Thanos object storage bucket name and the OpenSearch AWS values and statefulset

### Removed
- None

## Release 2.1.1 - November 2026

### Added

- Shared DPN: Added portal tiles for shared DPN job runners and vaults

### Fixed

- AWS: Config file hot fix for the Health Monitoring AWS deployment - vendored the kube-prometheus-stack chart, updated the Thanos bucket name, load balancer IP and Prometheus/Thanos value files, and made these changes safe for the Azure ADO pipelines
- fixed container log structure 

### Removed

- None

---

## Release 2.1.0 - October 2026

### Added

- Keycloak authentication on the OTel Collector
- GRPC Gateway Client changed from http to https
- DPN UI Portal access has been granted to dpnoperator role
- Data Pipeline Orchestration which was using Airflow in DPN UI Portal has been replaced with Data Product Management url

### Fixed

- None

### Removed

- None

---

## Release 2.0.0 - September 2026

### Added

- DPN Unified portal app component
- CI pipeline for `app/dpn-portal` (`.pipelines/azure-pipelines/ci-pipelines/dpn-portal-ci.yaml`)
- `dpnPortalImageTag` parameter on `monitoring-master-cd.yaml` to deploy dpn portal
- OAuth2 Proxy for Keycloak-based authentication with OpenSearch, Perses, Jaeger, and DPN Portal
- TLS/HTTPS support for the OTel Collector
- TLS on Data Prepper
- Role based access management for DPN UI Components. Two roles defined dpnadmin (edit and view facility) and dpnreader (only view facility). Users need to create user for specific role to access the UI Components.

### Fixed

- None

### Removed

- nginx proxy service
---

## Release 1.0.0 - July 2026

- Established initial Health Monitoring project structure, baseline configuration, and repository setup.
- Added OpenTelemetry (OTEL) collector configuration, deployment, and monitoring enhancements.
- Deployed Jaeger service with ingester fixes and ZooKeeper PVC configuration.
- Standardized Kafka and trace encoding to the otlp_proto format.
- Added OpenSearch configuration for monitoring and observability.
- Integrated Prometheus Helm chart with Thanos secret configuration.
- Improved log status and file-scan service dashboards.
- Implemented NGINX for the Health Monitoring service, including image and deployment management.
- Updated Data Prepper service configuration mapping.
- Enhanced heartbeat processing logic and operational functionality.
- Improved resilience and storage configuration

---

## Maintained by the National Energy System Operator (NESO)

Copyright 2026 NESO.  This work is licensed under the Open Government Licence 3.0 (OGL). This work has been developed by NESO using content licensed by the Department for Business and Trade (UK) under the OGL.   
 
Licensed under the Open Government Licence v3.0.

For full licensing terms, [OGL_LICENSE.md](./OGL_LICENSE.md)
