# RustDesk Client Authentication Recovery and Customer Download Validation

**Date:** December 29, 2026 (local time)  
**Outcome:** Remote access restored; existing customer download passed functional testing. No production server, firewall, DNS or website changes.

## Incident and investigation

An external user could not establish a remote support session. The investigation separated DNS, transport, server health and client authentication.

| Check | Evidence / outcome |
|---|---|
| Internal split DNS | Private DMZ address returned |
| Public DNS | DNS-over-HTTPS returned the current WAN address |
| Internal TCP | ID/NAT-test and relay ports reachable |
| Inside-to-public-IP TCP | Failed; not evidence of external outage (test originated inside the network) |
| Cellular hotspot TCP | 21115, 21116 and 21117 reachable; optional WebSocket relay 21119 not reachable |
| UDP 21116 | Server listener verified; independent external UDP test not performed |
| Server processes | Persistent hbbs and hbbr services active |
| Server logs | Explicit invalid-key authentication warnings from internal and external peers |
| Server identity | Active and backup public key files matched |

Direct external DNS queries timed out on the internal network; normal DNS and HTTPS connectivity worked. A public-IP lookup domain returned a blocked-style response. The investigation used HTTPS-based DNS and public-address verification instead of altering DNS or firewall policy.

## Resolution

The desktop client had an empty server configuration/key. Configured the self-hosted ID and relay addresses and existing public key, leaving the API server blank. Restarted the client; it reported Ready, no new authentication errors appeared in the observed log window, and an external client connection succeeded. The key remained unchanged. Remote-device temporary passwords or explicit customer authorization are still required; the server public key is not a remote access credential.

## Customer download and release validation

- Existing public portal serves RustDesk **1.5.3** (Windows x64), renamed for filename-based configuration. Public HTTPS download completed and SHA256 matched the hosted executable; the operator reported a successful customer workflow without manual configuration. The signature result was not displayed in the test output; clean external-client provenance was not independently confirmed.
- **1.5.5** was downloaded from the official release, verified by a valid Authenticode result and matching SHA256, and staged privately. A clean Windows user environment in the lab reached the self-hosted ID server and supported a remote session without manual configuration. Network settings can appear blank with filename-based configuration. Cross-network sessions worked in both directions; the external desktop already had prior RustDesk configuration.
- The tested 1.5.5 filename includes a trailing configuration comma. Preserve the exact tested filename and avoid manually renaming customer downloads.
- The existing support portal and source materials were backed up and archive integrity verified. No restoration test was performed.
- Preliminary 1.5.5 source staging collected the tagged main repository, hbb_common, pinned vcpkg, 36 Rust Git dependency archives, eight nested submodule archives, nine Flutter Git dependencies, and nine identified native library archives. Source and redistribution audit remains incomplete, including inventory reconciliation, transitive/registry dependencies, custom Flutter engine/framework and driver components. **1.5.5 is not published.**

## Customer support procedure

Direct the customer to the existing KempCore support page, download and open the client without renaming it, wait for Ready, share the displayed ID with the authorized technician, and explicitly approve the session or provide the temporary password privately. End the session when support is complete. Do not disable authentication or use a shared permanent password.

## Follow-up

Confirm production executable signature, test on a clean external Windows client, independently verify external UDP and dynamic DNS during a WAN address change, and finish corresponding-source/third-party redistribution review before publishing the staged release. Add or review availability monitoring and backup restoration.

## Lessons learned

A listening or reachable port is not proof of successful client registration. Validate external reachability from a genuinely separate network, inspect authentication logs before modifying infrastructure, and distinguish a tested staged release from the live customer download.

Internal addresses, public WAN IP, client IDs, key material and private paths are omitted from this public case study.
