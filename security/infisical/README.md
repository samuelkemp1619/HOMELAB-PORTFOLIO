# Self-hosted Infisical secrets management

**Status (December 31, 2026):** Deployment operational; machine-auth read RBAC validated December 28. Write/delete validation and test-credential cleanup pending. Application-aware and container backups configured; restore untested.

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
Six projects and 34 production folders created. Development was subsequently used for a scoped machine-identity test path; Staging remains unchanged.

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
- [x] Step 13.30B: configure Universal Auth and verify successful machine identity authentication with short-lived token.
- [x] Scoped read-access validation: authorized development secret returned 200 and expected value; four restricted path/environment requests returned 403 (5/5 tests passed).
- [ ] Validate write/delete behavior using a disposable development secret and clean up test credentials; production secret migration remains deferred.
- [x] Created PostgreSQL custom-format dump; successfully read it with pg_restore. Configured a daily local database-backup service and timer, and verified the latest dump exists.
- [x] Successful Proxmox snapshot archive on NFS; enabled scheduled container backup with workload-specific retention.
- [ ] Independent/offsite backup of recovery keys and application configuration; capacity review and isolated restoration test. A dump-read check is not a database restore.
- [x] Dashy service link added and Infisical HTTPS access verified.
- [ ] Production secret migration only after backup/recovery readiness.

The local pre-upgrade backup alone was not an off-host recovery solution. The newly created Proxmox archive is a separate recovery point, but site-loss protection and actual restoration remain unverified. Keep recovery-critical encryption keys, database credentials and license material securely outside Infisical; never commit secrets. This public document omits private endpoints, identifiers and credential values.

[Private HTTPS architecture](../../network/internal-https/) · [Monitoring and availability](../../monitoring/prometheus-grafana/) · [Resume roadmap](../../PROJECT-TODO.md)
