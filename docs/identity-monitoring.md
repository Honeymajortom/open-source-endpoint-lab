# Identity monitoring: privileged AD group changes → Wazuh → GLPI

**Why:** with zero trust (Phase 7), AD group membership *is* the access policy. Adding someone to `Endpoint-Admins` grants admin access, so that change must raise an alarm.

## What was built
- Wazuh agent on the **domain controller**, because group changes are logged only there
- Built-in rules 60141 (member added to a global group, event 4728) and 60142 (removed, 4729)
- Custom rules **100110** (level 12, added) and **100111** (level 8, removed) for `Endpoint-Admins`, `Domain Admins` and `Lab-Admins`, MITRE **T1098** (Account Manipulation)
- `custom-glpi` integration extended to forward rule 100110

Rules: [`configs/wazuh/local_rules.xml`](../configs/wazuh/local_rules.xml)

## Test
Added `apatel` to `Endpoint-Admins`, then removed her.
**Result:** rule 100110 fired at level 12 and GLPI ticket #11 was opened automatically: *"Privileged group change: …-1104 added to Endpoint-Admins by vboxuser on WINSERVE2025"*, urgency Very high, priority High.

## Lessons
- The first checks ran on a lab PC and found nothing: the DC needs its own agent.
- In the Wazuh dashboard, make sure no agent is pinned; a pinned agent silently filters out the DC.
- Event 4728 names the member by SID; translate it with `Get-ADUser -Identity <SID>`.
- **The alert caught a real finding:** the change was made by `vboxuser`, the VirtualBox default account, which still had Enterprise Admins rights. Admin work should use named admin accounts, so the audit trail shows a person. Removing it is now a priority.

## Next
- Keycloak login and admin events into Wazuh (failed logins, failed OTP, admin-console changes)
- Universal groups (4756) and local Administrators (4732)
