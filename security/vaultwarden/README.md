# Self-Hosted Vaultwarden and Remote Access Recovery

**Status:** Operational; access recovery confirmed December 2026. Separate-user isolation and isolated restoration have not been independently validated.

## Objective

Operate a privately accessible password-management service on the Proxmox cluster without publishing the administrative service directly on the public internet. Preserve account separation and recovery as explicit validation requirements.

## Deployment

- Vaultwarden runs in Docker Compose within a dedicated Linux LXC on Node C.
- The application is reached through private Tailscale connectivity and HTTPS. The internal endpoint and credentials are intentionally withheld.
- Account registration was restricted in the recorded configuration. A separate-user workflow was investigated; no successful end-to-end isolation test between two vaults is claimed.

## December access incident

| Observation or action | Result |
|---|---|
| Application container health | Healthy despite remote access failure |
| Overlay networking inspection | Tailscale not available inside the LXC; required TUN device unavailable |
| Remediation | Installed Tailscale and enabled required TUN device access for the LXC |
| Service verification | Tailscale running; HTTPS request returned HTTP 200 |
| User verification | Operator confirmed Vaultwarden was accessible |

This illustrates the distinction between application health and reachability, and why LXC device permissions matter for encrypted overlay networking.

## Security and recovery

- Restrict access to authorized users and devices; avoid unnecessary public exposure.
- Verify account registration controls and user isolation before treating separation as tested.
- Review backup coverage for application data and securely retained recovery material; isolated restoration is not verified.
- No vault exports, passwords, tokens, private addresses, account identifiers or operational keys are published.

## Related work

- [Vaultwarden PowerShell audit and credential-hardening record](../vaultwarden-password-audit/)
- [Tailscale remote administration](../../network/tailscale-remote-access/)
- [Tailscale LXC networking investigation](../../troubleshooting/tailscale-lxc-networking.md)
- [Infisical secrets management](../infisical/)

Vaultwarden is the password-management service; Infisical is a separate infrastructure-secrets platform. Their roles and recovery requirements are documented separately.
