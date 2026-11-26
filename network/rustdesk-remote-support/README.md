# Self-Hosted RustDesk Remote Support

## Objective
Deploy a self-hosted remote support service for authorized devices while retaining control over the supporting infrastructure.

## Implementation
- Provisioned a dedicated Debian Linux container in an isolated service network.
- Installed RustDesk ID and relay server components.
- Configured persistent systemd services and server identity keys.
- Restricted public exposure to the required service connectivity.
- Configured the client with the self-hosted server settings and public key.

## Validation
Both server components were confirmed running. External TCP connectivity checks succeeded for the core service endpoints. Client configuration was saved. These checks establish service reachability, not a comprehensive end-to-end security or performance assessment.

## Security considerations
The deployment separates remote support infrastructure from trusted internal networks. Private keys remain server-side. Remote access should be limited to authorized users and devices, with appropriate authentication and ongoing maintenance.

## Technologies
RustDesk, Debian, Proxmox VE, systemd, OPNsense, network segmentation.

## Lessons learned
Self-hosted remote support requires validating service availability, network boundaries, server identity, and client configuration independently. Sensitive addresses, keys, and firewall details are omitted.
