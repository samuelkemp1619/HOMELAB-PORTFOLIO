# Network & Cybersecurity Homelab Portfolio

A practical portfolio of **network administration, systems engineering, cybersecurity, virtualization** projects. This lab provides hands-on experience designing segmented networks, operating virtualized services, validating controls, monitoring infrastructure, and documenting technical outcomes.

> **Documentation approach:** This portfolio showcases implemented projects and technical outcomes. Milestones are distinguished from ongoing work and validation limitations. Unfinished capabilities are not presented as completed. Network addresses, device-specific identifiers, and credentials are omitted or masked in public examples.

## Homelab Architecture Overview

![Sanitized homelab architecture: four-node Proxmox cluster, segmented network, monitoring and security services](Homelab%20Architecture_%20Proxmox%20Cluster%20Overview.png)

*December 24, 2026 logical overview, refreshed to include NetBox, Loki/Alloy centralized logging, Grafana alerting, the second Tailscale subnet router and updated backup coverage. Public node aliases are used; it is not a physical cable map or live configuration inventory.*

[Network diagrams and technical topology](network/diagrams/) · [Project roadmap and checkpoints](PROJECT-TODO.md)

## Featured Projects

| Project | Demonstrated skills | Status |
|---|---|---|
| [Windows Server 2025 Active Directory lab](virtualization/proxmox/case-studies/windows-active-directory-lab.md) | AD DS, Windows DNS, Windows 11 domain join, standard-user authentication | Authentication validated; GPO paused |
| [Four-node Proxmox VE cluster](virtualization/proxmox/) | Linux administration, KVM/QEMU, LXC, cluster operations, backup scheduling, completed November 2026 cluster update | Completed |
| [OPNsense and VLAN architecture](network/opnsense-vlan-architecture/) | VLAN segmentation, routing, firewall configuration, DNS policy | Completed |
| [Unrestricted wireless VLAN 50](network/opnsense-vlan-architecture/case-studies/unrestricted-wireless-vlan50.md) | 802.1Q wireless segmentation, OPNsense DHCP/firewall, packet-capture troubleshooting | Completed |
| [DMZ web hosting and remote support](network/opnsense-vlan-architecture/case-studies/dmz-web-and-remote-support.md) | NGINX, RustDesk, WAN forwarding, split DNS, end-to-end troubleshooting | Operational; customer download and remote session revalidated |
| [Redundant Pi-hole DNS](network/pihole-dns/) | DNS filtering, dual resolvers, DHCP integration, selected recovery testing | Completed |
| [NetBox infrastructure inventory](network/netbox/) | DCIM, IPAM, virtualization inventory and API-assisted documentation | Operational; 17 guests reconciled; daily scoped sync enabled |
| [Monitoring and observability](monitoring/prometheus-grafana/) | Prometheus, Grafana, Dashy, exporters and Uptime Kuma | Operational; dashboards, alert delivery and encrypted config copies validated |
| [Tailscale remote administration](network/tailscale-remote-access/) | Encrypted overlay, subnet routing, remote access validation | Operational; remote recovery verified; redundant route failover untested |
| [Self-hosted RustDesk](network/rustdesk-remote-support/) | ID/relay service deployment, split DNS, remote session testing | Operational; remote session verified |
| [Secure web hosting](network/secure-web-hosting/) | NGINX virtual hosts, Cloudflare Tunnel, network isolation | Operational; hardening/recovery validation remains |
| [Vaultwarden deployment](security/vaultwarden/) | Password-manager hosting, Tailscale access recovery, container device troubleshooting | Operational; account-isolation and restore tests not documented |
| [Internal HTTPS and certificates](network/internal-https/) | Native ACME, DNS-01, TLS reverse proxy, access controls | Core deployment validated; renewal and OPNsense ACME pending |
| [Infisical secrets management](security/infisical/) | Self-hosted secrets platform, MFA, access control and project organization | Operational; machine-auth read RBAC validated; write validation and restore pending |
| [Network architecture diagrams](network/diagrams/) | Logical and physical topology documentation | Completed |
| [Custom three-tier micro-PC holder](hardware/micro-pc-rack/) | CAD iteration, 3D printing, hardware integration | Completed |
| [Rack shelf and node installation](hardware/rack-shelf-installation/) | Rack mounting, cabling, physical infrastructure | Completed |
| [Graphy Grafana kiosk](monitoring/graphy-grafana-kiosk/) | Raspberry Pi, Linux, kiosk deployment, dashboard presentation | Operational; HTTPS playlist and remote visual rotation verified |
| [Vaultwarden password audit](security/vaultwarden-password-audit/) | PowerShell, security hygiene analysis, reporting; historical audit findings | Completed |
| [Homelab credential rotation and MFA rollout](security/vaultwarden-password-audit/#november-2026-homelab-credential-hardening) | Credential rotation, TOTP enrollment, authentication testing, recovery planning | Completed |

## December 2026 infrastructure milestones

- December 31: Completed a targeted storage cleanup after a Grafana alert; shared backup-store utilization decreased from 80.49% to 74.84%. Validated encrypted Grafana and Dashy configuration copies by decrypting and comparing them with their sources. Migrated 13 Dashy links and Graphy’s Grafana playlist to trusted HTTPS; kiosk rotation verified remotely.
- December 31: Repaired hourly Pi-hole configuration synchronization and validated selective synchronization, both resolvers, and matching DNS settings. Independent scheduled-run verification remains a follow-up.
- December 31: Reconciled all 17 Proxmox guests against NetBox (no missing, duplicate or unmatched records). Configured a scoped daily sync of existing guests’ CPU, memory and physical-host assignment; write access and an initial service run validated. Scheduled execution remains to be verified.
- December 28: Infisical machine-identity authentication and least-privilege read access passed five authorization tests; write/delete validation remains pending.

- December 29: [RustDesk authentication recovery and customer download validation](troubleshooting/rustdesk-client-authentication-recovery.md) — corrected client configuration, verified external TCP and a remote session, and confirmed the existing public customer download. Production remains 1.5.3; signed 1.5.5 is staged pending release review.

- [Internal HTTPS and certificate automation](network/internal-https/) — native Proxmox ACME, internal reverse proxy, redundant DNS and validated access controls.
- [Infisical secrets management](security/infisical/) — operational licensed deployment, MFA, six projects and 34 production folders; machine-auth read access was validated December 28; write validation and backup restoration remain unfinished.
- [Uptime Kuma and monitoring](monitoring/prometheus-grafana/) — availability monitoring deployed; Infisical HTTPS monitor added. Kuma metrics integrated into Prometheus; four Grafana dashboards, centralized logs from all four nodes, and six alert rules deployed. Test Pushover notification delivered.
- [Vaultwarden connectivity recovery](security/vaultwarden/) — restored application access by resolving Tailscale LXC TUN-device availability.
- Both Pi-hole administration interfaces use management-restricted internal HTTPS. Both resolvers answered private records during the remote-access incident; the subsequent hourly sync failure was repaired on December 31.
- December 23–24: restored remote node connectivity and internal name resolution; configured a second management subnet-router candidate. Four-node quorum and management-port connectivity verified; controlled router failover is still pending.
- Deployed NetBox as the documented inventory of physical devices, VLANs, addresses, virtual machines and interfaces; automated imports were used for interface VLAN assignment.
- Expanded backup coverage to all 12 workloads running at the earlier December review, including application-aware backups. The logging service has encrypted configuration copies; the Windows Server lab VM was running again as of December 31 and has no enabled backup job in the reviewed list. Coverage review, isolated restores and independent/offsite retention remain pending.

## Featured Technical Case Studies

- [Four-Node Proxmox Cluster Operations and Recovery](virtualization/proxmox/case-studies/four-node-cluster-operations.md)
- [Power-Loss Recovery and Troubleshooting Incident](virtualization/proxmox/case-studies/power-loss-recovery-incident.md)
- [Unrestricted Wireless VLAN 50 — Deployment and DHCP Troubleshooting](network/opnsense-vlan-architecture/case-studies/unrestricted-wireless-vlan50.md)
- [Redundant Pi-hole DNS and Failover Testing](network/pihole-dns/case-studies/dns-redundancy-and-failover.md)
- [Centralized Monitoring and Observability](monitoring/prometheus-grafana/case-studies/monitoring-stack.md)
- [Centralized Logs and Proactive Alerting](monitoring/prometheus-grafana/case-studies/centralized-logging-and-alerting.md)
- [Remote-Access and DNS Recovery](troubleshooting/remote-access-dns-recovery.md)
- [Rolling Cluster Upgrade (historical)](virtualization/proxmox/case-studies/rolling-cluster-upgrade.md)
- [Backup Coverage Gap and Mitigation](virtualization/proxmox/projects/backup-improvements.md)
- [VLAN Migration](network/opnsense-vlan-architecture/case-studies/vlan-migration.md)
- [Tailscale LXC Networking Troubleshooting](troubleshooting/tailscale-lxc-networking.md)
- [Windows Server 2025 Active Directory Deployment and Domain Authentication](virtualization/proxmox/case-studies/windows-active-directory-lab.md)
- [DMZ Web Hosting and Self-Hosted Remote Support](network/opnsense-vlan-architecture/case-studies/dmz-web-and-remote-support.md)

## Selected Accomplishments

### Segmented network and DNS resilience

- Configured VLAN-based separation for management, trusted, IoT, guest, a dedicated unrestricted-internet wireless segment (VLAN 50), DMZ (VLAN 60), and additional infrastructure networking (VLAN 100), with OPNsense routing and firewall policies.
- Deployed a Grandstream SSID on VLAN 50 using Cloudflare DNS instead of Pi-hole; resolved a Dnsmasq interface-selection DHCP failure using multi-point packet captures. Client internet access and internal-service isolation were tested; subsequent validation was confirmed complete by the operator.
- Deployed two Pi-hole instances on separate Proxmox hosts and configured DHCP to advertise both DNS resolvers.
- Configured hourly primary-to-secondary DNS configuration synchronization using Nebula Sync. Repaired the December 24 HTTP 403 on December 31; selective synchronization and both independent resolvers validated.
- Verified independent DNS resolution and filtering, including a controlled Linux resolver fallback test.

### Public services and remote support

- Deployed isolated DMZ containers for NGINX website hosting and self-hosted RustDesk ID and relay services.
- Published KempHub and KempCore Solutions websites with a preconfigured remote support client and accompanying license/source materials.
- Configured public DNS, dynamic DNS and RustDesk WAN forwarding. Public websites use an outbound Cloudflare Tunnel to the local NGINX origin. Implemented redundant split DNS and resolved a stale dual-address DNS response without a full service restart.
- Verified internal ID and relay TCP connectivity, client readiness and a successful remote support session. Actual WAN address-change handling remains untested.

### Virtualization and infrastructure

- Operate a four-node Proxmox VE environment with Linux containers and virtual machines.
- Completed the November 5, 2026 cluster maintenance campaign: all four nodes updated to Proxmox Manager 9.2.25 and kernel 7.0.14-28-pve, rebooted and verified quorate; OPNsense and Pi-hole confirmed running.
- Configured scheduled backups with workload-specific retention; a backup notification delivery test was not confirmed and further troubleshooting was deferred. Restoration remains unverified.
- Designed, printed, and assembled a three-tier micro-PC holder and integrated it with rack shelves and cable management.

### Windows domain services and authentication

- Deployed a Windows Server 2025 Active Directory domain controller with integrated DNS, joined a Windows 11 Pro test workstation, and verified standard-user domain authentication through the VM console.
- Documented DNS registration and virtual network troubleshooting; Group Policy testing remains paused.

### Monitoring and security engineering

- Obtained trusted native ACME certificates on all four Proxmox nodes and deployed a private HTTPS reverse proxy with DNS-01 certificate issuance and management/trusted-network access controls. Renewal has not yet been demonstrated.
- Earned the Infisical Certified Homelabber certification and deployed a licensed Infisical instance with tested MFA and structured projects. Machine authentication and read-only RBAC tests passed; write/delete validation remains pending. Database backup and container-job configuration are in place, but restoration is untested.
- Deployed Prometheus/Grafana infrastructure dashboards, a Raspberry Pi-based Grafana kiosk and Uptime Kuma availability checks. Integrated Kuma metrics, deployed centralized Loki/Alloy logs, refreshed four dashboards, configured six alert rules and verified a simulated firing alert reached Pushover.
- Built and completed a PowerShell-based Vaultwarden audit covering **573 login entries**, producing aggregate security-hygiene findings.
- Completed a separate November 2026 credential-hardening effort covering privileged credential rotation, selected MFA enrollment, authentication validation and recovery planning. Full application coverage was not independently audited.
- Updated CubeCoders AMP management tools and the running ADS instance to version 2.8.0.10, corrected the container's UTF-8 locale, enabled its scheduled task timer, and verified the web interface returned HTTP 200.

## Infrastructure at a Glance

| Public alias | Hardware platform | Primary role |
|---|---|---|
| Node A | Dell OptiPlex 3000; i5-12500T (6C/12T), 32 GB DDR4-3200, 1 TB Samsung 970 EVO Plus NVMe | Active virtual firewall, primary DNS and primary management subnet routing |
| Node B | HP Elite Mini 600 G9; Intel Core i5-12500T (6C/12T), 32 GB DDR5, 512 GB Samsung PM9A1 NVMe | Applications, DMZ hosting, monitoring, NetBox, reverse proxy, backup storage and secondary subnet routing |
| Node C | HP Elite Mini 600 G9; Intel Core i5-12500T (6C/12T), 16 GB DDR5, 500 GB Samsung 980 NVMe | Secondary DNS, Vaultwarden, Infisical and Loki |
| Node D | Dell PowerEdge R640; dual Intel Xeon Silver 4110 (8C/16T each; 16C/32T total) | Windows Server 2025 and Windows 11 AD lab |

These aliases are used for public presentation rather than exposing internal hostnames. Node A specifications reflect previously confirmed hardware details. Node B–D specifications reflect previously recorded hardware details; Node D memory and storage are omitted because their capacities have not been confirmed for this summary.

**Technologies:** Proxmox VE · Debian/Linux · KVM/QEMU · LXC · OPNsense · VLANs · Pi-hole · Nebula Sync · Prometheus · Grafana · Tailscale · PowerShell · Python · Docker · Raspberry Pi · NGINX · RustDesk · Cloudflare · Uptime Kuma · Loki · Grafana Alloy · Pushover · NetBox · Nginx Proxy Manager · ACME · Vaultwarden · Infisical · Active Directory

## Project Documentation

Each linked project page provides implementation context and, where available, architecture, testing, troubleshooting, security considerations, and lessons learned. The [network diagrams](network/diagrams/) distinguish logical relationships from verified physical connections. The [troubleshooting index](troubleshooting/) collects incident investigations; the [project roadmap](PROJECT-TODO.md) tracks remaining validation and paused work.

## Public Documentation and Security

Public materials avoid exposing full internal host IP addresses, device MAC addresses, private hostnames, email addresses, credentials, tokens, serial numbers, and other unique infrastructure identifiers. Where network examples are needed, host octets are masked (for example, `192.168.20.XXX`).

Previously published information may remain in Git history; documentation refreshes do not rewrite historical commits.

*Portfolio documentation reviewed December 31, 2026 for the storage, monitoring, DNS synchronization, NetBox and Infisical checkpoints. Other infrastructure reflects recorded project-specific reviews, not a live audit.*

---

**Focus areas:** Network Administration · Systems Administration · Cybersecurity · Virtualization · Linux · Monitoring · Troubleshooting · Automation
