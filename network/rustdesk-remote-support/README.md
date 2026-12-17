# Self-Hosted RustDesk Remote Support

**Status:** Operational; external reachability, internal split DNS and actual remote support session verified in November 2026.

## Objective
Deploy a self-hosted remote support service for authorized devices while retaining control over the supporting infrastructure.

## Implementation
- Provisioned a dedicated Debian Linux container in an isolated VLAN 60 DMZ.
- Installed RustDesk ID and relay server components.
- Configured persistent systemd services and server identity keys.
- Restricted public exposure to the required service connectivity.
- Configured the client with the self-hosted server settings and public key.

## Validation
Both server components were confirmed running, WAN TCP reachability and internal ID/relay connections passed, and a preconfigured Windows client was published on the support portal. Both Pi-hole resolvers supply internal split DNS. A stale dual-address answer was corrected and the operator confirmed a successful remote support session. These results establish the documented connectivity and session, not a comprehensive security or performance assessment.

## Remaining maintenance

- Verify dynamic-DNS updates during an actual WAN address change.
- Confirm backup and restore readiness.
- Add remaining availability monitors during the paused monitoring redesign.

## Security considerations
The deployment separates remote support infrastructure from trusted internal networks. Private keys remain server-side. Remote access should be limited to authorized users and devices, with appropriate authentication and ongoing maintenance.

## Technologies
RustDesk, Debian, Proxmox VE, systemd, OPNsense, network segmentation.

## Lessons learned
Self-hosted remote support requires validating service availability, network boundaries, server identity, and client configuration independently. Sensitive addresses, keys, and firewall details are omitted.

## Related work

[End-to-end DMZ web and remote support case study](../opnsense-vlan-architecture/case-studies/dmz-web-and-remote-support.md) · [Secure web platform](../secure-web-hosting/)
