# Open-Source Endpoint Management & Security Lab

A self-hosted alternative to **Intune, Defender for Endpoint and Entra ID**, built from open-source tools on real Windows lab PCs joined to an Active Directory domain.

One AD identity with MFA signs into every tool through Keycloak. Failing compliance policies and security alerts open tickets automatically. Admin tools are reachable only through a zero-trust network, and only from a healthy device.

![Lab architecture](images/architecture.png)

## Stack
| Layer | Tool | Replaces |
|---|---|---|
| Identity | Active Directory (Server 2025) + **Keycloak** (SAML/OIDC, TOTP MFA) | Entra ID |
| Device management & compliance | **Fleet** + osquery | Intune compliance |
| SIEM & detection | **Wazuh** 4.14 + Sysmon | Defender / Sentinel |
| Threat hunting & forensics | **Velociraptor** | Defender live response |
| Ticketing | **GLPI** + a custom Python receiver | ServiceNow |
| VPN & zero trust | **WireGuard** (wg-easy), **NetBird** | Always On VPN / Entra Private Access |
| Plumbing | Docker Compose, Caddy (internal CA), AD CS | |

## Progress
| Phase | What | Status |
|---|---|---|
| 0 | Management node: Ubuntu Server, Docker, Caddy with internal CA trusted by the domain | ✅ |
| 1 | [Fleet & osquery](docs/01-fleet.md): enrollment, compliance policies, reports | ✅ |
| 2 | [Wazuh & Sysmon](docs/02-wazuh-sysmon.md): agents, CIS checks, hardening GPO | ✅ |
| 3 | [Velociraptor](docs/03-velociraptor.md): hunting; persistence exercise → new Fleet policy + Wazuh rule | ✅ |
| 4 | [Keycloak SSO](docs/04-keycloak-sso.md) federated to AD over LDAPS, MFA, revocation testing | ✅ |
| 5 | Intune vs open-source comparison | ⏳ planned |
| 6 | [GLPI ticketing](docs/06-glpi-ticketing.md): Fleet and Wazuh alerts → tickets automatically | ✅ |
| 7 | [VPN vs zero trust](docs/07-vpn-vs-zero-trust.md): WireGuard, then NetBird with identity + device posture | ✅ |
| + | [Identity monitoring](docs/identity-monitoring.md): privileged AD group changes → Wazuh → GLPI | ✅ part 1 |
| 8 | SOC Analyst skills (phishing, Atomic Red Team, Splunk, PCAP, forensics) | ⏳ planned |

Details of what's next: [ROADMAP.md](ROADMAP.md). Phase 0 notes: [docs/00-management-node.md](docs/00-management-node.md).

## Highlights
- **Detect → ticket → investigate → fix → close.** A planted scheduled-task persistence was caught by a Fleet policy *and* a custom Wazuh rule (MITRE T1053.005), each opening a GLPI ticket with no human in the loop.
- **Zero trust, proven.** An `Endpoint-Admins` user on a device running the Wazuh agent reaches the admin GUI. A Finance user gets `403 Admin access requires NetBird`. Stop the Wazuh agent and the admin loses access too.
- **Identity is the perimeter, so watch it.** Adding anyone to a privileged AD group raises a level-12 alert (MITRE T1098) and a high-priority ticket. The first test exposed a real issue: admin work was being done with a leftover default account.
- **Revocation tested, not assumed.** Disabling a user in AD does *not* end sessions already open in the tools. Documented, with countermeasures.
- **17 real problems debugged,** from a Server 2025 LDAP-signing requirement to an IP conflict that cut the SOC node off from every agent: [docs/troubleshooting.md](docs/troubleshooting.md).

## Repo layout
```
docs/       one write-up per phase, plus troubleshooting
configs/    sanitized config excerpts (no secrets)
images/     architecture diagram and evidence screenshots
```

## Notes
- Everything runs inside a private lab network (`lab.local`). Users such as `etorres` and `apatel` are lab test accounts.
- Configs are **sanitized excerpts**. Secrets live in `.env` files that are never committed; see `configs/.env.example`.

---
Built by **Amit Waghmare**, MDM trainer moving into endpoint and identity security.
