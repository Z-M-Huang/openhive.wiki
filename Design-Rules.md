# Design Rules

Rules are organized into three tiers. **Invariants** must never be violated. **Constraints** are configurable safety nets with sensible defaults (changeable per deployment or via ADR). **Conventions** are style preferences, violatable with justification.

See [[Architecture]] for detailed explanations and [[Architecture-Decisions]] for the reasoning behind each rule.

---

## Invariants (MUST NEVER violate)

| ID | Rule | Description |
|----|------|-------------|
| INV-01 | UPDATED | No team_lead role. Teams may designate a coordinator (regular member with dispatch preference and escalation routing). Coordinator behavior defined by skills, not code (INV-09). |
| INV-02 | All messages through root WS hub | All inter-container messages route through root's WebSocket hub. |
| INV-03 | No container-to-container communication | ICC disabled. All traffic goes through root. No direct links between non-root containers. |
| INV-04 | Single SQLite writer | Only the root container writes to SQLite. Non-root containers forward data via WebSocket. |
| INV-05 | Root spawns all containers | All container spawning goes through root's Docker socket. Non-root containers request creation via WS. |
| INV-06 | Same image everywhere | Single `openhive` image. `OPENHIVE_IS_ROOT=true` toggles root-only services. |
| INV-07 | Per-agent memory | Agent memory is scoped per-agent, not per-team. Agents share a workspace but have separate memory directories. |
| INV-08 | Team-scoped skill copies | Skills are team-scoped local copies. Can be sourced from registries but never shared live references between teams. |
| INV-09 | Invariants in code, policies in skills | Code enforces invariants (security, isolation, data integrity). Skills encode policies (when to escalate, how to prioritize, what tone to use). |
| INV-10 | Root is a control plane | The root process orchestrates, validates, and audits. It is not a pass-through message bus. Every tool call is validated at root before execution. |

---

## Constraints (configurable safety nets)

These defaults are tuneable per deployment. Changing a default requires a new ADR.

| ID | Rule | Default | Config key |
|----|------|---------|------------|
| CON-01 | Max team nesting depth | 3 | `limits.max_depth` |
| CON-02 | Max teams per parent | 10 | `limits.max_teams` |
| CON-03 | Max agents per team | 5 | `limits.max_agents_per_team` |
| CON-04 | File watcher debounce | 500 ms | Hard-coded in ConfigLoader hot-reload (see [[Configuration-Schemas]]) |
| CON-05 | Heartbeat interval | 30 s | Hard-coded in container health monitor (see [[Control-Plane]]) |
| CON-06 | Unhealthy threshold | 30 s degraded, 60 s unhealthy, 90 s unreachable | Hard-coded in container health monitor (see [[Control-Plane]]) |
| CON-07 | Proactive check minimum interval | 5 min | Per-team: `proactive_interval_minutes` in `team.yaml`; per-agent: `proactive_interval_minutes` in agent config (see [[Configuration-Schemas]]) |
| CON-08 | Proactive check default interval | 30 min | Per-team: `proactive_interval_minutes` in `team.yaml` (default: 30) (see [[Configuration-Schemas]]) |
| CON-09 | Tool timeout: query tools | 10 s | Implementation-defined; not yet in config schema |
| CON-10 | Tool timeout: mutating tools | 60 s | Implementation-defined; not yet in config schema |
| CON-11 | Tool timeout: blocking tools | 5 min | Implementation-defined; not yet in config schema |
| CON-12 | Skill files max 500 lines | ~500 lines | Per-skill convention |

---

## Conventions (style, violatable with justification)

| Convention | Value |
|------------|-------|
| Built-in tool count | ~22 (see [[MCP-Tools]] for canonical list) |
| Agent roles | Main Assistant, Member |
| Model tiers | haiku (fast/cheap), sonnet (balanced), opus (powerful) |
| Slug format | Lowercase alphanumeric + hyphens, 3-50 chars: `^[a-z0-9]+(-[a-z0-9]+)*$` |
| File naming | kebab-case for skills and agent definitions |
| ID formats | `aid-name-hexchars`, `tid-name-hexchars` |
| Reserved slugs | `main`, `admin`, `system`, `root`, `openhive` |
