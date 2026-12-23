# Problems solved

Real problems hit while building the lab: symptom, root cause and fix. Most of the learning happened here.

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Every domain PC lost internet DNS | DC's only forwarder was a dead VirtualBox NAT address | Forwarders set to `8.8.8.8` / `1.1.1.1` |
| 2 | Velociraptor clients never came online | Generated config pointed clients at `wss://localhost:8000/`; `server_urls` missing trailing `/` | Fixed server and client configs; found with `client -v` |
| 3 | Standalone Sysmon failed on Windows 11 26H2 | Event manifest error | Used the built-in Windows Sysmon feature |
| 4 | Keycloak → AD bind: vague "Naming Error" | Server 2025 DC rejects unsigned LDAP on 389 (found with `ldapwhoami`) | AD CS root CA → LDAPS on 636; Keycloak truststore |
| 5 | Group sync: `GroupsMultipleParents` | AD nests groups under several parents | *Preserve Group Inheritance* off |
| 6 | SSO negative test "passed" for the wrong reason | Test user had no email, so Fleet rejected the identifier first | Added email; confirmed the real refusal in logs |
| 7 | Fleet webhook to the ticket receiver blocked | Fleet's SSRF protection blocks private IPs | Scoped `FLEET_SERVER_ALLOW_PRIVATE_NETWORK_INTEGRATIONS` |
| 8 | Wazuh config edits had no effect | Live config lives in a Docker volume; mounted file isn't re-copied on restart | Copy into the container, fix ownership, restart the manager |
| 9 | SOC node unreachable from the whole lab, though it looked healthy | **IP conflict**: router DHCP handed its address to another device (`arping -D` got a reply from a different MAC) | Moved to a free static IP; agents now point at `wazuh.lab.local` so a move is a DNS change |
| 10 | WireGuard full tunnel blocked all lab HTTPS | Windows client kill switch with `0.0.0.0/0`; the lab apps live on the VPN server itself | Split tunnel `10.8.0.0/24` |
| 11 | WireGuard tunnel service started then stopped | Wrong config path (`/dumplog`: "cannot find the file") | Correct path to `/installtunnelservice` |
| 12 | No AD groups reached NetBird | Keycloak group mapper searched `OU=Lab-Users`; groups live in `OU=Lab-Groups`. Silent because groups had been imported earlier | Correct Groups DN; `LOAD_GROUPS_BY_MEMBER_ATTRIBUTE` strategy; verified with `ldapsearch` |
| 13 | NetBird policy matched nothing | Destination was an empty group | Pointed at `lab-servers`; *Accessible Peers* tab shows it instantly |
| 14 | Second user's NetBird sign-in came in as the first user | Keycloak SSO session still open in the browser | End sessions; test each user in a private window |
| 15 | Stopping the Wazuh agent didn't revoke NetBird access | Process posture checks run on client sync, not continuously | `netbird down` / `up` forces re-evaluation |
| 16 | Routing `sso.lab.local` through NetBird locked devices out | Deadlock: an expired NetBird session needs the IdP, which was only reachable through NetBird | Only protected apps go through the tunnel; sign-in stays on the LAN |
| 17 | Group-change alerts never appeared | Events are logged only on the DC, which had no agent; a pinned agent also filtered results | Wazuh agent on the DC; unpinned search |

## Habits these taught
- Reproduce a vague error with a basic tool (`ldapwhoami`, `ldapsearch`, `curl`, `arping`).
- Make sure a negative test fails for the reason you intended.
- Check which network path traffic takes before locking anything down.
- Point agents at names, not IPs.
- Never paste secrets into chats or screenshots; rotate anything that leaks.
