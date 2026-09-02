# ICS-OT-Security-Hospital-Oxygen-Line-

Phase one: build a self-contained ICS/OT lab. Medical oxygen supply line control. (More on this later.)

Phase one: build a self-contained ICS/OT lab. Medical oxygen supply line control. (More on this later.)

## Phase 1 — Process design + Programmable Logic Control logic

- OpenPLC Editor: where you build your Ladder Logic
- OpenPLC Runtime: runs that logic (installs on a VM/Ubuntu)
- Ubuntu Server ISO: the OS for your OpenPLC Runtime (We should have this installed)
- VS Code: just for viewing/organizing files, not core to the logic since it's drag-and-drop Ladder (doesn't necessarily have to be VS Code)

## Phase 2 — Network segmentation

- Tailscale: VPN we downloaded

## Phase 3 — Attacks

- Kali Linux — your attacker VM, already have this from the home lab too
- Python 3 + pymodbus: scripts
- Wireshark — to inspect the Modbus traffic and confirm what your attack is actually doing at the packet level

## Phase 4 — Detection

- Suricata — packet-level IDS, flags the ICS/Modbus attack signatures
- Splunk Free (Enterprise, free license) — aggregates and lets you search/dashboard what Suricata catches

## Phase 5 — Report / Writeup

- Executive summary: what you built, attacked, caught, and why it matters — plain English
- System design: oxygen supply process, tags (O2_LINE_PRESSURE, VALVE_STATE, alarms), Ladder Logic screenshots
- Network architecture: segmentation diagram (control vs business vs DMZ) + design rationale
- Attack methodology: force-open, sensor spoofing, replay, flooding — what each does + Wireshark evidence
- Detection results: table of what Suricata caught vs missed, and why
- Remediation recommendations: what you'd fix if this were real
