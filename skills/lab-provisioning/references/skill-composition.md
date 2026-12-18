# Skill Composition Pattern

## Orchestrator Skill Structure
Parent skill delegates to independent sub-skills via `delegate_task` or direct skill loading. Each sub-skill:
- Has its own `## When to Use` trigger
- Owns its workflow and verification
- Returns structured output (JSON) for parent to consume
- Can be reused independently in other pipelines

## Example Pipeline: Lab Deployment
```
orchestrator-lab-deploy
  ├─ vm-deploy (triggers: lab-request.created, os in [win10, win22, ubuntu22, ubuntu24, rocky, rhel])
  ├─ monitoring-bootstrap (triggers: vm-deploy.completed)
  ├─ dns-register (triggers: monitoring-bootstrap.completed)
  └─ portal-sync (triggers: dns-register.completed)
```

## Implementation
### Parent Skill (`orchestrator-lab-deploy`)
```markdown
## Workflow
1. Load `vm-deploy` skill → execute with context {os, resources, pve_target}
2. Verify VM ready (SSH/RDP reachable)
3. Load `monitoring-bootstrap` skill → execute with {vm_ip, service_list}
4. Load `dns-register` skill → execute with {vm_ip, hostname}
5. Load `portal-sync` skill → execute with {lab_id, vm_details}
6. Cross-verify: probe portal entry matches deployed VM
```

### Sub-Skill Contract
Each sub-skill must:
- Accept input via `delegate_task` context or skill-view parameters
- Emit JSON result with `status`, `artifacts`, `next_actions`
- Handle its own retries and rollback
- Seal lessons to its own `memory` + `references/`

## Delegation Pattern
```python
# In execute_code or parent skill
delegate_task(
    tasks=[
        {"goal": "Deploy VM with OS template", "context": json.dumps(vm_spec)},
        {"goal": "Bootstrap monitoring", "context": json.dumps(mon_spec)},
    ],
    output_schema={"type": "object", "properties": {"status": {"type": "string"}, "ip": {"type": "string"}}}
)
```

## Benefits
- **Isolation:** Sub-skill failure doesn't corrupt parent state
- **Reusability:** `vm-deploy` used by orchestrator AND standalone
- **Parallelism:** Independent sub-skills run concurrently
- **Testability:** Each sub-skill has its own CI/test harness
- **Observability:** Structured outputs enable pipeline tracing

## Pitfalls
- **Don't nest too deep:** 2–3 levels max; deeper = debugging hell
- **Shared state via memory only:** Sub-skills communicate via `memory` writes, not global vars
- **Version sub-skills independently:** `vm-deploy@2.3` can upgrade without breaking orchestrator if contract stable
- **Timeout budgets:** Parent must set per-sub-skill timeout; default 180s may be too short for VM boot

## Related Skills
- `lab-provisioning` (this umbrella) — provides base patterns for delegation and verification
- `personal-agent-operations` — operating loop governs all composed skills