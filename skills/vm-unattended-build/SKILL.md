---
name: vm-unattended-build
description: "Use when creating Windows or Linux lab VMs on Proxmox from ISO with unattended installs, ending RDP/SSH-ready with QGA."
version: 1.0.0
author: Ravishankar A L
license: MIT
metadata:
  hermes:
    tags: [proxmox, windows, linux, unattended, vm-build, qga]
    related_skills: [lab-provisioning]
---

# VM Unattended Build (Proxmox)

Combines proven Windows (Part 2.3) and Linux (Part 2.4) unattended workflows for Proxmox VE.

## Windows Unattended (WS2019/2022, Win10/11)

### Workflow
1. **Identify media by GROUND TRUTH**: Check guest build number (`cmd /c ver`) or `wimlib-imagex info` on loop-mounted ISO. ISOs >4GB often UDF — inspect with `7z l`, not isoinfo.
2. **Copy proven unattend skeleton** if exists on estate (grep ISO store for `*-unattend*.iso` from working VMs) instead of authoring from scratch.
3. **Answer-file law**: specialize pass = ComputerName + TimeZone ONLY. RDP, firewall, IE-ESC, ServerManager config go into first-logon `setup.cmd` (reg add / netsh) — exotic specialize components abort with "value outside range".
4. **VM create recipe** (estate-proven):
   - `seabios + q35 + cpu: host + --agent 1` AT CREATE TIME (QGA channel must exist from start)
   - Disk on sata0 as pool:SIZE, virtio NIC, virtio-win ISO + unattend ISO attached by VOLID ONLY
   - `--vga std`, boot `order=ide0;sata0`, balloon 0 for SQL-class servers
   - PVE rejects VM names with spaces — hyphenate
   - Gate create on ISO's exact byte size — still-copying ISO truncates install
5. **Monitor by DISK COUNTERS**, never uptime: watch diskwrite deltas via `qm status --verbose` or zvol growth via `zfs list -o used`. Completed WS2019 unattended install totals ~12.6-13.1 GB diskwrite. Black console + idle counters = stuck → console screendump.
6. **Flip boot to disk-only ON A TIMER** (~40-60 min), not on counter-stall detection, so post-install reboot cannot re-enter installer.
7. **Post-install**: QGA `qm guest exec` for idempotent config; RDP verify; then snapshot `day0-fresh` as clone base.

### Traps
- Half-configured VM from split create command silently fails later
- Windows domain fleets cloned from one base share machine SID (domain join dies) — sysprep/generalize or whole-pod clones

## Linux Unattended (Ubuntu 24.04, Rocky)

### Workflow
1. **Bake seed locally**: user-data + meta-data into ISO with `genisoimage -volid CIDATA -joliet -rock`; attach as second CDROM by volid; boot `order=ide0;sata0`, flip to sata0-only on timer (~10-15 min).
2. **Schema**: Ubuntu 24.04 live-server: `hostname` INSIDE `identity:` with realname/username/password; crypted password via `openssl passwd -6`. (Plain cloud-image NoCloud uses top-level `hostname:` + `users:` — don't mix.)
3. **Lint before boot**: extract seed back and `yaml.safe_load` locally — valid YAML ≠ valid schema; in-VM failure = scrolling crash screen (diagnose with monitor screendump, not guesses).
4. **Network**: static under `network: version: 2`. For ONE hand-built VM: pin MACs and match in netplan. For CLONE BASE: use NAME-based netplan (strip macaddress match blocks) — clones get new MACs and MAC-pinned profile leaves clone NIC silent.
5. **QGA is NOT automatic**: keep seed's `packages:` list empty or ISO-only (installer-env apt downloads abort install); install qemu-guest-agent post-boot. Probe with `timeout 5 qm guest cmd <vmid> ping`.
6. **File staging**: python3 http.server on PVE host + wget/curl in guest — faster and more reliable than console typing.
7. **Failed/poisoned install requires clean disks**: stop, destroy, zfs destroy zvols, recreate.

## Common Traps (Both)
- Clone-first law: use existing VM/template before fresh install
- Snapshot `day0-fresh` after validation — students clone from it
- Credential hygiene: lab deliverables use lab-layer credentials ONLY; NEVER datacenter/host credentials in guides, screenshots, VM accounts
