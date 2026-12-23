# Phase 1: Fleet and osquery

Fleet provides inventory, live SQL queries against every endpoint, and pass/fail compliance policies. On Intune-enrolled PCs it runs as an agent only, because Windows allows one MDM at a time.

## What was built
- Fleet behind Caddy at `https://fleet.lab.local`, with MySQL 8 and Redis
- `fleetctl` 4.93.2; a `fleetd` MSI built with Caddy's root CA and Fleet Desktop
- Two domain-joined Windows 11 hosts enrolled
- Policies: BitLocker, firewall, antivirus, autoruns, screen lock, and later *No scheduled tasks from user-writable folders*
- Saved reports: installed software, listening ports, USB history

## Scenario 1: fake Run key
A harmless `LabTest` Run key was planted and the autoruns policy caught it. The policy was then tuned after a false positive (`OneDrive.exe`, `desktop.ini`).

## Lessons
- Lab PCs get Google DNS from DHCP, so each one must join `lab.local` (or get a hosts entry) before it can enroll.
- Certificate trust, not RAM, is the most likely blocker: push the root CA before installing any agent.
