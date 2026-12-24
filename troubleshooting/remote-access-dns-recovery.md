# Case Study: Remote Management and Split DNS Recovery

**December 23, 2026 — recovered remotely; failover testing deferred.**

## Incident

While away from the site, the primary management node appeared offline in the Tailscale peer list. Other nodes remained reachable. Management hostnames were also failing from the remote workstation.

## Diagnostic sequence and findings

1. Verified reachability of alternate overlay peers and used a reachable Proxmox node as a management jump point.
2. Checked cluster quorum and management-LAN connectivity; all four votes were present and the affected node responded on the LAN. This distinguished a remote-access issue from a dead hypervisor.
3. Brought Tailscale back up using the existing non-default settings rather than resetting the node. Verified successful overlay pings and a TCP connection to the management service through the subnet route.
4. Compared direct IP connectivity with private hostname resolution. Both independent Pi-hole resolvers returned the expected management address, while the workstation's default name lookup initially failed. Corrected split DNS and verified names and service-port connectivity across the four-node cluster.
5. Enabled persistent IPv4 forwarding and advertised the same management subnet on a second node. Both primary and secondary management-node links worked afterward.

## Lessons and validation limits

Do not reboot the only working jump host, reset VPN settings, alter quorum or disable security controls during remote triage. Distinguish overlay reachability, subnet routing, DNS and service-port access. Both route advertisements were configured, but no controlled primary-router outage or automatic failover was tested. Keep local console recovery and relevant private runbook offline. Actual node names, private URLs, addresses, public WAN endpoints and credentials are intentionally omitted.

[Remote-access project](../network/tailscale-remote-access/) · [DNS redundancy](../network/pihole-dns/)
