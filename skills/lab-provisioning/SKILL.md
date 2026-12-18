---
name: lab-provisioning
version: 0.2.0
author: Raj
license: MIT
description: 'Autonomous lab provisioning, monitoring, and maintenance.'
metadata:
  hermes:
    tags: [infra, automation, lab]
    related_skills: []
---

# Lab Provisioning Skill

This skill automates the lifecycle of lab environment infrastructure, from provisioning through log analysis and incident reporting.

## Always-On Rules
- **Proactive triggering:** Fire when environment drift, health-check failure, or a new lab stack is requested — do not wait for an explicit keyword.
- **Memory persistence:** Every step, failure, workaround, and outcome must be saved to `memory` or this skill's `references/` before the session ends. A session without a saved lesson is incomplete.
- **Production isolation:** Never touch production workloads. This skill governs personal/lab infrastructure only.
- **Python stdlib only in `execute_code`:** Third-party packages (e.g. pandas) are not installed in the sandbox kernel. Use `csv`, `json`, `datetime`, `random`, `os` — or run `terminal` with the project venv.
- **Cross-verify in main session:** After delegated subagents return results, run one independent `execute_code` check against the same source file to confirm counts and rates before publishing.
- **Autonomous decisions:** For routine choices (OS version, sizing, hypervisor), invoke `auto-decide` + `think` instead of prompting the user.

## When to Use
Use this skill for:
- Provisioning or reconfiguring lab VMs, containers, or services.
- Analyzing synthetic or real server logs for latency, errors, or spikes.
- Generating incident reports with recommended fixes.
- Setting up cron-monitored health checks on lab endpoints.

## Workflow
1. **Assess environment needs.** Check VM resources (CPU, RAM, disk, GPU availability) via `terminal` before provisioning.
2. **Generate test data (if needed).** Write Python in `execute_code` to create CSVs/logs — use stdlib modules only.
3. **Delegate parallel analysis.** Spawn two `delegate_task` subagents: one for latency statistics per endpoint, one for reliability/error-window analysis. Run them in the same `delegate_task` call.
4. **Provision resources.** Use `terminal` to apply infrastructure changes.
5. **Verify configuration.** Use `execute_code` to run health checks against provisioned resources.
6. **Cross-verify delegated results.** Run a main-session `execute_code` check on the same data source to confirm subagent output.
7. **Write the incident report.** Use `write_file` to produce `incident_report.md` in the test directory.
8. **Document in `memory`.** Save all steps, failures, and workarounds.

### Remote Windows Management (SSH Tunnel)
9. **Establish reverse SSH tunnel.** On the remote Windows machine, run: `ssh -R 2222:localhost:22 user@<vm-ip>`. Keep the session alive.
10. **Install bridge tools on VM.** `sudo apt-get update && sudo apt-get install -y sshpass ansible`.
11. **Verify tunnel.** Poll `nc -z localhost 2222` every 30s (bounded 30 min). On success, connect: `sshpass -p '<pwd>' ssh -p 2222 -o StrictHostKeyChecking=no <user>@localhost`.
12. **Audit remote filesystem.** Use PowerShell over SSH for targeted scans: `Get-ChildItem -Path <path> | Select-Object Name, Length, LastWriteTime | Sort-Object LastWriteTime -Descending | Select-Object -First N`.
13. **Stage cleanup.** Present findings with sizes/dates; await explicit confirmation before deletion.

### Windows Storage Analysis & Performance Tuning
14. **Check physical drive capacity first.** Run `(Get-Volume C).Size / 1GB; (Get-Volume C).SizeRemaining / 1GB` — free space % is the primary signal.
15. **Find large local files.** `Get-ChildItem <path> -Recurse -ErrorAction SilentlyContinue | Where-Object { $_.Length -gt 100MB } | Select-Object FullName, @{Name='SizeMB';Expression={'{0:N2}' -f ($_.Length/1MB)}}, LastWriteTime | Sort-Object SizeMB -Descending | Select-Object -First 20`.
16. **Measure temp/cache directories.** Use `(Get-ChildItem 'C:\Windows\Temp' -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1MB` for each: Windows Temp, User Temp, SoftwareDistribution\Download.
17. **Identify cloud-first folders.** OneDrive folders showing TB-size may have near-zero local footprint — check 'Always keep on this device' status before assuming disk pressure.
18. **Diagnose lag sources (in order):**
    a. OneDrive sync/indexing thrashing → Exclude from Indexing Options + set large folders to 'Free up space'.
    b. Windows Search indexing large cloud folders → Uncheck in Indexing Options → Rebuild.
    c. AV scanning archives on access → Add cloud folder to Defender exclusions.
    d. Startup bloat → Task Manager → Disable non-essential (Lenovo Vantage, Teams, Edge updater).
19. **Enable automated maintenance.** `cleanmgr /sageset:1` → `cleanmgr /sagerun:1` monthly; Storage Sense ON (Temp weekly, Recycle Bin 30d, Downloads 60d).

## Pitfalls
- **No pandas in `execute_code`:** The sandbox kernel has only Python stdlib. Importing pandas raises `ModuleNotFoundError`. Use `csv`/`json` instead.
- **Do not recreate an existing skill:** `skill_manage(action='create')` fails if the skill name already exists. Use `action='patch'` to modify.
- **Delegate_task results arrive asynchronously:** Subagent outputs come back as separate messages after your turn ends. Do not poll — end your turn and act on results when they return.
- **Subagent duration varies widely:** One subagent may take ~2x–3x longer than the other for the same dataset size. Plan turn budgets accordingly.
- **SSH username with backslash fails in `sshpass`:** Windows user `lenovo\admin` must be passed as `admin` (the part after the backslash). The full `lenovo\admin` is only shown in `whoami` output.
- **PowerShell paths need double backslashes:** In `ssh` + `powershell -Command`, escape paths as `C:\\Users\\admin\\Downloads`. Single backslashes are consumed by the shell.
- **Reverse tunnel binds to localhost only:** The forwarded port (2222) is only reachable on the VM's loopback interface. Use `ssh -p 2222 user@localhost` from the VM, not the VM's LAN IP.
- **Never guess credentials:** Ask the user once for the remote password; never hardcode or store it in files.
- **Complex PowerShell in one-liner fails:** Use `powershell -NoProfile -Command` with `$` variables escaped as `\$` when passed through SSH; simple one-liners like `(Get-Volume C).Size / 1GB` work, loops/conditionals break due to shell escaping. Prefer multiple targeted calls over one complex script.
- **OneDrive cloud-first folders show TB size but consume MB locally:** Always check physical drive free space (`Get-Volume`) before assuming disk pressure. The lag cause is sync/indexing/AV overhead, not capacity.
- **Windows Server 2025 WinRM regression (KB5073379/KB5077793):** January 2026 updates break WinRM remoting between identically-patched systems. Authentication succeeds but session creation fails (Event 4776→4672→4625). `winrm quickconfig` returns 0x80070057. Workarounds: (1) Set `LocalAccountTokenFilterPolicy=1`, (2) Add target to `TrustedHosts`, (3) Enable Basic auth + AllowUnencrypted (lab only), (4) Use hostname not IP (enables Kerberos), (5) Connect from unpatched system, (6) Use Proxmox/ESXi console instead of WinRM. This is a known Microsoft regression — not a credential issue.
- **WinRM credential rejection ≠ bad password:** On patched Windows 2025, `InvalidCredentialsError` from pywinrm means WSMan schema validation failed, not wrong credentials. Verify with `Get-WinEvent -LogName Microsoft-Windows-WinRM/Operational` on target.

## Worked Example
Generated `./hermes_delegation_test/server_logs.csv` with 500 synthetic API rows, delegated two parallel subagents for latency and reliability analysis, cross-verified 500 rows / 6.6% error rate in main session, wrote `incident_report.md`.

## References
- `references/windows-storage-analysis.md` — PowerShell commands for drive capacity, large file discovery, temp/cache measurement, OneDrive cloud-first detection, and performance tuning checklist.
- `references/telegram-bot-setup.md` — Step-by-step Telegram bot creation, Hermes gateway config (webhook vs polling), token handling via .env, and toolset mapping.
- `references/skill-composition.md` — Orchestrator pattern: parent skill calls sub-skills via delegation, each sub-skill independent with own triggers, enables reusable pipelines (vm-deploy → monitoring-bootstrap → dns-register → portal-sync).
