# Automation Metrics (Lab Context, Oct–Dec 2026)

## lab-provisioning
| Task | Manual Before | Automated After | Notes |
|------|---------------|-----------------|-------|
| Heterogeneous lab deploy (5-10 VMs, 2-3 platforms) | 4-6 hours | 45-60 min | Includes Proxmox + Nutanix + ESXi |
| Spec validation & pre-flight checks | 30 min | 2 min | Automated JSON schema + connectivity test |
| Post-deploy handoff docs | 20 min | Instant | Auto-generated from spec |
| Environment drift detection | Manual (daily) | Continuous | Cron-monitored health checks |

## vm-unattended-build (Windows)
| Task | Manual Before | Automated After |
|------|---------------|-----------------|
| Windows VM + cloud-init + domain join prep | 45 min | 8 min |
| Disk-write monitoring (stall detection) | Manual console watch | Automated qm status / zfs deltas |
| Post-install config (RDP, firewall, IE-ESC) | 15 min | 2 min (setup.cmd) |
| Snapshot day0-fresh | 5 min | Instant (scripted) |

## vm-unattended-build (Linux)
| Task | Manual Before | Automated After |
|------|---------------|-----------------|
| Ubuntu 24.04 VM + seed ISO + SSH + QGA | 25 min | 4 min |
| Netplan config (MAC-pinned vs name-based) | Manual per-VM | Template-based (clone-safe) |
| Post-boot package install + QGA | 10 min | 1 min (staged via http.server) |

## research-crawl
| Task | Manual Before | Automated After |
|------|---------------|-----------------|
| Multi-source research (4-6 sources) | 2-3 hours | 30-45 min |
| Cross-check verification | Manual comparison | Structured findings table |
| Verdict-first synthesis | Ad-hoc | Standardized format |

*All times measured in my lab environments (Corpacademia, 2025-2026). Your mileage will vary.*
