# Hermes Infra Skills — Ravishankar A L

> **Source:** Skills developed for production lab automation at Corpacademia iTechnovations (Jul 2025–present).  
> **Extracted from:** Personal Hermes instance used daily for 30+ lab environment orchestration.  
> **Scope:** Internal automation tools — not a commercial product.

## 🎯 Impact (Measured in My Context)

- **30+ heterogeneous lab environments** delivered using these skills (Proxmox, Nutanix, ESXi, Veeam, Splunk, Guacamole, HPE VM Essentials, Citrix/NetScaler, VCF, Cloudera CML, IBM stack)
- **~80% reduction** in manual ops time for repeatable tasks (VM deploy, snapshot cleanup, backup config, cluster health checks, lab builds)
- **12+ Hermes skills** + **8 MCP servers** in daily production use
- **Workload absorption:** Equivalent of 3-person ops team handled via automation

## 📦 Skills in This Repo

| Skill | Purpose | Platforms | Trigger |
|-------|---------|-----------|---------|
| `lab-provisioning` | Autonomous lab provisioning, monitoring, maintenance | Proxmox, ESXi, Nutanix, Windows, Linux | Environment drift, health-check failure, new lab stack requested |
| `vm-unattended-build` | Windows & Linux unattended VM builds on Proxmox (ISO → RDP/SSH-ready + QGA) | Proxmox VE, Windows Server/10/11, Ubuntu/Rocky | Create/rebuild lab VM from ISO, no manual console clicking |
| `research-crawl` | Multi-source research with verification, synthesis, cited findings | Web, vendor docs, KBs, forums | Research task requires sourced, verified findings — not model-prior knowledge |

## ⚠️ Honest Disclaimers

- **Nutanix/Veeam/Splunk/Citrix/VCF/Cloudera/IBM:** I deploy and configure these for lab environments. I am *not* a production admin for these platforms — currently preparing for **NCP-MCI** (Nutanix) to deepen cluster operations expertise.
- **Scope:** These skills run in *lab/proof-of-concept* environments. They are not hardened for multi-tenant production workloads.
- **AI layer:** Hermes + skills + MCPs are my *automation engine*. The skills are deterministic (scripts + API calls); Hermes orchestrates them.
- **Credential hygiene:** All lab deliverables and lab VM accounts use ONLY lab-layer credentials. NEVER datacenter/PVE/host credentials in guides, screenshots, or lab VM accounts — same sweep applied before publishing.

## 🏗 Architecture

Skills compose via Hermes + MCP servers:
- **Lab provisioning** orchestrates the full lifecycle (assess → generate → delegate → provision → verify → report → document)
- **VM unattended build** handles Windows (specialise pass + setup.cmd + disk-counter monitoring) and Linux (seed ISO + schema lint + name-based netplan)
- **Research/crawl** enforces multi-source register, cross-check, verdict-first synthesis
- **MCP servers** (8): Proxmox, Nutanix, Veeam, Splunk, Guacamole, ESXi, PVE REST, Nutanix API — driven by skills, not direct agent calls

## 📊 Metrics

See [docs/metrics.md](docs/metrics.md) — before/after measurements in *my lab context*.

## 🚀 Usage

```bash
# Clone and symlink into Hermes skills dir
git clone git@github.com:Rowdy2105/hermes-skills.git
ln -s ~/github/hermes-skills/skills/* ~/.hermes/skills/automation/
```

## 📫 Contact

- **Email:** ravishankaral015@gmail.com
- **LinkedIn:** linkedin.com/in/ravishankar-a-l-11b79b2a5
- **Location:** Bengaluru/Ramanagara, Karnataka
