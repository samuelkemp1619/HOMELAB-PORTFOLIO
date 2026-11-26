# Homelab Network Architecture

This public, illustrative overview describes the design and technical outcomes without publishing operational identifiers or exact configuration. It is not a live topology inventory.

## Logical topology

```mermaid
flowchart TB
    WAN((Internet)) --> FW["Virtual firewall and router"]
    FW --> SW["Managed VLAN-aware switching"]
    SW --> MG["Management segment"]
    SW --> TR["Trusted clients"]
    SW --> IO["IoT segment"]
    SW --> GU["Guest segment"]
    SW --> WI["Isolated internet-only wireless"]
    MG --> CL["Four-node Proxmox cluster"]
    CL --> DNS["Redundant DNS filtering"]
    CL --> MON["Monitoring and dashboards"]
    CL --> APP["Self-hosted applications"]
    CL --> WIN["Windows Server lab"]
    CL -. "Scheduled backups" .-> BK["Backup storage"]
    SW --- AP["Wireless access point"]
    MON -. "Dashboard display" .-> PI["Raspberry Pi kiosk"]
```

[Standalone Mermaid source](homelab-network.mmd)

## Physical infrastructure

The lab combines managed switching, a wireless access point connected through a PoE injector, and four Proxmox hosts. Physical cable inventory, link negotiation, VLAN membership and ingress classification were reviewed using operator observations and configuration screenshots. Exact port mappings, firmware revisions, interface names and addressing are retained privately.

| Public alias | Hardware platform |
|---|---|
| Node A | Dell OptiPlex 3000 |
| Node B | HP Elite Mini 600 G9 |
| Node C | HP Elite Mini 600 G9 |
| Node D | Dell PowerEdge R640 |

Three compact hosts are mounted in a custom 3D-printed organizer with rack shelves. A Raspberry Pi displays Grafana dashboards.

## Segmentation and validation

- Separate management, trusted, IoT, guest and internet-only wireless networks.
- Configured VLAN-aware switching, virtual routing and inter-network firewall policies.
- Resolved a wireless DHCP issue using packet captures and configuration review; internet connectivity and internal-service isolation were validated for the dedicated wireless segment.
- Implemented redundant DNS filtering and verified selected resolver fallback behavior.
- Operate scheduled backups, infrastructure monitoring and encrypted remote administration.

Physical path redundancy, firewall high availability and comprehensive client failover were not established by this documentation. Configuration review does not establish every end-to-end traffic outcome.

## Related work

- [Wireless segmentation and DHCP troubleshooting](../opnsense-vlan-architecture/case-studies/unrestricted-wireless-vlan50.md)
- [Proxmox cluster](../../virtualization/proxmox/)
- [Monitoring](../../monitoring/prometheus-grafana/)

Public documentation excludes actual addresses, internal hostnames, device identifiers, exact service placement, switch port maps and operational authentication settings.
