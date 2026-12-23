# Phase 2: Wazuh agents and Sysmon

The endpoints report to the Wazuh manager (4.14.7) that already runs on the SOC lab's detection node.

## What was built
- Agent group `endpoint-lab` with an `agent.conf` that ships Sysmon logs
- Sysmon on both PCs (standalone on one; the built-in Windows feature on the other)
- Wazuh agent 4.14.7 active on both PCs
- Hardening GPO `Lab-Hardening-Baseline` (12 registry settings) linked to the `Lab-Computers` OU; CIS score went from 26% to 28% on both PCs

## Lessons
- Standalone Sysmon failed on Windows 11 26H2 with an event manifest error; the built-in Sysmon feature worked.
- The Wazuh agent needs a restart after Sysmon is installed, so it picks up the new log channel.
- Point agents at a **name** (`wazuh.lab.local`), not an IP. See the IP-conflict incident in [troubleshooting](troubleshooting.md).
