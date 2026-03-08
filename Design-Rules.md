# OpenHive - Design Rules

Design rules are organized into three tiers based on severity. **Invariants** are architectural absolutes that must never be violated. **Constraints** are tunable defaults that can be changed with a new ADR. **Conventions** are style preferences that can be violated with justification.

Each rule references its source ADR and/or configuration location. When a rule appears elsewhere in the wiki, link back here (e.g. `(see [[Design Rules#inv-01]])`).

---

## Invariants (MUST NEVER violate)

| Rule | ID | Description | Source Decision |
|------|----|-------------|-----------------|
| Team lead in parent container | INV-01 | Team lead ALWAYS executes in the parent container, never in the team's own container | [[Architecture Decisions#decision-42]] |
| All messages through root WS hub | INV-02 | All inter-container messages route through root's WebSocket hub | [[Architecture Decisions#decision-24]] |
| No container-to-container communication | INV-03 | ICC disabled. All traffic goes through root. No direct links between non-root containers. | [[Architecture Decisions#decision-24]] |
| Single SQLite writer | INV-04 | Only the root container writes to SQLite. Non-root containers forward data via WebSocket. | [[Architecture Decisions#decision-3]] |
| Root spawns all containers | INV-05 | All container spawning goes through root's Docker socket. Non-root containers request creation via WS. | [[Architecture Decisions#decision-6]] |
| Same image everywhere | INV-06 | Single `openhive` image. `OPENHIVE_IS_ROOT=true` toggles root-only services. | [[Architecture Decisions#decision-8]] |
| Per-agent memory | INV-07 | Agent memory is scoped per-agent, not per-team. Multiple agents share a workspace but have separate memory directories. | [[Architecture Decisions#decision-73]] |
| Team-scoped skill copies | INV-08 | Skills are team-scoped local copies. Can be sourced from registries but never shared live references between teams. | [[Architecture Decisions#decision-21]], [[Architecture Decisions#decision-75]] |

---

## Constraints (changeable with new ADR)

| Rule | ID | Default Value | Source |
|------|----|---------------|--------|
| Max team nesting depth | CON-01 | 5 | Config: `limits.max_depth` |
| Max total teams | CON-02 | 20 | Config: `limits.max_teams` |
| Max agents per team | CON-03 | 10 | Config: `limits.max_agents_per_team` |
| File watcher debounce | CON-04 | 500ms | [[Architecture Decisions#decision-59]] |
| Heartbeat interval | CON-05 | 30 seconds | Config: `system.heartbeat_interval_ms` |
| Unhealthy threshold | CON-06 | 90s (3 missed heartbeats) | Config |
| Proactive check minimum interval | CON-07 | 5 minutes | [[Architecture Decisions#decision-72]] |
| Proactive check default interval | CON-08 | 30 minutes | [[Architecture Decisions#decision-72]] |
| Tool timeout: query tools | CON-09 | 10s | [[WebSocket Protocol]] |
| Tool timeout: mutating tools | CON-10 | 60s | [[WebSocket Protocol]] |
| Tool timeout: blocking tools | CON-11 | 5 min | [[WebSocket Protocol]] |

---

## Conventions (style, violatable with justification)

- **Built-in tool count:** 28 (reference [[Built-in Tools]] for canonical list)
- **Agent roles:** Main Assistant, Team Lead, Regular Member
- **Model tiers:** haiku (fast/cheap), sonnet (balanced), opus (powerful)
- **Slug format:** lowercase alphanumeric + hyphens, 3-50 chars, regex `^[a-z0-9]+(-[a-z0-9]+)*$`
- **File naming:** kebab-case for skills, agent definitions
- **ID formats:** `aid-name-hexchars`, `tid-name-hexchars`
- **Reserved slugs:** `main`, `admin`, `system`, `root`, `openhive`

---

> Each rule references its source ADR and configuration location. When a rule appears elsewhere in the wiki, link back here: `(see [[Design Rules#inv-01]])`
