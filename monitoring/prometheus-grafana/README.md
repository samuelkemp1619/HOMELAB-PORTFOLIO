# Homelab Monitoring — Prometheus, Grafana, Dashy & Uptime Kuma

**Status:** Operational monitoring stack. Uptime Kuma was added December 2026; full dashboard redesign, remaining checks and metrics integration are deferred.

## Monitoring Architecture at a Glance

![Sanitized Proxmox monitoring architecture overview](Proxmox%20Monitoring%20Dashboard%20Overview.png)

*December 2026 sanitized logical overview. It shows the monitoring components and the metric categories documented in the original dashboards; it is not a live screenshot or a source of measured values. Private node names, storage identifiers and workload IDs are intentionally omitted.*

## Overview

This project documents the centralized monitoring environment used to observe the health and availability of my homelab infrastructure.

The monitoring stack runs within a dedicated Linux container on the Proxmox cluster and provides metrics collection, visualization, dashboards, and service-health dashboards.

## Technologies

- Prometheus
- Grafana
- Dashy
- Uptime Kuma 2.5.13 (December deployment)
- Proxmox and Pi-hole exporters
- Proxmox VE
- Linux Containers (LXC)
- Linux
- Raspberry Pi kiosk display

## Architecture

The monitoring services run in a dedicated Proxmox LXC container on Node B.

This separates monitoring from the physical Proxmox hosts while providing centralized visibility into the environment.

General architecture:

```mermaid
flowchart LR
    SOURCES["Infrastructure / exporters"] --> P["Prometheus"] --> G["Grafana"] --> PI["Raspberry Pi kiosk"]
    SERVICES["Selected service endpoints"] --> K["Uptime Kuma"]
    CATALOG["Service catalog"] --> D["Dashy"]
```

Dashy provides an additional centralized dashboard for accessing homelab services. Uptime Kuma operates independently alongside the Prometheus metric path for service availability checks. Private HTTPS endpoints are provided by a separate Nginx Proxy Manager LXC.

## Prometheus

Prometheus provides time-series metric collection for the environment.

The monitoring system is designed to observe infrastructure health while retaining historical information that can be used for troubleshooting and trend analysis.

Monitoring covers Proxmox hosts, virtual machines, containers, and service metrics through configured exporters.

## Grafana

Grafana provides visualization of collected monitoring data.

Dashboards are used to provide visibility into:

- Infrastructure health
- Host availability
- Service availability
- Network behavior
- Resource utilization
- Historical trends

Resource utilization is primarily useful for identifying abnormal conditions rather than requiring constant manual review.

## Dashy

Dashy provides a centralized interface for accessing homelab services and monitoring resources.

It runs alongside the monitoring environment while remaining logically separate from Prometheus metric collection and Grafana visualization.

## Uptime Kuma

- Deployed Uptime Kuma 2.5.13 using Docker Compose alongside the existing monitoring services; container health was verified.
- Added initial service checks, including the operator-confirmed Infisical HTTPS monitor.
- Monitoring redesign is paused: remaining RustDesk and Minecraft checks, Grafana/Prometheus/Dashy checks, Kuma metrics integration, new dashboards and kiosk updates are not yet complete.
- Uptime Kuma checks availability; no comprehensive alerting, full service coverage, uptime SLA, or production Prometheus integration is claimed.

## Raspberry Pi Monitoring Display

A Raspberry Pi is used as a dedicated physical monitoring display.

The Pi operates as a kiosk-style dashboard display, allowing Grafana dashboards to remain visible without requiring a workstation to remain dedicated to monitoring.

This creates a physical Network Operations Center-style status display for the homelab.

## Backup & Recovery

A manual Proxmox `vzdump` backup and separate Grafana database recovery copy were created before the December Uptime Kuma deployment. Restore validation and comprehensive scheduled coverage remain separate work.

Backup and recovery readiness are tracked separately from this completed monitoring deployment.

## Skills Demonstrated

- Infrastructure monitoring
- Prometheus
- Grafana
- Linux administration
- LXC administration
- Time-series metrics
- Dashboard development
- Service monitoring
- Observability
- Troubleshooting


## December 2026 update

Grafana, Prometheus, Dashy and Kuma now have trusted internal HTTPS endpoints. Prometheus proxy access is management-only; direct backend access remains unchanged. See [internal HTTPS](../../network/internal-https/).

## Related work

[Monitoring case study](case-studies/monitoring-stack.md) · [Raspberry Pi kiosk](../graphy-grafana-kiosk/) · [Internal HTTPS](../../network/internal-https/) · [Infisical](../../security/infisical/) · [Remaining checkpoints](../../PROJECT-TODO.md)
