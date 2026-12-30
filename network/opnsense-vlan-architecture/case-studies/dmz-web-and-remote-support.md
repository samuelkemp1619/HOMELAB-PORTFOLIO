# DMZ Web Hosting and Self-Hosted Remote Support

**Completed:** November 2026  
**Status:** Operational; remote support session confirmed by the operator; revalidated December 29, 2026.

## Objective

Host public-facing websites and a remote support service while separating internet-facing workloads from trusted infrastructure.

## Architecture

- Dedicated VLAN 60 DMZ routed by OPNsense, with outbound internet access and restrictions on DMZ-initiated access to private networks.
- Separate Debian 13 LXC containers on Proxmox for NGINX web hosting and RustDesk ID/relay services.
- Public DNS managed through Cloudflare; dynamic DNS configured for the remote support hostname. RustDesk uses required WAN forwarding; public websites enter through Cloudflare Tunnel to the local NGINX origin.
- Two Pi-hole resolvers on separate cluster nodes provide internal split DNS.

```mermaid
flowchart TD
    E[External support client] --> P[Public DNS]
    P --> F[OPNsense WAN]
    F --> R[RustDesk ID and relay]
    E --> W[Public web support portal / Cloudflare]
    W -->|"Outbound-established tunnel"| N[NGINX website container]
    I[Internal support client] --> D[Redundant Pi-hole DNS]
    D --> I
    I -->|Routed DMZ access| R
    subgraph DMZ[VLAN 60 DMZ]
      R
      N
    end
```

## Website and support portal

Deployed KempHub and KempCore Solutions websites using NGINX, including a support page with a downloadable preconfigured Windows RustDesk client. The client uses the same server hostname internally and externally. Published license and source materials alongside the download and verified the downloaded executable's checksum against the deployed file. Full corresponding-source completeness and third-party redistribution rights were not independently audited.

## Remote support deployment

Configured RustDesk ID and relay services, public DNS, and required OPNsense WAN forwarding. Verified external TCP reachability and remote support connectivity. The customer workflow is to download the client, open it, share the displayed ID, and authorize the support session.

## Troubleshooting: internal access

The internal Windows client could reach the DMZ server directly but could not establish TCP connectivity using its public hostname. Implemented split DNS on both Pi-hole instances, preserving existing local records.

One resolver initially returned both the internal and public addresses. Direct queries against its loopback DNS listener reproduced the issue, ruling out the Windows DNS cache. Sending a HUP signal to the Pi-hole FTL service cleared the stale response without a full service restart. The other resolver remained available throughout.

## Validation

| Check | Outcome |
|---|---|
| Both internal DNS resolvers | Internal DMZ address returned |
| Internal TCP 21116 and 21117 | Passed |
| External TCP reachability | Passed |
| Preconfigured client registration | Ready |
| Actual remote support session | Operator confirmed successful |
| Public DNS and WAN rules during split-DNS correction | Unchanged |

The split-DNS correction avoided changing WAN firewall rules or rebuilding the downloadable client.


## December 29, 2026 — Authentication recovery and customer download

The operator investigated a failed external remote connection. Public DNS matched the WAN address; internal TCP and cellular-hotspot TCP on 21115–21117 passed. The initially failed public-IP test was performed inside the network and did not establish a WAN fault. Server services and UDP 21116 listener were active, but logs showed invalid-key warnings. Restoring the existing server public key and endpoint configuration on the clients resolved the observed authentication failure; a remote session succeeded without server, DNS or firewall changes.

The live KempCore support page remains on RustDesk **1.5.3**. The public download matched its hosted SHA256 and the customer workflow succeeded. RustDesk **1.5.5** is privately staged, signed and functionally tested (including a clean internal Windows user and cross-network sessions), not deployed. Clean external configuration, live 1.5.3 signature confirmation, independent external UDP testing and complete source/redistribution review remain outstanding.

See the [incident and release validation case study](../../../troubleshooting/rustdesk-client-authentication-recovery.md).

## Remaining maintenance

- Confirm fresh backups of both service containers and DNS configuration.
- Add service availability monitoring.
- Verify dynamic DNS behavior during an actual WAN address change.
- Review ongoing upstream software updates and redistribution obligations.

Internal addresses, credentials, server keys and detailed firewall rules are intentionally omitted from this public case study.

## Related work

[Secure DMZ deployment](secure-dmz-deployment.md) · [Cloudflare Tunnel and NGINX web hosting](../../secure-web-hosting/) · [Self-hosted RustDesk](../../rustdesk-remote-support/) · [Monitoring](../../../monitoring/prometheus-grafana/)
