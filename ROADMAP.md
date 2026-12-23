# Roadmap

## Next phases
- **Phase 5: Intune vs open-source comparison.** The same requirement met twice on the same PCs (BitLocker, firewall, app inventory, vulnerable software, app deployment, investigation, admin MFA), timed and compared.
- **Phase 8: SOC Analyst skills.** Phishing analysis, Atomic Red Team detections (each with a rule, a ticket and a write-up), Splunk Boss of the SOC, Suricata + Wazuh FIM, PCAP investigations, memory and disk forensics.

## Identity and access
- Keycloak login and admin events into Wazuh; universal and local Administrators group changes
- Keycloak admin console on a separate hostname reachable only over NetBird
- NetBird DNS instead of hosts-file entries
- Admin tiering, LAPS, SSO-only logins with one vaulted break-glass account per tool

## Hardening parity with Intune
- BitLocker enforced by GPO with recovery keys in AD
- Attack Surface Reduction rules (Audit, then Block) with events in Wazuh
- Host quarantine with Velociraptor

## Housekeeping
- Remove the VirtualBox default account from privileged groups
- Review privilege creep (a Finance user in an admin-named group)
- Rotate exposed keys; store service-account passwords in a password manager
