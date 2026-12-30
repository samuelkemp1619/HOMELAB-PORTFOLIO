# Self-Hosted RustDesk Remote Support

**Status:** Operational; external reachability, internal split DNS and actual remote support session verified in November 2026 and revalidated December 29, 2026.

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


## December 29, 2026 — Authentication recovery and customer download

The operator investigated a failed external remote connection. Public DNS matched the WAN address; internal TCP and cellular-hotspot TCP on 21115–21117 passed. The initially failed public-IP test was performed inside the network and did not establish a WAN fault. Server services and UDP 21116 listener were active, but logs showed invalid-key warnings. Restoring the existing server public key and endpoint configuration on the clients resolved the observed authentication failure; a remote session succeeded without server, DNS or firewall changes.

The live KempCore support page remains on RustDesk **1.5.3**. The public download matched its hosted SHA256 and the customer workflow succeeded. RustDesk **1.5.5** is privately staged, signed and functionally tested (including a clean internal Windows user and cross-network sessions), not deployed. Clean external configuration, live 1.5.3 signature confirmation, independent external UDP testing and complete source/redistribution review remain outstanding.

See the [incident and release validation case study](../../troubleshooting/rustdesk-client-authentication-recovery.md).

## Remaining maintenance

- Confirm production download signature and test a clean external customer client; finish the staged 1.5.5 source/redistribution audit before publication.
- Independently verify external UDP 21116.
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
