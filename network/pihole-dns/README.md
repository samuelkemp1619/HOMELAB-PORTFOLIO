# Pi-hole DNS Filtering and Redundancy

**Validation scope (December 31, 2026):** Two Pi-hole instances independently resolve private and external names; the HTTP 403 synchronization issue was repaired and selective sync completed. Hourly scheduling restored; independently timer-triggered execution remains to be verified. Selected Linux resolver fallback was tested; automatic failover across all clients and complete DNS-bypass/DoH enforcement have not been verified.

## Detailed Case Study

[**DNS Redundancy, Synchronization, and Client Failover Testing**](case-studies/dns-redundancy-and-failover.md) — Architecture, validation evidence, Linux and Windows fallback tests, and outstanding enforcement gaps.

## Overview

This project documents a redundant, two-instance Pi-hole DNS filtering deployment for the Proxmox homelab. The design keeps DNS filtering available on a second Proxmox host and uses Nebula Sync to replicate supported Pi-hole configuration from the primary to the secondary.

**Validation status (October 30, 2026):** Both DNS servers resolve independently, and Node A's Linux resolver successfully fell back to the secondary during a simulated unavailable-primary test. This does not prove failover for Windows or every DHCP client, or establish fully validated high availability.

## Technologies

- Pi-hole v6 (original deployment v6.7.1; primary FTL v6.9 reported December 31)
- Proxmox VE and LXC
- OPNsense DHCP / DNS options
- Nebula Sync v0.11.3
- Docker Compose
- DNS, VLANs, and Cloudflare upstream resolvers

## Architecture

| Role | Proxmox host | Deployment |
|---|---|---|
| Primary Pi-hole | Node A | Dedicated DNS LXC |
| Secondary Pi-hole | Node C | Dedicated DNS LXC |
| Nebula Sync | Node B | Separate Docker container within monitoring LXC |

Both Pi-hole instances run independently in LXC containers. Nebula Sync runs as its own Docker container inside the monitoring LXC alongside the existing Dashy, Grafana, Prometheus, PVE Exporter, and Pi-hole Stats containers. It is not installed inside the Dashy container.

## DNS Flow and DHCP

OPNsense advertises both Pi-hole addresses through DHCP DNS option 6 on the configured LAN and VLAN networks:

- LAN / VLAN 10
- TRUSTED / VLAN 20
- IOT / VLAN 30
- GUEST / VLAN 40

Both distinct resolver addresses are advertised; Proxmox host resolver settings were also updated to list both. VLAN 50 is an intentional exception and receives external DNS rather than Pi-hole.

Clients may select or retry DNS servers according to their own resolver behavior. Providing two DNS addresses does not guarantee immediate or consistent failover for every client or application.

## Pi-hole Configuration and Synchronization

At the documented October deployment, both Pi-hole instances ran version **6.7.1**; primary FTL reported v6.9 on December 31; secondary component versions were not re-queried. Their upstream resolvers are configured as Cloudflare `1.1.1.1` and `1.0.0.1`, with listening mode `ALL` and local domain `pi.hole`.

The gravity database checksums were verified to match before synchronization. Nebula Sync v0.11.3 was then deployed in the monitoring LXC using a protected local `.env` file; credentials are not stored in this repository.

The original service was configured for:

- Full primary-to-replica synchronization
- Gravity processing after synchronization
- An hourly schedule at minute 0
- Central time zone (`America/Chicago`)
- Container restart policy `unless-stopped`

The initial run reported successful authentication, Teleporter synchronization, configuration synchronization, gravity processing, session invalidation, and `Sync completed`. The container reported healthy after startup.

Full synchronization can replace the secondary's configuration with the primary's configuration. A Teleporter backup of the secondary Pi-hole was downloaded before the initial run.

## Validation Performed

- Queried `google.com` directly against both independent resolvers; both returned valid records.
- Queried `doubleclick.net` directly against both instances; both returned the configured blocking response (`0.0.0.0` for A and `::` for AAAA).
- Confirmed Windows receives both DNS addresses from OPNsense DHCP.
- Confirmed all four Proxmox nodes are configured to use both DNS addresses.
- Confirmed both Pi-hole containers and their `pihole-FTL` services are enabled for automatic startup.
- Confirmed Nebula Sync completed an initial full synchronization and its container reported healthy.

### Controlled Linux Resolver Failover — Passed (October 30, 2026)

- Confirmed both the primary (Node A) and secondary (Node C) returned DNS answers for `google.com`.
- Confirmed `192.0.2.1` was unreachable on port 53 (`dig` timed out), making it a suitable simulated failed primary for this test.
- Configured a temporary Linux resolver test with first server `192.0.2.1`, second server `192.168.10.XXX`, and `timeout:1 attempts:2`. `getent ahostsv4 example.com` returned valid IPv4 addresses, demonstrating fallback to the reachable secondary under these conditions.
- **Test incident and recovery:** The mount namespace isolated the mount but not the underlying `/etc/resolv.conf` file contents; the test unintentionally replaced Node A's resolver configuration. Restored the original search domain and both nameserver settings and verified the restored file contents. Follow-up direct queries to both Pi-holes and system `getent ahostsv4 google.com` all succeeded. Do not reuse that mount-bind test as a safe isolated method without a separate file/inode.
- Confirmed matching gravity domain data: **2,135,103** entries on each instance, with identical sorted-domain SHA256; each has six adlists with matching address/enabled configurations and no custom domainlist entries. DNS-related Pi-hole TOML settings matched in the compared configuration diff.
- Confirmed all four Proxmox nodes previously listed both DNS servers and OPNsense Dnsmasq DHCP option 6 advertises both on LAN, TRUSTED, IOT, and GUEST.

**Scope:** Successful simulated Linux resolver fallback is verified on Node A. Real Windows-client automatic failover remains unverified, as does a actual primary Pi-hole outage scenario for all clients. DHCP advertising two servers does not guarantee client-specific failover behavior.

### Earlier Windows Failover Limitation

A controlled test temporarily stopped the primary Pi-hole. Windows `nslookup` without an explicit server timed out while the primary address was unavailable. The primary was restarted and DNS resolution recovered. Therefore, **Windows client failover remains unverified**; the later successful Linux resolver test does not override this earlier Windows result. Both Pi-hole instances were confirmed running after the test.

## Backup and Recovery

The earlier scheduled-job review found coverage for the primary but not the secondary Pi-hole. A subsequent December 13 review confirmed a daily snapshot job for the secondary with keep-last 3. Successful restoration, current primary-job details and comprehensive recovery coverage remain unverified. A Pi-hole Teleporter export of the secondary was downloaded before the initial full sync.

Before future full synchronization or major configuration changes:
1. Confirm the primary configuration is authoritative and correct.
2. Create a current backup of the secondary.
3. Review Nebula Sync logs after the run.
4. Test DNS resolution and blocking against both addresses.
5. Distinguish the passed Node A Linux resolver failover test from unverified Windows and other client failover.

## Security Considerations

- Keep Nebula Sync app passwords in a protected local environment file; never commit credentials, tokens, or secrets.
- Limit administrative access to Pi-hole and Nebula Sync.
- Keep DNS services restricted to authorized networks.
- Preserve independent backups of the secondary before full configuration syncs.
- Treat redundancy and automatic client failover as separate capabilities.

## Skills Demonstrated

- Pi-hole v6 administration
- DNS filtering and troubleshooting
- Proxmox LXC administration
- OPNsense DHCP integration
- VLAN-aware DNS deployment
- Docker Compose service deployment
- Credential handling
- Configuration synchronization
- Backup and recovery planning
- Controlled service validation

## DNS Bypass Enforcement (Paused)

OPNsense rules were added on LAN, TRUSTED, IOT, and GUEST to make the Pi-hole instances the permitted conventional DNS resolvers and to block common direct-DNS bypass paths.

### Configured rules

- Each interface has an allow rule for the `PiHole_DNS` alias, covering both approved resolver addresses on TCP/UDP port 53.
- Each interface has a block rule for other IPv4 TCP/UDP traffic to destination port 53.
- Each interface has a block rule for IPv4 TCP traffic to destination port 853 (DNS-over-TLS).
- On IOT and GUEST, the Pi-hole allow rule remains above the internal-network block, preserving the required DNS exception while retaining network isolation.
- On LAN, an upstream exception was added for the Pi-hole servers to reach the configured Cloudflare upstreams in the `PiHole_Upstreams` alias on port 53.

### Validation performed

- From a Windows client on LAN, direct queries to both Pi-hole addresses returned valid `google.com` records.
- A direct DNS query to `8.8.8.8` timed out, consistent with the external DNS block.
- A TCP connection test to `1.1.1.1:853` failed, consistent with DNS-over-TLS being unreachable from that client. The result alone does not prove which device blocked the connection.
- OPNsense LAN IPv6 configuration was checked and set to `None`; the tested Windows Ethernet adapter had no non-link-local IPv6 address or IPv6 DNS server configured.

### Remaining validation and limitations

- The firewall rules on TRUSTED, IOT, and GUEST have been configured, but client-side enforcement tests are pending because no test device was connected to those networks during this session.
- DNS-over-HTTPS (DoH) on TCP port 443 has not been addressed. Blocking ports 53 and 853 does not prevent every encrypted-DNS method.
- IPv6 settings on the other client networks and clients have not been fully audited.
- The project was paused after configuring the rules and verifying their order. Do not describe network-wide bypass prevention as fully tested or complete.

## December 2026 internal HTTPS update

Both resolvers updated with matching private service records for four Proxmox nodes and reverse-proxied services. Independent resolution, external DNS and existing RustDesk split DNS were checked. Both Pi-hole administration interfaces now use trusted HTTPS with management-only proxy access; trusted-network requests returned 403. Original DNS and direct administration paths were preserved. See [internal HTTPS](../internal-https/).

## December 24 synchronization checkpoint

Both Pi-holes answered the same management record, but the hourly Nebula Sync container was unhealthy. Logs show authentication followed by a Teleporter request rejected with HTTP 403 on the primary. Read-only configuration checks found application-password API privilege settings differed between the primary and replica. Subsequent repair and validation are documented below.

## December 31 synchronization repair

Backed up both resolvers’ configuration and gravity databases and verified database integrity. Reviewed the application-password API privilege mismatch and authorized the required primary application permission after confirming secondary DNS resolution. Switched to selective synchronization of local DNS records and supported filtering/group configuration, excluding DHCP leases and unrelated network configuration. The controlled sync completed; the container reported healthy on its restored hourly schedule. Both resolvers returned internal and public DNS answers; 18 local DNS records matched, alongside counts of seven adlists, two domain entries, zero clients and one group. Native weekly gravity update schedules remain active and staggered; sync-triggered gravity rebuild was disabled. Monitor the next independently scheduled sync; keep both resolvers functional and retain backups. No firewall access policy changes were made.
