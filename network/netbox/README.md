# NetBox — Infrastructure Inventory and IPAM

**Status (December 31, 2026):** Operational, API-populated inventory. Daily reconciliation of selected attributes on existing guests is enabled; initial service execution validated, scheduled execution pending independent verification.

## Objective

Maintain a documented source of truth for hardware, management interfaces, VLANs, prefixes, guest interfaces, and IP assignments. NetBox is not a monitoring or discovery replacement; records must reconcile with the live infrastructure.

## Implementation and validation

- Deployed NetBox Docker Compose stack in a dedicated Debian LXC on Node B, including PostgreSQL and Valkey.
- Resolved the initial configuration-directory permission failure. NetBox web and worker containers and dependencies reported healthy; local login endpoint returned HTTP 200 and administrator login was confirmed.
- Used private Tailscale Serve HTTPS without publishing the application port publicly. Verified a monitoring-side HTTPS response and added a Kuma check.
- Created manufacturers, device types, physical nodes and interfaces. Used live Proxmox and firewall inventory to document VLANs, prefixes, guest network settings and observed addresses.
- Used token-authenticated API imports and validated input before applying 32 virtual-interface VLAN assignments. Resolved an incorrectly formatted API authorization header without disclosing tokens.
- Created a PostgreSQL custom-format dump; verified archive listing, configured a daily backup timer and verified a Proxmox container archive and scheduled job.

## December 31 inventory automation

- Reconciled 17 Proxmox guests against 17 NetBox VM records, with no missing, extra, duplicate or unmatched guest IDs. Existing guest name, CPU, RAM and host placement were compared.
- Created a dedicated automation identity with scoped view/change permissions for existing VM records and read access to the cluster and device records. Read-only token handling was corrected; a no-op write confirmed write authorization without changing the CPU value.
- Deployed a Python-based inventory reconciliation service and daily systemd timer. Dry run and initial APPLY run both reported zero updates planned and all 17 guests matched.
- The service updates CPU, memory and host assignment only when they drift. Missing or renamed guests and unexpected inventory are reported for manual review; no automatic guest creation, deletion or IP/VLAN changes. API transport retains certificate verification; credentials remain private.

## Ongoing work

Confirm the next timer-triggered run, monitor token expiry and drift, reconcile DHCP leases and hardware/circuit details as needed, and test an isolated restore. Do not commit actual IP assignments, tailnet names or API credentials to the public portfolio.

[Current roadmap](../../PROJECT-TODO.md) · [Proxmox](../../virtualization/proxmox/) · [Monitoring](../../monitoring/prometheus-grafana/)
