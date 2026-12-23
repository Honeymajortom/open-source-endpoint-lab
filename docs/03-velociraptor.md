# Phase 3: Velociraptor

Velociraptor adds threat hunting and forensic collection. Wazuh tells you something happened; Velociraptor lets you go and look.

## What was built
- Velociraptor v0.77.3 as a system service on the management node; clients on port 8000 with Velociraptor's pinned certificate
- Admin GUI later moved behind Caddy at `https://velo.lab.local`
- Windows client MSI built with `config repack`, installed on both PCs; both online in the GUI

## Joint exercise: scheduled-task persistence
A harmless scheduled task (`LabUpdater`) running from a user-writable folder was planted on a lab PC. The exercise found and closed two detection gaps:
1. A new Fleet policy: *No scheduled tasks from user-writable folders*
2. A custom Wazuh rule **100100** (level 10, MITRE **T1053.005**), validated by a re-test

## Lessons
- The generated config pointed clients at `wss://localhost:8000/`, so clients called themselves. Fixed in the server config and each client config.
- `server_urls` must end with `/`, or the client refuses to load its config. Both were found by running the client in the foreground with `client -v`.
- The Linux binary now ships gzipped, and after the package install `/opt/velociraptor` belongs to the service account, so `config repack` needs `sudo`.
