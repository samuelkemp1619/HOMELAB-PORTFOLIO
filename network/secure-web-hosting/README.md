# Secure Self-Hosted Web Platform

**Status:** Operational; public website and local service responses verified. Remaining recovery and startup-guard tests are explicitly deferred.

## Objective
Design and publish a personal web hub and professional technical portfolio using self-hosted infrastructure while minimizing direct public exposure.

## Public websites
- [KempHub](https://kemphub.com/)
- [KempCore Solutions](https://kempcore.kemphub.com/)

## Architecture
Public HTTPS traffic reaches Cloudflare and is forwarded through an outbound tunnel to an NGINX origin hosted in a dedicated Linux container on VLAN 60 (DMZ). Separate virtual hosts serve the two websites. The origin listens locally rather than accepting direct public web connections. This public web path is separate from RustDesk WAN service forwarding and the private Nginx Proxy Manager deployment.

## Implementation
- Configured domain DNS and encrypted tunnel connectivity.
- Deployed NGINX with separate website roots and security response headers.
- Implemented layered network restrictions at the workload and hypervisor levels.
- Configured a startup guard intended to prevent operation without required host isolation controls.
- Created scheduled container and host-configuration backups.
- Developed responsive static pages for the landing hub, professional profile, and technical portfolio.

## Validation
Public website access and local HTTP responses were verified. NGINX and tunnel services were confirmed active. Selected network isolation tests passed, and initial backup archive integrity and manual host-configuration backup execution were verified.

## Customer support download — December 29, 2026

The [KempCore support portal](https://kempcore.kemphub.com/support/) returned HTTP 200 from the origin, with a successful public HTTPS download matching the hosted SHA256. The operator confirmed a successful remote support session. The production client remains RustDesk 1.5.3; the staged 1.5.5 client was tested but not published. The existing portal was backed up and its archive verified. No production site changes were made. Signature confirmation for the live file and source/redistribution review remain outstanding.

See [authentication recovery and download validation](../../troubleshooting/rustdesk-client-authentication-recovery.md).

## Remaining validation
Full reboot and startup-guard enforcement testing, independent backup storage, restoration testing, and comprehensive mobile and security validation remain outstanding.

## Technologies
Proxmox VE, Debian, NGINX, Cloudflare Tunnel, nftables, systemd, HTML, CSS.

## Lessons learned
Outbound tunnel connectivity reduces the need for inbound web port forwarding but does not replace origin security, network isolation, or backup testing. Operational identifiers, credentials, and detailed firewall configurations are intentionally excluded.

## Related work

[DMZ web and remote support](../opnsense-vlan-architecture/case-studies/dmz-web-and-remote-support.md) · [Internal HTTPS (separate private service path)](../internal-https/)
