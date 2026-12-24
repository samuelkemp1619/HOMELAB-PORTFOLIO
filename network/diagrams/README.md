# Homelab Network Architecture

This public, illustrative overview describes the design and technical outcomes without publishing operational identifiers or exact configuration. It is not a live topology inventory.

## Logical topology

![December 24, 2026 cluster overview with NetBox, centralized logging and alerting](../../Homelab%20Architecture_%20Proxmox%20Cluster%20Overview.png)

```mermaid
flowchart TB
    WAN((Internet)) --> FW["Active OPNsense firewall / router<br/>Node A"]
    FW --> SW["Managed VLAN-aware switching"]
    SW --- AP["Wireless access point"]
    SW --> MG["VLAN 10 — Management"]
    SW --> TR["VLAN 20 — Trusted"]
    SW --> IO["VLAN 30 — IoT"]
    SW --> GU["VLAN 40 — Guest"]
    SW --> WI["VLAN 50 — Internet-only Wi-Fi"]
    SW --> DMZ["VLAN 60 — DMZ"]
    SW --> INFRA["VLAN 100 — Infrastructure"]
    SW --- CL["Four-node Proxmox cluster<br/>Mixed bridge configuration"]
    REM["Authorized remote devices"] --> TS["Tailscale overlay"]
    TS --> SUB["Node A / Node B subnet routers"]
    SUB --> MG
    CL --> DNS["Redundant Pi-hole DNS<br/>Nodes A & C"]
    CL --> MON["Monitoring • Node B<br/>Prometheus / Grafana / Dashy / Uptime Kuma"]
    CL --> NETBOX["NetBox inventory • Node B"]
    CL --> LOGS["Loki • Node C<br/>Authenticated private logging"]
    CL -. "Selected journals via Alloy" .-> LOGS
    LOGS --> MON
    MON --> ALERT["Pushover alert delivery"]
    CL --> PROXY["Internal HTTPS reverse proxy<br/>Node B"]
    CL --> VAULT["Vaultwarden • Node C"]
    CL --> SECRETS["Infisical • Node C"]
    CL --> WIN["Windows Server / AD lab<br/>Node D"]
    CL -. "Scheduled backups" .-> BK["NFS backup storage • Node B"]
    DMZ --> PUB["NGINX / RustDesk / game workloads<br/>Node B"]
    MG --> PROXY
    TR -->|"Selected services"| PROXY
    PROXY -->|"Restricted backend"| SECRETS
    MON -. "Dashboard display" .-> PI["Raspberry Pi kiosk"]
```

[Standalone Mermaid source](homelab-network.mmd) · [Detailed technical topology](technical-topology.md)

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

- Separate management, trusted, IoT, guest, internet-only wireless, DMZ and additional infrastructure networks (VLANs 10, 20, 30, 40, 50, 60 and 100).
- Configured VLAN-aware switching, virtual routing and inter-network firewall policies.
- Resolved a wireless DHCP issue using packet captures and configuration review; internet connectivity and internal-service isolation were validated for the dedicated wireless segment.
- Implemented redundant DNS filtering and verified selected resolver fallback behavior.
- Operate scheduled backups, infrastructure monitoring and encrypted remote administration. Node D has a non-VLAN-aware management bridge, unlike the tagged management configuration on Nodes A–C.
- December 2026: private HTTPS with native Proxmox ACME, internal reverse proxy, service records on both Pi-holes, Uptime Kuma and Infisical. Public NGINX web hosting and RustDesk remain isolated in the DMZ. December 24: the illustrative PNG and Mermaid sources include NetBox, native Alloy agents, Loki, Grafana Pushover alerting, both management subnet routers and updated backup coverage; controlled failover and restoration remain unverified.

Physical path redundancy, firewall high availability and comprehensive client failover were not established by this documentation. Configuration review does not establish every end-to-end traffic outcome.

## Related work

- [Wireless segmentation and DHCP troubleshooting](../opnsense-vlan-architecture/case-studies/unrestricted-wireless-vlan50.md)
- [Proxmox cluster](../../virtualization/proxmox/)
- [Monitoring](../../monitoring/prometheus-grafana/)
- [DMZ web hosting and remote support](../opnsense-vlan-architecture/case-studies/dmz-web-and-remote-support.md)
- [Internal HTTPS](../internal-https/)
- [Infisical](../../security/infisical/)
- [Tailscale](../tailscale-remote-access/)

Public documentation excludes actual addresses, internal hostnames, device identifiers, exact internal endpoints, switch port maps and operational authentication settings.
