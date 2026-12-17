# Secure DMZ Deployment

## Objective
Provide an isolated hosting environment for externally accessible applications without granting those applications unrestricted access to trusted infrastructure.

## Architecture
VLAN 60 (DMZ) connects virtualized application containers to an OPNsense firewall through VLAN-aware switching. The firewall permits required internet connectivity while restricting access to private networks. Public exposure is evaluated separately for each service.

## Implementation
- Provisioned dedicated Linux containers for application hosting.
- Configured network segmentation and outbound firewall policies.
- Validated DNS resolution and internet connectivity from the isolated environment.
- Tested access to internal gateways and management services to confirm the intended restrictions.
- Used additional workload-specific controls for the public web platform.

## Deployed services

- Dedicated Debian application containers: AMP / Minecraft, RustDesk ID and relay, and NGINX public website hosting.
- Public RustDesk reachability uses required WAN forwarding; public web traffic uses Cloudflare Tunnel to an NGINX origin.
- Public Minecraft access remains paused; authorized client connectivity does not establish open-internet availability.

## Validation
Internet connectivity and public DNS resolution succeeded. Selected connection attempts from the isolated environment to internal management and trusted networks were blocked. Authorized client connectivity to the game service was also verified.

## Lessons learned
Network isolation requires coordination between the hypervisor, switching infrastructure, and firewall. Testing both permitted and denied traffic is essential. Shared network segments may require additional workload-level isolation.

## Technologies
OPNsense, Proxmox VE, Linux containers, VLANs, firewall policies.

## Scope
This is a homelab implementation, not a formal penetration test. Operational identifiers and detailed firewall configurations are intentionally omitted.

## Related work

[DMZ web and remote support case study](dmz-web-and-remote-support.md) · [Secure web hosting](../../secure-web-hosting/) · [RustDesk deployment](../../rustdesk-remote-support/)
