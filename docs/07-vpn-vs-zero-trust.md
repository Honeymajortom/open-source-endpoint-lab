# Phase 7: VPN vs zero trust, inside an open-source endpoint lab

This phase answers one question with hands-on proof: **what is the actual difference between a VPN and zero trust?**

- **VPN:** once you're connected, you're inside.
- **Zero trust:** every connection is checked: who you are, what device you're on, and which resource you want.

Everything stays inside the lab network. No remote access from outside.

## Lab context

| Component | Role |
|---|---|
| Windows Server 2025 DC (`lab.local`) | Users, groups, DNS, AD CS root CA |
| Keycloak 26 | SSO and MFA, users and groups federated from AD over LDAPS |
| Management node (Ubuntu, Docker) | Fleet, Velociraptor, GLPI, Keycloak, Caddy (internal CA) |
| SOC node | Wazuh manager |
| Windows 11 lab PCs | fleetd/osquery, Sysmon + Wazuh agent, Velociraptor agent |

---

## Part A: a plain VPN with WireGuard (wg-easy)

**Setup**
- `wg-easy` (WireGuard with a web UI) added to the management node's Docker Compose stack. Only UDP 51820 is published; the UI sits behind Caddy at `vpn.lab.local`.
- Tunnel subnet `10.8.0.0/24`. Client DNS points at the domain controller so `lab.local` names resolve.
- One Windows lab PC connected as a peer.

**Proof with Wireshark**

| Capture | What I saw |
|---|---|
| Physical adapter, `udp.port == 51820` | Only *WireGuard Handshake* and *Transport Data* packets between the PC and the server. No IPs from inside the tunnel, no ports, no DNS names. |
| Tunnel adapter | The same pings as plain ICMP, plus readable DNS queries for `fleet`, `wazuh` and `velo.lab.local`. |

**What went wrong, and what it taught me**
- **The Windows client only opens for local admins.** Standard users get "only accessible from desktops of the Builtin Administrators group". Admins can run tunnels from an elevated shell (`wireguard.exe /installtunnelservice`), and a registry setting (`LimitedOperatorUI`) lets non-admins toggle tunnels without editing them.
- **The full tunnel blocked the lab.** With `AllowedIPs = 0.0.0.0/0, ::/0`, the Windows client enables a kill switch that blocks all traffic outside the tunnel. Traffic to the VPN server itself never enters the tunnel, and every lab app runs on that same server, so HTTPS to the lab was blocked while DNS still worked. A **split tunnel** (`AllowedIPs = 10.8.0.0/24`) fixed it. Lesson: don't host the VPN on the same box as the apps it protects.

**The VPN's limit:** once the PC was connected, it could reach everything the tunnel routed. The VPN knows *which key* is connecting. It doesn't know *who* is behind the keyboard, or whether the device is healthy.

---

## Part B: zero trust with NetBird + Keycloak

**Setup**
- **NetBird** (self-hosted WireGuard mesh with a management server, signal and relay) runs in Docker behind the existing Caddy reverse proxy at `netbird.lab.local`.
- **Identity:** NetBird signs users in through **Keycloak**, so users join with their **AD account plus MFA**. New users need admin approval.
- **Groups:** Keycloak puts AD group membership into the sign-in token, and NetBird syncs it. An AD group such as `Endpoint-Admins` becomes a NetBird group automatically.
- **Server peer:** the management node joined with a one-off setup key, in group `lab-servers`.

**Policies**
- The built-in **allow-all policy is turned off**, so everything is denied unless a policy allows it.
- `Endpoint-Admins → lab-servers`, TCP 443 and 8000, one direction only.
- **Posture check** on that policy: the device must be running the Wazuh agent (`wazuh-agent.exe`).

**Results**

| Test | Expected | Result |
|---|---|---|
| Admin (Endpoint-Admins) → management node, TCP 443 | Allowed | ✅ True |
| Admin → management node, TCP 22 (not in policy) | Denied | ✅ False |
| Non-admin user (Finance) → management node, TCP 443 | Denied | ✅ False |
| Admin with the Wazuh agent stopped, after the client re-syncs | Denied | ✅ False |
| Admin with the Wazuh agent restarted, after the client re-syncs | Allowed | ✅ True |

**Making zero trust required, not optional**

As long as the admin GUI was still reachable over the LAN, NetBird was just a second way in. So Caddy now rejects the **Velociraptor admin GUI** unless the request comes from a NetBird address:

```
velo.lab.local {
	@outside not remote_ip 100.64.0.0/10
	respond @outside "Admin access requires NetBird" 403
	reverse_proxy ...
}
```

| From | Result |
|---|---|
| Admin PC over NetBird | Velociraptor loads, SSO works |
| Non-admin PC over the LAN | `403 Admin access requires NetBird` |
| Velociraptor agents (port 8000) | Unaffected |

---

## Lessons

**Identity**
- **A silent group-sync failure.** Keycloak's LDAP group mapper searched the wrong OU. The groups had been imported earlier, so nothing errored, but nobody had any members and the token carried no `groups` claim. Found by comparing the group's DN in AD with the mapper's search base, and by running `ldapsearch` as the service account.
- **SSO carries over between users.** Testing a second user on a shared machine signed in the *previous* user, because Keycloak still had their session in that browser. On shared PCs, use a private window or a separate device per user, and end sessions between users.
- **One device, one owner.** NetBird ties a device's key to the user who first registered it. A second user needs a separate client profile.
- **Access review finding.** A Finance test user turned out to be a member of an admin-named AD group. With group-based access, AD group membership *is* the access policy, so the groups have to stay clean.

**Network**
- **A policy pointing at an empty group** silently matches nothing. The peer's *Accessible Peers* view in NetBird shows this instantly.
- **Check the path before you lock the door.** Before restricting Caddy, I verified with `Test-NetConnection` that the admin PC's traffic actually left through the NetBird interface (`wt0`). The first check showed `Ethernet`, and locking then would have shut out the admin too.
- **Keep the identity provider outside the tunnel.** Routing the Keycloak hostname through NetBird created a deadlock: NetBird's session expired (it asks devices to sign in again every 24 hours), and the sign-in page it needed was only reachable through NetBird. Only the protected app goes through the tunnel; sign-in stays reachable.

**Device posture**
- **Posture is checked on sync, not continuously.** Stopping the Wazuh agent didn't revoke access until the NetBird client re-synced (`netbird down` / `netbird up`). It's the same pattern as an earlier test in this lab, where disabling a user in AD didn't end their open sessions in Fleet and Velociraptor: a change in account or device state doesn't end access until something forces a re-check.

---

## VPN vs zero trust, in one table

| | WireGuard VPN (Part A) | NetBird zero trust (Part B) |
|---|---|---|
| Who connects | Whoever holds the key file | An AD user, through Keycloak with MFA |
| What they can reach | Everything the tunnel routes | Only what a group policy allows, per port |
| Device health | Not checked | Wazuh agent must be running |
| Default | Allow once connected | Deny unless a policy allows |
| Revoking access | Delete the key | Remove the user from the AD group, or the device fails posture |

## Next

- Protect the Keycloak admin console the same way, using a separate admin hostname reachable only over NetBird.
- Push admin hostnames to admin PCs with NetBird DNS instead of hosts-file entries.
- Phase 5: compare the whole stack with Intune, Defender and Entra.

---

## Evidence

![Allowed vs denied](../images/phase7-allowed-vs-denied.png)

![Wireshark outside vs inside the tunnel](../images/phase7-wireshark-outside-vs-inside.png)

![NetBird policy and posture check](../images/phase7-netbird-policy-posture.png)
