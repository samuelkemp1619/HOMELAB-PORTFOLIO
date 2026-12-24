# Four-Node Proxmox VE Cluster

## Project Overview

Designed, deployed, and administer a four-node Proxmox VE environment supporting virtualized networking, DNS filtering, monitoring, password management and private HTTPS, secrets management, public-facing DMZ services and Windows Server experimentation. The project demonstrates practical Linux systems administration, virtualization operations, network segmentation, service recovery, and backup management.

**Status:** Deployed and operational; four-node kernel and Proxmox update completed November 5, 2026.

## Detailed Case Study

[**Four-Node Cluster Operations and Recovery**](case-studies/four-node-cluster-operations.md) — Design decisions, workload placement, controlled power-loss exercise, DNS recovery, backup validation boundaries and documented operational results.

[**Power-Loss Recovery and Troubleshooting Incident**](case-studies/power-loss-recovery-incident.md) — Chronological incident timeline, observed failures, supported root-cause findings, corrective actions and recovery observations.


## Architecture

| Public node alias | Hardware | Workload focus |
|---|---|---|
| Node A | Dell OptiPlex 3000 (`dmidecode` verified); i5-12500T (6C/12T), 32 GB DDR4-3200, Samsung 970 EVO Plus 1 TB NVMe, Realtek Gigabit Ethernet | Virtual firewall and DNS infrastructure |
| Node B | HP Elite Mini 600 G9 | Application hosting and monitoring |
| Node C | HP Elite Mini 600 G9 | DNS and password-management containers |
| Node D | Dell PowerEdge R640 | Windows Server lab |

Node aliases intentionally replace internal hostnames in public documentation. Node A's system model and hardware specifications were verified from the host on November 5, 2026; the chassis form factor remains unspecified.

### Core technologies

**Proxmox VE · Debian Linux · KVM/QEMU · LXC · Corosync · LVM-thin · NFS · Linux bridges · 802.1Q VLANs · ZSTD · Prometheus · Grafana**

The four-node cluster uses Corosync for membership and quorum. With four expected votes and standard majority quorum, three votes are required. **Quorum is not the same as automatic VM failover**; no unverified high-availability behavior is claimed here.

## Service Placement

| Node | Documented workloads |
|---|---|
| Node A | Active OPNsense virtual firewall; primary Pi-hole DNS container; primary Tailscale subnet router |
| Node B | Standby OPNsense; AMP / Minecraft, NGINX website hosting and RustDesk in the DMZ; Dashy, Prometheus, Grafana, Uptime Kuma and exporters; NetBox; kitchen application stack; Nginx Proxy Manager, NFS backups; secondary Tailscale subnet router |
| Node C | Vaultwarden; secondary Pi-hole DNS; Infisical; Loki centralized logging; standby OPNsense |
| Node D | Windows Server 2025 and Windows 11 Pro Active Directory lab VMs |

Workload names are included for technical context; internal host addresses, MAC addresses, and VM management endpoints are omitted.

## Network Design

- Management and trusted networks are separated using VLANs; IoT, guest, internet-only Wi-Fi, DMZ and infrastructure segments are also configured in the lab (VLANs 10, 20, 30, 40, 50, 60 and 100).
- Nodes A, B, and C use VLAN-aware Linux bridges and a tagged management interface.
- Node D currently has a management bridge that is **not configured as VLAN-aware**; the network should not be described as uniformly VLAN-aware.
- OPNsense provides virtualized routing and firewall policy. Physical switch-port assignments have not been fully verified.

See the [network architecture documentation](../../network/diagrams/) for diagrams with identifying network details masked.

## Operational Work and Validation

### Cluster administration

- Confirmed four-node cluster quorum during October 2026 maintenance.
- Completed the November 5, 2026 update campaign across all four nodes: Proxmox Manager 9.2.25, running kernel 7.0.14-28-pve, successful reboots, and healthy four-node quorum. Confirmed OPNsense and Pi-hole service operation after the final reboot.
- Migrated the monitoring/application container to Node B and verified dashboard and network access afterward.
- Managed virtual machines, Linux containers, storage volumes, networking, and service startup behavior.
- Completed a controlled power-loss simulation and investigated subsequent network, quorum, and DNS recovery issues. Recovery work restored DNS resolution and routing; the test should **not** be presented as evidence of seamless high availability.

### DNS and service resilience

- Operate primary and secondary Pi-hole containers on different Proxmox hosts.
- Validated independent DNS resolution and filtering, with a controlled Linux resolver fallback test.

### Backups

- Configured scheduled Proxmox `vzdump` backups to off-node storage using ZSTD compression.
- Documented a snapshot-mode job and a separate stop-mode job.
- Previously documented retention targets were **3 latest, 7 daily, 4 weekly, and 3 monthly**; they are historical, not uniform current settings. December 13 review confirmed the secondary Pi-hole daily snapshot job with keep-last 3.
- Reviewed successful backup-task logs and failure notification configuration.


### Windows Server

- Installed and activated Windows Server 2025; deployed AD DS and DNS, joined a Windows 11 Pro test VM, and validated standard-user domain console sign-in. GPO configuration is paused. See [the AD lab case study](case-studies/windows-active-directory-lab.md).

## Challenges and Lessons Learned

| Challenge | Response / outcome |
|---|---|
| Cluster behavior following simulated power loss | Investigated quorum and network reachability, restored essential DNS and routing, and identified recovery dependencies |
| Monitoring workload placement | Migrated the application/monitoring container and verified service accessibility afterward |
| DNS availability during host disruption | Maintained a secondary resolver on another node and validated selected recovery scenarios |
| Backup reliability | Established scheduled jobs, retention, and log verification while distinguishing backup success from restore readiness |
| Mixed host network configurations | Documented differences between VLAN-aware node bridges and the remaining host's untagged management bridge |

## Skills Demonstrated

- Proxmox VE, KVM/QEMU, and LXC administration
- Linux networking, bridges, VLANs, and virtual firewall integration
- Cluster membership and quorum troubleshooting
- Storage and backup policy management
- VM/container migration and operational validation
- Monitoring with Prometheus and Grafana
- Recovery troubleshooting and evidence-based technical documentation

## Security and Documentation Scope

This public write-up uses generic node aliases and omits full internal IP addresses, device MAC addresses, unique device identifiers, credentials, and private endpoints. Historical Git commits are not rewritten by this documentation update.

**Related projects:** [OPNsense and VLANs](../../network/opnsense-vlan-architecture/) · [Redundant Pi-hole](../../network/pihole-dns/) · [Monitoring](../../monitoring/prometheus-grafana/) · [Physical network diagrams](../../network/diagrams/)

## December 2026 update

Native ACME certificates issued and verified on all four nodes without replacing the cluster CA. Dedicated reverse proxy and Infisical LXCs deployed. See [HTTPS](../../network/internal-https/) and [Infisical](../../security/infisical/). December 24: Infisical and other application backups scheduled, including application-consistent local database backups; isolated recovery is not verified. All 12 then-running guests had archives and enabled jobs. The newly deployed logging LXC has encrypted configuration backups only and four stopped VMs remain deferred. NetBox inventory documented all four nodes and guest assignments; no automated reconciliation claim. See [backup coverage history](projects/backup-improvements.md) and [the current project roadmap](../../PROJECT-TODO.md).
