# NetBox — Infrastructure Inventory and IPAM

**Status (December 24, 2026):** Operational, manually/API-populated inventory. Continuous automatic reconciliation is not configured.

## Objective

Maintain a documented source of truth for hardware, management interfaces, VLANs, prefixes, guest interfaces, and IP assignments. NetBox is not a monitoring or discovery replacement; records must reconcile with the live infrastructure.

## Implementation and validation

- Deployed NetBox Docker Compose stack in a dedicated Debian LXC on Node B, including PostgreSQL and Valkey.
- Resolved the initial configuration-directory permission failure. NetBox web and worker containers and dependencies reported healthy; local login endpoint returned HTTP 200 and administrator login was confirmed.
- Used private Tailscale Serve HTTPS without publishing the application port publicly. Verified a monitoring-side HTTPS response and added a Kuma check.
- Created manufacturers, device types, physical nodes and interfaces. Used live Proxmox and firewall inventory to document VLANs, prefixes, guest network settings and observed addresses.
- Used token-authenticated API imports and validated input before applying 32 virtual-interface VLAN assignments. Resolved an incorrectly formatted API authorization header without disclosing tokens.
- Created a PostgreSQL custom-format dump; verified archive listing, configured a daily backup timer and verified a Proxmox container archive and scheduled job.

## Ongoing work

Reconcile DHCP leases and guest changes, finish hardware/circuit details as needed, automate a read-only Proxmox-to-NetBox inventory comparison, and test an isolated restore. Do not commit actual IP assignments, tailnet names or API credentials to the public portfolio.

[Current roadmap](../../PROJECT-TODO.md) · [Proxmox](../../virtualization/proxmox/) · [Monitoring](../../monitoring/prometheus-grafana/)
