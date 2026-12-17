# Self-hosted Infisical secrets management

**Status (December 13, 2026):** Deployment operational; integration work paused at Step 13.30B.

## Deployment
- Dedicated unprivileged Debian 13 LXC on Node C, 4 vCPU, 4 GiB RAM, 32 GiB disk, automatic startup.
- Docker Compose runs Infisical v0.167.26, PostgreSQL 16 Alpine and Redis 7 Alpine. Database and Redis have persistent volumes and health checks; neither publishes a host port.
- Initial legacy image v0.146.2 was replaced with a clean deployment after confirming no production secrets existed. Original volumes, rollback image, configuration and checksum-verified database dump were retained locally. Default Compose now points to the new deployment.
- Homelabber license decrypted locally using GPG and activated; Secrets Management and Certificate Management plans confirmed. PAM and Agent Vault are not licensed.
- Infisical Certified Homelabber earned December 11, 2026.

## Security and validation
- Internal HTTPS through a dedicated reverse proxy using a publicly trusted DNS-01 certificate. Both internal DNS resolvers updated.
- Management-only proxy access; backend port restricted to the proxy using persistent nftables prerouting rules before Docker DNAT.
- Management HTTPS returned 200, HTTP redirected with 301, direct backend connection from management workstation failed, proxy-to-backend returned 200, trusted-network kiosk received 403. Backend rules survived container reboot.
- Registration restricted; organization MFA enforced with passkey and authenticator methods tested. Email MFA was unavailable because SMTP was not configured. MCP disablement was requested but not independently confirmed.
- Uptime Kuma HTTPS monitor added and operator confirmed completion.

## Project structure
Six projects and 34 production folders created. Development and Staging remain unchanged.

| Project | Production folder organization |
|---|---|
| Virtualization | Four node-specific folders, Cluster, Backups |
| Network Infrastructure | OPNsense, Pi-hole, Switches, Access-Points, Tailscale, Nginx-Proxy-Manager |
| Monitoring | Grafana, Prometheus, Uptime-Kuma, Dashy, Proxmox-Exporter, Pi-hole-Exporter |
| DNS & Certificates | Cloudflare, GoDaddy, Lets-Encrypt, ACME, Dynamic-DNS |
| Applications | Vaultwarden, RustDesk, Minecraft, KempHub, KempCore, Infisical |
| Automation | GitHub, Ansible, Scripts, Service-Accounts, CI-CD |

## Resume checkpoint
- [x] Create dedicated test machine identity with organization no-access role and deletion protection.
- [ ] Step 13.30B: configure Universal Auth. Review short-lived token settings and source restrictions against actual proxy behavior before applying.
- [ ] Grant read-only access to a test path in Automation Development, verify dummy secret retrieval and denial of production access, revoke test credentials when finished.
- [ ] Automated database/configuration and off-container backups, capacity review and isolated restoration test (deferred by operator). No scheduled container backup currently covers this service.
- [ ] Dashy redesign (deferred).
- [ ] Production secret migration only after backup/recovery readiness.

Local pre-upgrade backup is not a current off-host recovery solution. Keep recovery-critical encryption keys, database credentials and license material securely outside Infisical; never commit secrets. This public document omits private endpoints, identifiers and credential values.

[Private HTTPS architecture](../../network/internal-https/) · [Monitoring and availability](../../monitoring/prometheus-grafana/) · [Resume roadmap](../../PROJECT-TODO.md)
