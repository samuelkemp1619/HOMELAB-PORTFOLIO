# Homelab Master To-Do — December 29, 2026

This document tracks completed homelab work and outstanding projects. Completed items represent implemented work or verified project milestones, not necessarily full validation of every associated capability.

Projects that have been discontinued or explicitly excluded from the portfolio are not included in the active backlog.

## Completed / Operational

- [x] Four-node Proxmox VE cluster established (public aliases: Node A–D).
- [x] November 2026 Proxmox cluster update campaign completed: all four nodes updated, rebooted, and verified quorate.
- [x] Three-tier 3D-printed micro-PC holder: design, printing, assembly, node installation, and cable management (October 19).
- [x] Rack shelf mounting with compatible 12-24 hardware and washers.
- [x] Graphy Raspberry Pi 4 Grafana kiosk and rotating dashboards.
- [x] Vaultwarden PowerShell password audit and CSV (573 logins assessed; findings identified, not automatically remediated).
- [x] Windows Server 2025 AD DS/DNS and Windows 11 domain join created; standard-user console authentication validated. Group Policy remains paused.
- [x] Proxmox scheduled backup jobs configured and successful task logs reviewed. Restore validation remains outstanding.
- [x] Tailscale remote access verified on laptop and phone.
- [x] OPNsense VLAN segmentation deployed, including the dedicated unrestricted-internet wireless VLAN 50.
- [x] Redundant Pi-hole DNS services deployed and independent resolution verified.
- [x] Prometheus and Grafana monitoring deployed.
- [x] VLAN 60 DMZ deployed; RustDesk external connectivity and actual remote-support session verified.
- [x] NGINX KempHub and KempCore websites published via Cloudflare Tunnel; recovery and startup-guard validation remain.

## December 2026 milestones

- [x] Native ACME certificates issued and verified on all four Proxmox nodes.
- [x] Internal reverse proxy, wildcard certificate, redundant DNS and selected VLAN access tests completed.
- [x] Uptime Kuma deployed; Infisical HTTPS monitor added.
- [x] Infisical deployment, Homelabber license, MFA and six-project/34-folder structure completed.
- [x] Test machine identity created with no-access organization role.
- [x] Secondary Pi-hole daily snapshot job confirmed (keep-last 3); restore not tested.
- [x] Vaultwarden access restored via Tailscale and container TUN device; no account-isolation or restore validation claimed.
- [x] Refreshed public architecture diagram, topology sources, monitoring overview and portfolio documentation.
- [x] December 23: remote access restored; primary management subnet router recovered and second router configured. Independent failover still untested.
- [x] NetBox deployed and populated with inventory, VLANs, addresses, guests and interface assignments; private HTTPS via Tailscale Serve verified.
- [x] Kuma Prometheus metrics integration, infrastructure/network/service/log dashboards, Dashy navigation update and Graphy playlist URL refresh.
- [x] Centralized Loki and four native Alloy agents: authenticated TLS pipeline, historical queries and four-host ingestion verified; encrypted configuration archives created.
- [x] Six Grafana alert rules created after validating their Prometheus expressions. Pushover contact test and real simulated alert notification received.
- [x] Backup coverage expanded: current archives and enabled jobs for the 12 previously running workloads; stale archives positively identified before removal. Database/application backups and timers configured for selected services.
- [x] Private Grafana dashboard and alert-rule export reported complete. Encrypted off-container copy has not yet been confirmed.

- [x] December 29: restored RustDesk client authentication using existing public key and server settings; external TCP and remote session verified; existing 1.5.3 customer download verified against hosted SHA256 and functional workflow tested.
- [x] Staged official signed RustDesk 1.5.5 and validated clean internal configuration and cross-network sessions; backed up existing support portal and verified archive integrity.

## December pause checkpoints

- [ ] RustDesk 1.5.5 release: reconcile source inventories, complete corresponding-source and driver/third-party redistribution review, confirm clean external test, then publish and retest. Production remains 1.5.3.
- [ ] Confirm live RustDesk 1.5.3 Authenticode signature and independently test external UDP 21116.

- [ ] Infisical Step 13.30B: Universal Auth configuration, least-privilege development access and dummy-secret tests.
- [ ] Infisical isolated database/container restoration and independent recovery-key copy; automated local database dump and scheduled container backup are configured. Defer production credential migration until recovery readiness.
- [ ] Verify remaining Dashy links and independently protect the updated configuration.
- [ ] OPNsense Step 12.36: firmware prerequisite and native ACME setup.
- [ ] Verify automatic certificate renewal and remaining network access scenarios.
- [ ] Add remaining justified availability checks (e.g., Minecraft if intended to be active, Grafana/Prometheus/Dashy) and verify all six Grafana rules have OK evaluation health.
- [ ] Verify automated certificate renewal and private logging certificate monitoring; dashboard and alert rules cover the currently monitored certificates only.
- [ ] Confirm Graphy physical display and trusted HTTPS migration.
- [ ] Repair Nebula Sync HTTP 403 without disrupting either working DNS resolver; back up and validate primary/secondary configuration first.
- [ ] Confirm encrypted Grafana export on backup storage; automate config exports and verify recovery. Protect contact-point credentials separately.
- [ ] Add or deliberately defer a full logging LXC backup; encrypted config backups exist, log history excluded. Automate config backup and retain independent copies.
- [ ] NetBox automated inventory synchronization and data reconciliation.

See [Infisical](security/infisical/) and [internal HTTPS](network/internal-https/) for details.

## Outstanding Infrastructure Improvements

- [ ] Expand network switch capacity while preserving VLAN segmentation.
- [ ] Evaluate the spare desktop for dedicated NAS storage.
- [ ] Implement additional storage for Immich and general homelab use.
- [ ] Review backup capacity as new scheduled retention fills; four stopped VMs remain explicitly deferred. Complete isolated restore drills and independent/offsite storage.
- [ ] Controlled management-subnet router failover and standby firewall recovery rehearsal with local console access.
- [ ] Verify RustDesk dynamic DNS after WAN address change and web-origin startup guard after reboot.
- [ ] Verify Vaultwarden separate-user access behavior and isolated recovery before claiming them complete.
- [ ] Perform isolated backup restoration testing and document results.
- [ ] Validate remaining DNS enforcement behavior across trusted, IoT, and guest networks, including DNS-over-HTTPS and IPv6 considerations.

## Paused — Resume Only When Requested

- [ ] Minecraft Java public server: WAN/public IPv4 and public access verification.
- [ ] Modular 3D-printed desktop PC test bench supporting ATX, micro-ATX, Mini-ITX, and GPU mounting.
- [ ] Windows Server / Active Directory lab continuation.
- [ ] Additional cybersecurity monitoring and detection (beyond implemented system-journal logging and infrastructure alerting).
- [ ] Further network segmentation and infrastructure enhancements.
- [ ] Spotify Car Thing Stream Deck-style repurposing.

## Documentation and Validation Notes

- The Proxmox cluster update campaign is complete; future package and firmware maintenance is separate ongoing administration.
- Successful backup creation does not establish successful restoration.
- Linux DNS resolver fallback has been tested; automatic Windows-client DNS failover remains unverified.
- Some DNS enforcement and client-isolation scenarios require additional validation.
- The Vaultwarden audit identified findings but did not automatically remediate passwords.
- Paused follow-on tasks do not invalidate the operational components of completed deployments. They are not claimed as completed capabilities.

## Exclusions

Discontinued projects and previously removed backlog items are intentionally omitted. Historical technical evidence remains in the appropriate completed project documentation.
