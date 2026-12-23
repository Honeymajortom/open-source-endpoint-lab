# Phase 6: Ticketing with GLPI

GLPI (open-source ITSM, comparable to ServiceNow) turns alerts into tracked work. This closes the loop:
**detect** (Wazuh, Fleet) → **ticket** (GLPI) → **investigate** (Velociraptor) → **fix** (GPO, Fleet) → **close with evidence**.

## What was built
- GLPI 12 at `https://itsm.lab.local`, database in the existing MySQL, no host port exposed
- **fleet2glpi**: a small Python receiver (standard library only), no published port, that turns events into GLPI tickets through GLPI's REST API, using a least-privilege service account (Technician profile)
- **Fleet → GLPI:** Fleet's failing-policy webhook → `fleet2glpi` → incident
- **Wazuh → GLPI:** a `custom-glpi` Wazuh integration → `/wazuh` endpoint protected by a shared secret (`X-Hook-Secret`, compared in constant time) → incident with command line, user and MITRE ID

## End-to-end tests
- Planted `LabUpdater` → Fleet policy failed → GLPI incident created automatically
- Same plant → Wazuh rule 100100 → GLPI ticket with MITRE T1053.005
- Right secret → ticket; wrong secret → `403`; any other path → `404`

## Lessons
- In GLPI 11+, the legacy API lives at `/api.php/v1`, not `apirest.php`.
- Fleet blocks webhooks to private IPs by default (SSRF protection). `FLEET_SERVER_ALLOW_PRIVATE_NETWORK_INTEGRATIONS=true` is a scoped exception; loopback and cloud metadata stay blocked.
- Fleet's URL field rejects hostnames without a dot, hence a Docker network alias `fleet2glpi.lab.local`.
- A stray character in `.env` silently broke a variable. `cut -d= -f1 .env` lists keys without exposing values.
- One incident produced two tickets (Wazuh saw the event, Fleet saw the state), which leads naturally to alert correlation and deduplication.
- The GLPI SAML plugin doesn't support GLPI 12 yet, so GLPI SSO is parked.

Configs: [`configs/wazuh/ossec-integration-glpi.xml`](../configs/wazuh/ossec-integration-glpi.xml)
