---
name: automation-audit-ops
description: "Audit existing CI/CD workflows, scheduled jobs, systemd services, hooks, wrappers, and integrations for operating state, failures, or overlap."
---

# Automation audit

Audit read-only unless remediation is explicitly requested. Inventory the in-scope definitions and actual entry points: workflow files and runs, schedules, systemd units and timers (user or system scope), effective hook paths, wrappers, and integrations. Trace triggers to the work and side effects they cause. Compare trigger, purpose, output, and consumers before calling two paths redundant.

Record each applicable state separately; these labels are not mutually exclusive:

- **Configured:** a definition exists. **Enabled:** the relevant scheduler, hook, or platform is set to invoke it.
- **Running:** observed active now. **Verified:** recent evidence shows the intended outcome, not just that a process started. Give the timestamp or run reference.
- **Broken:** concrete evidence of a failure or wrong outcome. **Unknown:** evidence is unavailable, inaccessible, or too stale for the claim. Note what is missing; a disabled or idle component is not necessarily broken.

Use definitions, read-only status, and safe existing run records as evidence. Do not trigger jobs, execute hooks or wrappers, or call integrations just to check liveness. Omit sensitive values from evidence and leave restricted states unknown.

For each component, recommend **KEEP**, **MERGE**, **REMOVE**, **FIX**, or **UNKNOWN** and give the reason and source. For MERGE or REMOVE, identify the path that should remain if applicable, and any distinct behavior or consumers that must be preserved. For UNKNOWN, name the smallest safe check that would resolve it. Prioritize material failures and proven overlap; recommendations do not authorize changes.
