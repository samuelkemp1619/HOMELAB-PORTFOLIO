# Case Study: Centralized Logs and Proactive Infrastructure Alerting

**December 24, 2026 — implemented and tested within documented scope.**

## Problem

The existing metrics stack provided visibility but not a centralized way to correlate system journals or notify an administrator about sustained failures. The goal was to enable proactive observability without rebooting hypervisors or exposing private services.

## Architecture

```mermaid
flowchart LR
  N["Four Proxmox nodes"] --> A["Native Grafana Alloy agents"]
  A -->|"TLS + restricted writer access"| L["Loki / Nginx, dedicated LXC on Node C"]
  L -->|"Authenticated read API"| G["Grafana on Node B"]
  K["Uptime Kuma"] --> P["Prometheus"] --> G
  G --> D["Four operational dashboards"]
  G --> R["Six Grafana-managed alert rules"] --> S["Pushover"]
```

- Loki 3.7.0 deployed with persistent local filesystem data and a seven-day retention target; bound to local loopback behind authenticated TLS proxy. No public ingress.
- Native Grafana Alloy agents collect selected Proxmox systemd journals from all four nodes. Writer and reader credential roles are separated; private CA verification and source restrictions applied. Credentials and live log data stay private.
- Grafana reads historical Loki data. Prometheus scrapes Proxmox, Pi-hole and Uptime Kuma metrics. Dashboards summarize infrastructure, DNS, service availability and central logs.

## Evidence and alert design

| Validation | Observed result |
|---|---|
| Loki readiness and test push/query | Ready, test accepted and retrievable |
| Authentication | Anonymous request rejected; authenticated reader query succeeded |
| Agents | Four active and enabled; historical log entries returned for all four |
| Availability metrics | 15 services UP; three Prometheus scrape jobs UP |
| Rule query preview | Six nonempty queries with zero threshold breaches |
| Rule creation | Six rules created through a guarded API workflow |
| Pushover | Contact test received; later controlled simulated firing alert received |

The rules monitor reported Proxmox node state, service availability, selected disk utilization (>80%), host memory (>90%), monitored certificate expiry (<14 days) and scrape target failures. Pending periods are two or five minutes. Duplicate shared-backup storage aliases were omitted. Thresholds are configured values, not claims of a full SLA; evaluation of the six permanent rules should be checked in Grafana. A simulated test avoided intentionally failing production services. Pushover stays at normal notification priority.

## Recovery and limitations

Encrypted Loki and Alloy configuration copies on the NFS backup store were verified to exist. They contain sensitive recovery configuration and credentials; the encrypted archives and private keys are not published. They exclude historic logs and are not bootable LXC backups. Full guest backup, independent copies, automation, certificate renewal and isolated restoration are pending. Grafana definitions export was copied in encrypted form to backup storage on December 31; source and destination checksums matched and decryption comparison passed. This is not a restoration test or an independently durable/offsite copy. Pushover contact credentials and historical metric data are not protected by the definition export. If the monitoring host or Internet connection itself fails, local notifications may not be delivered; external outage detection remains an open task. TCP availability checks do not prove log ingestion, and the private custom CA certificate is separate from Kuma's existing reported certificate set.

## Skills demonstrated

Linux systemd, journal collection, Docker Compose, secure reverse proxying, TLS and credential separation, LogQL, PromQL, Grafana provisioning, alert testing, configuration backup and operational documentation.

## December 31 follow-up

The storage utilization rule identified shared backup storage exceeding 80%. A read-only inspection showed the same underlying filesystem was represented by several storage entries, not multiple independent drives. After confirming newer successful archives existed, removed an operator-approved obsolete archive and verified utilization fell to 74.84%; the operator confirmed the alert returned to normal. No thresholds or retention policies were changed. Dashy and the Graphy playlist now use certificate-verified HTTPS; encrypted Dashy and Grafana configuration copies passed integrity and decryption comparisons.
