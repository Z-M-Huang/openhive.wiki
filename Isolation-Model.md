# Isolation Model

OpenHive v3 uses **cooperative isolation within a trust boundary**. All teams run in the same process -- isolation is enforced by the SDK and Org MCP, not by OS-level mechanisms.

This is an explicit design choice: the trust boundary is the container. Within it, isolation is cooperative and audited, not adversarial.

## Isolation Mechanisms

| Concern | Mechanism | Enforcement Point |
|---|---|---|
| File system boundaries | `cwd` per session | SDK `cwd` option + PreToolUse hook blocks path traversal |
| Secret scoping | Secret refs resolved per team | Org MCP resolves inline API keys from provider-resolver at spawn; values wrapped in SecretString[] |
| Tool access | Deny-by-default via `canUseTool` callback | SDK `canUseTool` checks each tool call against config.yaml `allowed_tools`; unlisted tools denied |
| MCP server access | Scoped MCP servers per team | Only servers listed in team's config.yaml are attached |
| Communication boundaries | Org tree validation | Org MCP enforces parent/child only for all messaging tools |
| Behavioral constraints | Rules (systemPrompt per team) | Rule cascade loaded at spawn |
| Shared data | Explicit `.run/shared/` directory | Teams must explicitly place files there; not in any team's cwd |
| Credential protection | SecretString class + log transport scrubber | Defense in depth: class wrapping + transport-layer scrubbing + audit |

## Team Directory Paths

Team directories are located at `.run/teams/{name}/` within the container. The `cwd` option passed to each SDK session is set to this path. Path traversal outside this root is blocked by PreToolUse hooks.

## Governance Hook Classifications

The PreToolUse hook evaluates each file-system or tool operation against the following classification:

| Rule Source | Hook Action | Rationale |
|---|---|---|
| system-rules (baked into image) | block violation | Immutable invariants; cannot be overridden by any config |
| admin-org-rules (`/data/rules/`) | block violation | Admin-managed policies; teams cannot override |
| own-team directory (`.run/teams/{name}/`) | allow | Team operates within its own directory |
| other-team directory (`.run/teams/{other}/`) | block | Cross-team file access is never permitted |

## Defense in Depth

Invariant enforcement uses three layers:

1. **SDK hooks (PreToolUse / PostToolUse)** -- intercept tool calls before and after execution; block workspace escapes, audit timing
2. **Tool handler validation** -- Org MCP tools validate caller identity, parent-child relationships
3. **Credential scrubbing** -- SDK `stderr` callback + inline credential scrubbing layers strip secret values from all output before it reaches any log sink
4. **Post-execution audit** -- structured logging of all operations for review

No single layer is trusted alone.
