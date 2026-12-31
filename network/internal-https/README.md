# Internal HTTPS and certificate automation

**Status:** Core deployment operational, December 12–13, 2026.

- All four Proxmox nodes obtained individual publicly trusted Let's Encrypt certificates using native ACME and Cloudflare DNS-01. HTTPS verification succeeded on each node; cluster remained quorate. No node rename, cluster CA replacement or public inbound port was required.
- Dedicated unprivileged Debian 13 LXC on Node B runs Nginx Proxy Manager via Docker Compose (2 vCPU, 2 GiB RAM, 16 GiB disk). Wildcard certificate covers the private service namespace; Cloudflare token scoped to the relevant DNS zone.
- Both Pi-hole resolvers provide matching internal service records. Existing public RustDesk and web hosting paths were preserved.
- Grafana, Uptime Kuma, Prometheus, Dashy, both Pi-hole administration interfaces and Infisical use HTTPS. Management-only proxy ACLs protect Prometheus, Pi-hole administration and Infisical; Grafana and Dashy are available to trusted clients. Proxy administration is management-only.
- Persistent nftables prerouting rules restrict proxy ingress before Docker DNAT. Management and trusted client tests passed; DMZ access was blocked. Proxy rules and service recovery verified after reboot. Other VLANs were not individually tested.
- Infisical backend independently restricts direct access to the proxy. See [Infisical deployment](../../security/infisical/).
- Do not reload the default nftables configuration live without accounting for its flush-ruleset behavior, which can remove Docker-managed rules.

## Outstanding
- Verify automated certificate renewal; initial issuance is not proof of renewal.
- OPNsense native ACME paused at Step 12.36: firmware update prerequisite prevented plugin installation. Configuration backup downloaded; no firewall GUI settings changed.
- Proxy ACLs do not automatically restrict existing direct backend endpoints. Review those separately.
- Continue periodic link checks; 13 Dashy links and the Graphy kiosk playlist migrated to trusted HTTPS and were validated remotely on December 31.
- Protect reverse proxy backups containing DNS API credentials.

Private hostnames, addresses, API tokens and certificate account identifiers are omitted. The public Cloudflare web tunnel and RustDesk WAN connectivity are separate from this private HTTPS path.

[Network architecture](../diagrams/) · [Monitoring](../../monitoring/prometheus-grafana/) · [Current checkpoints](../../PROJECT-TODO.md)
