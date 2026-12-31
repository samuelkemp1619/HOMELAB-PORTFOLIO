# Homelab Monitoring — Prometheus, Grafana, Dashy & Uptime Kuma

**Status (December 31, 2026):** Operational metrics, availability and centralized logging stack. Four dashboards, six alert rules, validated notification delivery and HTTPS dashboard navigation. Encrypted configuration copies verified; remaining coverage and recovery validation are pending.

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
- Grafana Loki and native Grafana Alloy
- Pushover notifications

## Architecture

The monitoring services run in a dedicated Proxmox LXC container on Node B.

This separates monitoring from the physical Proxmox hosts while providing centralized visibility into the environment.

General architecture:

```mermaid
flowchart LR
    SOURCES["Infrastructure / exporters"] --> P["Prometheus"] --> G["Grafana"] --> PI["Raspberry Pi kiosk"]
    SERVICES["Selected service endpoints"] --> K["Uptime Kuma"] --> P
    SOURCES --> A["Alloy / selected system journals"] --> L["Loki on Node C"] --> G
    G --> ALERT["Grafana-managed alert rules"] --> PUSH["Pushover"]
    CATALOG["Service catalog"] --> D["Dashy"]
```

Dashy provides an additional centralized dashboard for accessing homelab services. Uptime Kuma independently checks service availability and exposes metrics scraped by Prometheus. Private HTTPS endpoints are provided by a separate Nginx Proxy Manager LXC.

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
- December 24: integrated Kuma metrics into Prometheus. Fifteen service monitors reported UP, including RustDesk ID/relay, NetBox and the Loki TCP check. Three Prometheus scrape targets reported UP.
- Four dashboards created and then refined: Infrastructure, Network & DNS, Service Availability, and Centralized Logs. A revised kiosk playlist URL was verified on the running browser process. Dashy service links were expanded and configuration schema validation passed.
- Six Grafana-managed rules were created; normal-priority Pushover contact-point and real simulated firing notifications were received. Production threshold breaches were not artificially induced.
- Monitor coverage is not comprehensive; a TCP check of the logging endpoint alone does not establish ingestion or query health.

## Raspberry Pi Monitoring Display

A Raspberry Pi is used as a dedicated physical monitoring display.

The Pi operates as a kiosk-style dashboard display, allowing Grafana dashboards to remain visible without requiring a workstation to remain dedicated to monitoring.

This creates a physical Network Operations Center-style status display for the homelab.

## Backup & Recovery

A manual Proxmox `vzdump` backup and separate Grafana database recovery copy were created before the December Uptime Kuma deployment. December 24 dashboard and alert-rule export was copied in encrypted form to the NFS backup store on December 31; matching checksums and decryption comparison confirmed the copy matches the source. Dashy’s updated configuration was encrypted, copied and verified in the same manner. Encrypted Loki/Alloy configuration archives were verified to exist. Restore validation and comprehensive scheduled coverage remain separate work.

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

[Monitoring case study](case-studies/monitoring-stack.md) · [Centralized logging and alerting](case-studies/centralized-logging-and-alerting.md) · [Raspberry Pi kiosk](../graphy-grafana-kiosk/) · [Internal HTTPS](../../network/internal-https/) · [Infisical](../../security/infisical/) · [Remaining checkpoints](../../PROJECT-TODO.md)

## Operational alert coverage

| Rule | Condition | Pending period |
|---|---|---|
| Proxmox node offline | Reported node status below 1 | 2 min |
| Service unavailable | Kuma status below 1 | 2 min |
| Storage utilization | >80%, selected local and shared backup storage | 5 min |
| Host memory | >90% | 5 min |
| Monitored certificate expiration | <14 days | 5 min |
| Prometheus scrape failure | Target down or expected target absent | 2 min |

The alert queries returned nonempty data with zero threshold breaches at preview. All six rules were created. The December 31 checkpoint observed a storage warning, traced shared NFS and local storage to the same underlying filesystem, and removed one approved obsolete archive after validating newer backups. Storage fell from 80.49% to 74.84%; the operator confirmed the alert returned to normal. Test future changes using simulated metrics instead of interrupting production. No-data and evaluation errors can also generate notifications; shared monitoring infrastructure remains a common failure domain. An external dead-man check is not implemented.

## December 31 navigation and recovery checkpoint

Migrated 13 Dashy service links to certificate-verified private HTTPS, confirmed the Dashy container healthy and verified navigation. Graphy’s Chromium playlist now uses trusted HTTPS; remote desktop inspection confirmed dashboard rotation after restarting the kiosk session. Grafana and Dashy encrypted configuration export copies both passed decryption comparisons. Automatic exports, independent copies and isolated restores remain separate tasks; no alert threshold or backup-retention changes were made.
